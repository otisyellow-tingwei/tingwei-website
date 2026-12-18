# 用 Cloudflare Tunnel 讓家中的 MacBook 接收 LINE 聊天機器人的 Webhook

假設你想做一個 LINE 聊天機器人。先從一件小事開始：在手機上對 LINE 官方帳號傳 `Hello world`，家中的 MacBook 就把這段文字寫進 `line-webhook.log`。再傳一句「今天晚餐吃什麼？」，log 就多一筆原本的訊息。

這件事會用到 Webhook。當你在 LINE 傳訊息，LINE 平台會主動對你設定的網址送出 HTTP POST，把事件和訊息文字交給你寫的伺服器。MacBook 上的 Flask 服務只聽 `127.0.0.1:8000`，因此我們用 Cloudflare Tunnel 提供一個 LINE 能連到的公開 HTTPS 網址。[LINE Messaging API 接收訊息](https://developers.line.biz/en/docs/messaging-api/receiving-messages)

## 一句 Hello world 怎麼跑進 MacBook？

先讓 MacBook 上的 `cloudflared` 主動連到 Cloudflare。LINE 平台送出 Webhook 後，Cloudflare 沿著這條現成的 Tunnel 把請求交給 `cloudflared`，再由它轉給同一台 MacBook 上的 Flask。家用路由器不用為這個服務設定連接埠轉發（port forwarding）。[Cloudflare Tunnel 運作原理](https://developers.cloudflare.com/tunnel/concepts/)

```mermaid
sequenceDiagram
    actor User as LINE 使用者
    participant LINE as LINE 平台
    participant CF as Cloudflare
    box 家中的 MacBook
        participant CD as cloudflared
        participant APP as Flask Chatbot Server
        participant LOG as line-webhook.log
    end

    CD->>CF: 從家中主動建立 Tunnel
    User->>LINE: 傳 Hello world 給 LINE 官方帳號
    LINE->>CF: HTTPS POST /webhooks/line
    CF->>CD: 經由既有 Tunnel 轉送
    CD->>APP: HTTP POST 到 127.0.0.1:8000
    APP->>APP: 用 Channel secret 驗證簽章

    alt 簽章有效，收到文字事件
        APP->>LOG: 寫入 Hello world
        APP-->>CD: 200 OK
    else 簽章有效，沒有文字事件
        APP-->>CD: 200 OK
    else 簽章缺少或不符
        APP-->>CD: 401 Unauthorized
    end

    CD-->>CF: 回傳 HTTP 結果
    CF-->>LINE: 回傳 Webhook 處理結果
```

圖裡有兩台不同的伺服器。LINE 平台負責送出事件，MacBook 上的 Flask 是我們自己寫的 **Chatbot Server**，負責驗章和寫檔。最後的 `200 OK` 是伺服器給 LINE 平台的 HTTP 回應，手機端這個範例只要送出訊息，驗收結果要到 MacBook 的 log 看。

## 1. 在 MacBook 啟動 Chatbot Server

準備一台能上網、已裝 Python 3 的 MacBook、一個已啟用 Messaging API 的 LINE 官方帳號，以及一個加到 Cloudflare 帳號的網域。LINE Developers Console 裡，打開對應的 Messaging API channel，從 **Basic settings** 取得 **Channel secret**，後面驗章會用到。[LINE Messaging API 開始使用指南](https://developers.line.biz/en/docs/messaging-api/getting-started/) · [取得 Channel secret](https://developers.line.biz/en/docs/messaging-api/verify-webhook-signature/#get-channel-secret)

```sh
mkdir line-webhook-demo
cd line-webhook-demo
python3 -m venv .venv
source .venv/bin/activate
python -m pip install Flask
```

在這個目錄把下方程式存成 `app.py`。LINE 會把原始 body 和 Channel secret 算成 HMAC-SHA256，再用 Base64 編碼放進 `X-Line-Signature`。Flask 用收到的原始 bytes 算一次，簽章一致才讀 JSON。一次 Webhook 可以帶多筆事件，所以程式逐筆找出文字訊息。[LINE Webhook 簽章驗證](https://developers.line.biz/en/docs/messaging-api/verify-webhook-signature/) · [LINE Messaging API 事件格式](https://developers.line.biz/en/reference/messaging-api/#webhook-event-objects)

```python
import base64
import hmac
import json
import os
from datetime import datetime, timezone
from pathlib import Path

from flask import Flask, request

app = Flask(__name__)
app.config["MAX_CONTENT_LENGTH"] = 2 * 1024 * 1024
secret = os.environ["LINE_CHANNEL_SECRET"].encode("utf-8")
log_path = Path(__file__).with_name("line-webhook.log")


@app.post("/webhooks/line")
def line_webhook():
    raw_body = request.get_data()
    expected = base64.b64encode(hmac.digest(secret, raw_body, "sha256"))
    signature = request.headers.get("X-Line-Signature", "").encode("utf-8")

    if not hmac.compare_digest(expected, signature):
        return {"error": "invalid signature"}, 401

    payload = request.get_json(silent=True)
    if not isinstance(payload, dict) or not isinstance(payload.get("events"), list):
        return {"error": "expected an events array"}, 400

    entries = []
    for event in payload["events"]:
        if event.get("type") != "message":
            continue

        message = event["message"]
        if message.get("type") == "text":
            entry = {
                "received_at": datetime.now(timezone.utc).isoformat(timespec="seconds"),
                "text": message["text"],
            }
            entries.append(json.dumps(entry, ensure_ascii=False))

    if entries:
        with log_path.open("a", encoding="utf-8") as log_file:
            log_file.write("\n".join(entries) + "\n")

    return {"ok": True}, 200
```

這裡用附加模式（`"a"`）打開檔案，每一筆文字訊息各寫一行。收到有換行的對話時，JSON 會將換行轉義，原本那筆訊息仍然只佔 log 檔的一行。範例只記下接收時間和文字，測試時用自己的帳號傳示範內容即可。

在 macOS 的 zsh 設定 secret，再啟動 Flask。輸入 secret 時，終端機會隱藏內容。這裡用 Flask 開發伺服器示範，保持 debug 關閉。

```zsh
read -rs 'LINE_CHANNEL_SECRET?LINE Channel secret: '
print
export LINE_CHANNEL_SECRET
python -m flask --app app run --host 127.0.0.1 --port 8000
```

## 2. 用 Cloudflare Tunnel 建立公開的 Webhook 網址

1. 到 Cloudflare Dashboard 的 **Networking → Tunnels** 建立 Tunnel，例如 `macbook-line-bot`。
2. 在 **Setup Environment** 選 macOS，依畫面的 **Install and Run** 指示，在 MacBook 啟動 `cloudflared`。確認 Tunnel 顯示 **Healthy**。畫面上的 Tunnel token 和 LINE 的 Channel secret 都留在本機。
3. 到 **Routes → Add route → Published application**。**Hostname** 用自己的子網域（例如 `hooks.example.com`），**Service URL** 填 `http://127.0.0.1:8000`。LINE 要用的完整 Webhook URL 是 `https://hooks.example.com/webhooks/line`，最後這段路徑由 Flask 處理。[Cloudflare Tunnel 設定指南](https://developers.cloudflare.com/tunnel/get-started/)

想先確認 Tunnel 有通，可以對公開網址送一個沒有簽章的 POST。換成自己的子網域後，預期收到 `401` 和 `{"error":"invalid signature"}`，代表請求已經到 Flask 並進到驗章流程。

```sh
curl -i https://hooks.example.com/webhooks/line \
  -H 'Content-Type: application/json' \
  --data '{"events":[]}'
```

## 3. 在 LINE 傳訊息，看本機 log

1. 在 LINE Developers Console 開啟該 channel 的 **Messaging API** 頁籤，將 **Webhook URL** 填成 `https://hooks.example.com/webhooks/line`（換成自己的網域）。
2. 按 **Verify**，看到成功後開啟 **Use webhook**。Verify 會送一筆 `events: []` 的請求，預期回 `200`。第一次驗證成功時還沒有 log 檔，是因為程式收到文字才建立檔案。[設定 LINE Webhook URL](https://developers.line.biz/en/docs/messaging-api/building-bot/#setting-webhook-url) · [Verify 請求格式](https://developers.line.biz/en/docs/messaging-api/verify-webhook-url/)
3. 在手機上把測試的 LINE 官方帳號加為好友，再各傳一則 `Hello world` 和 `今天晚餐吃什麼？`。
4. 回到 MacBook，在 `app.py` 所在的目錄執行 `tail -n 2 line-webhook.log`。預期看到兩行，時間會依接收時間變動。

```json
{"received_at": "2026-12-18T10:00:00+00:00", "text": "Hello world"}
{"received_at": "2026-12-18T10:00:05+00:00", "text": "今天晚餐吃什麼？"}
```

## Verify 失敗或看不到 log 時怎麼查？

| 看到的結果 | 先查哪一段 |
| --- | --- |
| Cloudflare 回 `1033` | 看 MacBook 有沒有睡眠或斷網，並確認 `cloudflared` 還連著。 |
| Cloudflare 回 `502`，Tunnel 日誌顯示無法連到本機服務 | 確認 Flask 正在跑，Service URL 是 `http://127.0.0.1:8000`。 |
| LINE 的 Verify 收到 Flask 的 `401` | 核對環境變數和該 channel 的 **Channel secret**，並確認 Flask 是用原始 body 驗章。 |
| Verify 成功，傳訊息後仍沒有 log | 檢查 **Use webhook** 是否開啟，以及是否對同一個 LINE 官方帳號傳了文字。到 `app.py` 同一個目錄找 `line-webhook.log`。 |

先用公開網址確認請求到得了 Flask，再用 Verify 確認 LINE 到 Flask 的設定，最後用一則真實文字驗證寫檔。[Cloudflare Tunnel 疑難排解](https://developers.cloudflare.com/tunnel/troubleshooting/) · [LINE Webhook 驗證方式](https://developers.line.biz/en/docs/messaging-api/verify-webhook-url/)
