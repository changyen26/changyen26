# 謝長諺 Chang-Yen Hsieh

**物聯網 × 全端｜IoT × Full-stack** — 從感測器、ESP32 韌體，到 REST API、資料庫與即時儀表板，一條線自己做完。
From sensors and ESP32 firmware to REST APIs, databases and live dashboards — end to end.

- 🎓 朝陽科技大學 航空科技研究所 碩士班；學士 資訊與通訊系（Chaoyang University of Technology）
- 🔧 目前方向：後端工程師／物聯網工程師（Backend / IoT Engineer）
- 🌐 作品集 Portfolio：[changyen26.github.io](https://changyen26.github.io)

## 技術 Tech

| 類別 | 使用過 |
|---|---|
| 嵌入式 Embedded | ESP32 / ESP32-S3、Arduino、PlatformIO、I²C 感測器（INA219、BME280）、伺服馬達 |
| 後端 Backend | Python（Flask、FastAPI）、Node.js（Fastify）、SQLAlchemy、MySQL、PostgreSQL、SQLite |
| 前端 Frontend | React、TypeScript、Next.js、Vite、Tailwind |
| 部署與維運 DevOps | Docker、nginx、gunicorn、Cloudflare（Workers、R2）、Sentry、備份還原演練 |
| 即時資料 Realtime | Server-Sent Events、REST ingest API |

## 精選作品 Featured

### 🌞 [wind-solar-iot-monitor](https://github.com/changyen26/wind-solar-iot-monitor) — EcoHelix 風光互補發電監控（智慧農業）
ESP32 雙軸追日（光敏電阻＋伺服）、風機／太陽能電壓電流量測 → HTTPS 上傳 Flask API → SSE 即時推到 React 儀表板。
負責整套資訊系統（外型由工設團隊設計）。含安全修補、pytest 測試、Docker 部署。

### 🩺 [smart-medical-iot-monitor](https://github.com/changyen26/smart-medical-iot-monitor) — 智慧醫療 IoT 監測系統
RFID 刷卡辨識身分、量測生理參數上傳雲端，規則式專家系統（19 條規則）即時產生警報；病患／醫生分權限的 React 儀表板，附瀏覽器 IoT 模擬器與 pytest 測試。

### ⚡ [backend-framework-benchmark](https://github.com/changyen26/backend-framework-benchmark) — 同一支 API，三種框架實測
把真實產品的列表 API 用 Flask、FastAPI、Fastify 各寫一份壓測（假資料可重現）。
結論：Fastify 單筆查詢快約 12 倍但記憶體約 6 倍；FastAPI 預設寫法列表反而比 Flask 慢，改一行回應方式快 50%。

### 🏢 公司系統（不公開原始碼）
共同開發宗教平台（信眾網站、廟方後台、平台後台，1,500+ 支 API）與公司內部 ERP；負責架構、測試、部署維運、資安測試與備份還原演練。

### 🏅 研究與獲獎
- 5 面國際發明金牌（IIIC 2023／2024／2025、ITEX 2026 ×2），國內外競賽共 23 項獎項
- 4 項新型專利獲證（M655946、M656262、M657451、M681540），2 項發明專利申請中
- 6 篇研討會論文，含 iCAST 2025（IEEE）〈Solar-Powered Smart Agricultural Sensing Node System with Cloud-Based Visualization〉
- 2025 國際傑出發明家創新發明菁英獎，2026 年獲總統接見表揚
