[English](README.md) | 繁體中文

# 🛡️ GCP-Telegram-VPN-Bot - 無伺服器拋棄式 VPN 機器人

[![Python Version](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Google Cloud Platform](https://img.shields.io/badge/Google_Cloud-Serverless-4285F4?logo=google-cloud&logoColor=white)](https://cloud.google.com/)
[![Telegram Bot API](https://img.shields.io/badge/Telegram-Bot_API-26A5E4?logo=telegram&logoColor=white)](https://core.telegram.org/bots/api)
[![Protocol](https://img.shields.io/badge/VPN%20協定-WireGuard-88171A?logo=wireguard&logoColor=white)](https://www.wireguard.com/)
[![授權：All Rights Reserved](https://img.shields.io/badge/License-All_Rights_Reserved-red.svg)](LICENSE)

> 一款追求極致成本優化與安全隱私的 Serverless（無伺服器）Telegram 機器人。使用者能隨時隨地透過對話視窗，在 Google Cloud Platform (GCP) 上按需秒級部署獨立、高效能且拋棄式的 WireGuard VPN 節點；連線結束後一鍵銷毀，平時零閒置託管費用。

---

## 目錄

- [專案亮點與特色](#專案亮點與特色)
- [系統架構時序圖](#系統架構時序圖)
- [專案目錄結構](#專案目錄結構)
- [環境前置準備](#環境前置準備)
- [密鑰與安全性組態 (Secret Manager)](#密鑰與安全性組態-secret-manager)
- [逐步部署指南](#逐步部署指南)
  - [1. 啟用 Google Cloud 相關 API](#1-啟用-google-cloud-相關-api)
  - [2. 建立 Google Secret Manager 密鑰](#2-建立-google-secret-manager-密鑰)
  - [3. 設定 Cloud IAM 權限與虛擬私有雲防火牆](#3-設定-cloud-iam-權限與虛擬私有雲防火牆)
  - [4. 部署 Google Cloud Functions (第 2 代)](#4-部署-google-cloud-functions-第-2-代)
  - [5. 註冊 Telegram Webhook 網址](#5-註冊-telegram-webhook-網址)
- [機器人指令與操作指南](#機器人指令與操作指南)
- [支援之全球節點與區域](#支援之全球節點與區域)
- [高可用性與成本架構設計](#高可用性與成本架構設計)
- [商標宣告與授權條款](#商標宣告與授權條款)

---

## 專案亮點與特色

- 💸 **零閒置伺服器成本 (Zero Idle Cost)**: 後端完全基於 GCP Cloud Functions 2nd Gen (底層為 Cloud Run 架構)，無請求時自動縮容至 0 執行個體，未連線時不產生任何運算費用。
- ⚡ **Spot 搶佔式實例經濟學**: 自動在 Compute Engine 建立 `f1-micro` Spot/Preemptible 搶佔式節點（成本約每小時 $0.004 美元），相較標準機型節省高達 80% 費用。
- 📱 **對話式選單介面**: 採用 Telegram Inline Keyboards（行內按鈕選單），一鍵點選欲連線之國家地區與 Peer 數量。
- 📲 **QR Code 與設定檔即拍即連**: 虛擬機器開機即自動生成 WireGuard 金鑰與設定檔，並直接渲染 QR Code PNG 圖片傳回 Telegram 對話窗，手機鏡頭一掃即可快速啟用通道。
- 🔐 **嚴格的零信任權限控制**: 整合 Google Secret Manager、Telegram 數字 ID 嚴格白名單過濾，以及最小化輸入規則的防火牆，徹底防範未授權存取。
- 🧹 **一鍵銷毀防呆機制**: 隨時發送 `/del` 指令即可立即刪除雲端 VM 實例並釋放外部 IP 租約，杜絕忘記關機造成的帳單失控。

---

## 系統架構時序圖

```mermaid
sequenceDiagram
    autonumber
    actor User as 使用者 (Telegram 客戶端)
    participant TG as Telegram Bot API
    participant GCF as Cloud Function 第 2 代 (deploy_vpn)
    participant SM as Google Secret Manager
    participant GCE as Compute Engine (Instances API)
    participant VM as 拋棄式 VM (f1-micro Spot)

    User->>TG: 輸入 /new 指令
    TG->>GCF: 觸發 Webhook (HTTP POST)
    GCF->>SM: 驗證 User ID 白名單並取得 Bot Token
    GCF-->>TG: 回傳地區選擇按鈕選單 (Inline Keyboard)
    User->>TG: 點選地區 (例如: 台灣 / 東京)
    TG->>GCF: 發送回呼請求 (Callback Query)
    GCF->>GCE: 建立帶有自動化啟動腳本的 VM 實例
    Note over VM: VM 啟動 Debian 系統<br/>1. 配置 1GB Swapfile 防止 OOM<br/>2. 啟用 IPv4 轉送 (Forwarding)<br/>3. 安裝 WireGuard 與 qrencode<br/>4. 生成金鑰並產生客戶端 QR Code
    VM->>TG: 透過 Bot API 將 QR Code 圖片直接傳回聊天室
    TG->>User: 於 Telegram 視窗中顯示 QR Code
    User->>VM: 掃描條碼並建立加密通道 (UDP 51820)
    Note over User,VM: 高速加密通道運行中
    User->>TG: 輸入 /del 指令
    TG->>GCF: 發送 Webhook 刪除請求
    GCF->>GCE: 銷毀 VM 實例與磁碟 (計費立即中止)
```

---

## 專案目錄結構

```text
GCP-Telegram-VPN-Bot/
├── assets/
│   └── demo_interaction.png # 實際操作互動截圖與展示圖資
├── .gitignore               # Git 忽略清單 (金鑰、日誌、虛擬環境)
├── AGENTS.md                # AI 代理協作指導手冊
├── main.py                  # 無伺服器函式 Webhook 進入點與 GCE 排程核心
├── README.md                # 英文技術說明文件
├── README_zh.md             # 繁體中文技術說明文件
└── requirements.txt         # Python 執行期依賴清單
```

---

## 環境前置準備

1. **Google Cloud Platform 專案**: 具備已啟用帳單之有效 GCP 帳號與專案。
2. **Google Cloud SDK (`gcloud` CLI)**: 於本機安裝或直接使用瀏覽器中的 [Google Cloud Shell](https://shell.cloud.google.com/)。
3. **Telegram 帳號與機器人**:
   - 透過 [@BotFather](https://t.me/BotFather) 建立專屬 Bot 並取得 API Token。
   - 透過 [@userinfobot](https://t.me/userinfobot) 查詢您個人的純數字 Telegram User ID。
4. **WireGuard 客戶端**: 手機或電腦端預先安裝 WireGuard 官方應用程式 ([下載連結](https://www.wireguard.com/install/))。

---

## 密鑰與安全性組態 (Secret Manager)

為了維持原始碼庫完全脫敏，敏感憑證一律存儲於 **Google Secret Manager**：

| Secret / 環境變數名稱 | 存儲類型 | 範例格式 | 用途說明 |
|---|---|---|---|
| `TELEGRAM_BOT_TOKEN` | Secret Manager | `123456789:ABCdefGHIjklMNOpqrSTUvwxYZ` | 由 BotFather 所核發之 Telegram Bot 存取權杖。 |
| `AUTHORIZED_USER_ID` | Secret Manager | `123456789,987654321` | 允許操作此 Bot 之 Telegram 使用者數字 ID 白名單（逗號分隔）。 |
| `GCP_PROJECT_ID` | 環境變數 | `my-vpn-project-45678` | 本專案所屬之 GCP 專案代碼。 |
| `vpn-server` | 網路標籤 (Tag) | 無 | 套用於 VPN 虛擬機之網路標記，用於關聯專屬防火牆規則。 |

---

## 逐步部署指南

### 1. 啟用 Google Cloud 相關 API

請在終端機或 Google Cloud Shell 中執行以下指令：

```bash
gcloud services enable \
  cloudfunctions.googleapis.com \
  run.googleapis.com \
  artifactregistry.googleapis.com \
  cloudbuild.googleapis.com \
  compute.googleapis.com \
  secretmanager.googleapis.com
```

---

### 2. 建立 Google Secret Manager 密鑰

請將變數內容替換為您的實際金鑰與個人 ID：

```bash
# 儲存 Telegram Bot Token
printf "您的_TELEGRAM_BOT_TOKEN" | gcloud secrets create TELEGRAM_BOT_TOKEN --data-file=-

# 儲存授權的 Telegram User ID (多個請用逗號隔開)
printf "您的_TELEGRAM_USER_ID" | gcloud secrets create AUTHORIZED_USER_ID --data-file=-
```

---

### 3. 設定 Cloud IAM 權限與虛擬私有雲防火牆

Cloud Functions 預設服務帳戶必須擁有存取 Secret Manager 以及管理 Compute Engine 虛擬機器的權限：

```bash
PROJECT_ID=$(gcloud config get-value project)
PROJECT_NUMBER=$(gcloud projects describe "$PROJECT_ID" --format="value(projectNumber)")
SERVICE_ACCOUNT="${PROJECT_NUMBER}-compute@developer.gserviceaccount.com"

# 授予讀取 Secret Manager 密鑰權限
gcloud projects add-iam-policy-binding "$PROJECT_ID" \
  --member "serviceAccount:${SERVICE_ACCOUNT}" \
  --role "roles/secretmanager.secretAccessor"

# 授予管理 Compute Engine (建立/刪除虛擬機) 權限
gcloud projects add-iam-policy-binding "$PROJECT_ID" \
  --member "serviceAccount:${SERVICE_ACCOUNT}" \
  --role "roles/compute.admin"

# 建立允許 WireGuard UDP 連線的專屬防火牆規則
gcloud compute firewall-rules create allow-wireguard-vpn \
  --direction=INGRESS \
  --priority=1000 \
  --network=default \
  --action=ALLOW \
  --rules=udp:51820 \
  --source-ranges=0.0.0.0/0 \
  --target-tags=vpn-server
```

---

### 4. 部署 Google Cloud Functions (第 2 代)

使用 Python 3.11 環境部署 `main.py`：

```bash
gcloud functions deploy vpn-bot \
  --gen2 \
  --runtime=python311 \
  --region=asia-northeast1 \
  --source=. \
  --entry-point=deploy_vpn \
  --trigger-http \
  --allow-unauthenticated \
  --set-env-vars GCP_PROJECT_ID=$(gcloud config get-value project) \
  --memory=512MB \
  --timeout=60s
```

> **注意**：設定 512MB 記憶體是為了確保 Python 在載入 Google Cloud SDK 龐大函式庫時不會觸發記憶體不足 (OOM) 閃退。

---

### 5. 註冊 Telegram Webhook 網址

取得剛剛部署完成的 Cloud Function 網址，並向 Telegram 伺服器註冊 Webhook：

```bash
FUNCTION_URL=$(gcloud functions describe vpn-bot --gen2 --region=asia-northeast1 --format="value(serviceConfig.uri)")
BOT_TOKEN=$(gcloud secrets versions access latest --secret=TELEGRAM_BOT_TOKEN)

curl -s "https://api.telegram.org/bot${BOT_TOKEN}/setWebhook?url=${FUNCTION_URL}"
```

---

## 機器人指令與操作指南

| 指令 | 動作行為 | 功能細節說明 |
|---|---|---|
| `/start` | 歡迎畫面 | 顯示歡迎訊息與可用指令快速清單。 |
| `/new` | 建立 VPN 節點 | 彈出區域選擇按鈕選單，點選指定地區後自動於 GCP 啟動 VM 並傳回 QR Code。 |
| `/status` | 查詢節點狀態 | 列出當前運作中的 VPN 伺服器、外部 IP、地理區域與已運行時間。 |
| `/del` | 立即銷毀所有實例 | 瞬間刪除專案下所有活躍的 VPN VM 實例與對應磁碟，立刻停止計費。 |
| `/log` | 系統診斷報告 | 輸出當前 GCP 專案 ID、運作中實例計數與配額監控狀態。 |

---

## 支援之全球節點與區域

點擊選單即可隨選在下列全球 9 大 Google Cloud 數據中心建立跳板節點：

| 地理位置 | 區域代碼 (Zone) | 最佳應用情境 |
|---|---|---|
| 🇹🇼 **台灣 (Taiwan)** | `asia-east1-b` | 東亞極低延遲連線、台灣在地 IP 需求 |
| 🇯🇵 **東京 (Tokyo)** | `asia-northeast1-b` | 日本原生高頻寬影音串流與遊戲服務 |
| 🇸🇬 **新加坡 (Singapore)** | `asia-southeast1-b` | 東南亞跨國商務與網路樞紐 |
| 🇺🇸 **愛荷華 (Iowa - 美中)** | `us-central1-a` | 美國中部骨幹網路路由 |
| 🇺🇸 **奧勒岡 (Oregon - 美西)** | `us-west1-b` | 跨太平洋傳輸優化與美西連線 |
| 🇺🇸 **南卡羅來納 (S. Carolina - 美東)** | `us-east1-b` | 美國東岸高速節點 |
| 🇬🇧 **倫敦 (London)** | `europe-west2-c` | 英國與西歐低延遲環境 |
| 🇩🇪 **法蘭克福 (Frankfurt)** | `europe-west3-c` | 歐洲核心樞紐，高規格資料保護傳輸 |
| 🇳🇱 **荷蘭 (Netherlands)** | `europe-west4-a` | 西歐網際網路核心互聯中心 |

---

## 高可用性與成本架構設計

- **Swap 虛擬記憶體防護機制**: GCP `f1-micro` 實例僅具備約 600MB 實體記憶體。本專案啟動腳本會在安裝任何套件前於系統磁碟建立 1GB 的 Swapfile，確保 Debian 在 `apt-get` 與核心模組編譯時絕對不會觸發 OOM Killer。
- **防止盜用與資源消耗**: 所有非白名單使用者的指令均會被即時攔截，且不會觸發任何後端 GCP API 呼叫，徹底阻絕惡意消耗配額。
- **零殘留隱私架構**: 節點採拋棄式設計，隨開隨用，銷毀後虛擬機器本機日誌與暫存完全清空。

---

## 商標宣告與授權條款

### 軟體原始碼授權
Copyright (c) 2026 Max97k. 保留所有權利 (**[All Rights Reserved](LICENSE)**)。

### 商標與第三方宣告
- **Google Cloud Platform®**、**GCP®** 與 **Compute Engine™** 均為 Google LLC 之商標或註冊商標。
- **Telegram®** 為 Telegram FZ-LLC 之註冊商標。
- **WireGuard®** 為 Jason A. Donenfeld 之註冊商標。
- **OpenVPN®** 為 OpenVPN Inc. 之註冊商標。
- 本專案提及之所有其他商標與服務標章均屬其各自權利人所有。
