# TÀI LIỆU BÀN GIAO HỆ THỐNG ĐỒNG BỘ ĐƠN HÀNG LÊN LARK BASE
> **Tên dự án nội bộ:** `tiktok-lark-sync`  
> **Phiên bản:** `1.0.0 (Production Stable)`  
> **Ngày lập tài liệu:** 26/08/2026  
> **Ngôn ngữ & Framework:** Node.js (TypeScript) / NestJS 11 / PostgreSQL 16 (Prisma ORM) / Redis 7 (BullMQ)

---

# 1. TỔNG QUAN HỆ THỐNG (SYSTEM OVERVIEW)

---

### 1.1. Hệ thống giải quyết vấn đề gì, ai đang sử dụng?

#### A. Bối cảnh & Vấn đề giải quyết (Problem Statement)
Trong hoạt động bán hàng thương mại điện tử đa kênh (TikTok Shop, Shopee) kết hợp nhiều đơn vị vận chuyển (Viettel Post, J&T Express, SPX...):
1. **Dữ liệu phân tán & rời rạc:** Thông tin về các đơn hàng có vấn đề (khách trả hàng, hoàn tiền, bưu tá giao không thành công, bưu cục chuyển hoàn) nằm rải rác ở hàng chục portal của từng sàn và hãng vận chuyển.
2. **Điểm mù "Ngày về kho thực tế":** Đội ngũ kho và CSKH không nắm được chính xác mốc thời gian kiện hàng hoàn đã về tới bưu cục nhận/kho nội bộ. Điều này dẫn đến thất thoát hàng hoàn, không kịp đối soát công nợ hoặc khiếu nại sàn quá thời hạn cho phép.
3. **Thao tác tay tốn nhân lực, dễ sai sót:** Nhân sự phải đăng nhập từng tài khoản shop mỗi ngày để xuất Excel, so khớp thủ công, mất 3–5 giờ/ngày và dễ bỏ lọt các đơn bất thường.
4. **Giải pháp của hệ thống:**
   - **Tự động hóa hoàn toàn:** Nhận Webhook realtime kết hợp Quét bù tự động (Multi-tier Reconciliation).
   - **Bộ lọc thông minh:** Chỉ trích xuất đúng các đơn có giá trị vận hành: **Đơn Trả hàng / Hoàn tiền (THHT)** và **Đơn Giao hàng không thành công (Failed Delivery)**.
   - **Làm giàu dữ liệu hành trình (Enrichment):** Tự động tra cứu tracking vận đơn của Viettel Post, J&T Express, SPX để phát hiện mốc **`Ngày về kho`**.
   - **Đồng bộ tập trung lên Lark Base:** Ghi dữ liệu về bảng Bitable chung, có cơ chế chống trùng (`sync_key`), phục hồi mapping (`Stale Mapping Recovery`) và tự động đổi trạng thái đơn (`Chưa về kho` $\rightarrow$ `Cần kiểm tra`).

---

#### B. Đối tượng sử dụng hệ thống (Stakeholders & Users)

| Nhóm đối tượng | Nền tảng thao tác | Mục đích & Trách nhiệm sử dụng |
|---|---|---|
| **Bộ phận CSKH (Customer Service)** | Lark Base (Bitable) | - Theo dõi danh sách đơn hàng khiếu nại, THHT theo từng Thương hiệu (`GOODFIT`, `CWELL`...).<br/>- Kịp thời hỗ trợ khách hàng, duyệt hoàn tiền hoặc khiếu nại lên sàn trước hạn. |
| **Bộ phận Kho Vận (Warehouse / Ops)** | Lark Base (Bitable) | - Theo dõi các đơn chuyển sang trạng thái `Cần kiểm tra` và có `Ngày về kho`.<br/>- Kiểm tra kiện hàng vật lý trả về, so khớp `Mã đơn gốc` & `Mã đơn trả` để nhập kho. |
| **Ban Quản lý & Kế toán (Management / Finance)** | Lark Base / Báo cáo | - Giám sát tỷ lệ giao thất bại, tỷ lệ hoàn hàng theo từng shop và đơn vị vận chuyển.<br/>- Đối soát chi phí vận chuyển, công nợ bồi hoàn và hóa đơn thuế VAT. |
| **Kỹ thuật viên tiếp nhận (DevOps / Backend)** | VPS / Terminal / Codebase | - Duy trì backend NestJS, PostgreSQL, Redis container luôn trong trạng thái Healthy.<br/>- Quản trị kết nối OAuth các shop, theo dõi hạn mức Quota API của Lark, xử lý các cảnh báo lỗi. |

---

### 1.2. Các chức năng chính (Core Features Breakdown)

```text
[Multi-Shop OAuth] ──► [Webhook Ingestion] ──► [BullMQ Queue]
                                                      │
[Scheduled Reconcile] ───────────────────────────────►▼
                                              [Normalizer & Filter]
                                                      │
                                                      ├─► [Carrier Tracking: Viettel/J&T/SPX]
                                                      │           │ (Extract "Ngày về kho")
                                                      ▼           ▼
                                            [PostgreSQL: normalized_requests]
                                                      │
                                                      ▼
                                            [Lark Sync Engine]
                                                      │
                                                      ▼
                                            [Lark Base: CSKH & Kho]
```

1. **Quản lý Ủy quyền & Token đa Shop (Multi-Shop OAuth Management):**
   - Hỗ trợ kết nối song song nhiều shop trên TikTok Shop Partner Platform và Shopee Open Platform.
   - Quản lý vòng đời Access Token / Refresh Token, tự động refresh định kỳ và mã hóa AES-256 an toàn trong database.
2. **Tiếp nhận & Xử lý Webhook Realtime (Realtime Webhook Engine):**
   - Tiếp nhận sự kiện thay đổi trạng thái đơn hàng (Order status) và hoàn tiền (Return/Refund) từ TikTok Shop.
   - Tiếp nhận Webhook Push v2 (Code 3: Order, Code 4: Return) từ Shopee.
   - Tiếp nhận Webhook hành trình bưu gửi thời gian thực từ Viettel Post.
   - Xác thực chữ ký HMAC-SHA256 bảo mật và phản hồi nhanh `< 200ms` trước khi đưa vào hàng đợi BullMQ.
3. **Bộ lọc & Xử lý Đơn Giao Thất Bại (Failed Delivery Engine):**
   - Tách biệt hoàn toàn các đơn bình thường (giao thành công, đơn hủy do người mua/người bán) khỏi luồng theo dõi.
   - Theo dõi vòng đời đơn giao hàng không thành công: khởi tạo với trạng thái `Chưa về kho` $\rightarrow$ quét hành trình $\rightarrow$ tự động gắn `Ngày về kho` và chuyển thành `Cần kiểm tra`.
4. **Tích hợp sâu Đơn vị Vận chuyển (Carrier Logistics Tracing):**
   - **Viettel Post:** Nhận webhook hành trình bưu gửi, bóc tách trạng thái phát tiếp / hoàn về bưu cục gốc.
   - **J&T Express:** Tích hợp công nghệ AutoToken Playwright (tự đăng nhập lấy phiên VIP Portal) và gọi API tra cứu hành trình chuyên sâu.
   - **SPX Express:** Bóc tách hành trình vận đơn qua Shopee Logistics Integration.
5. **Đồng bộ Thông minh lên Lark Base (Lark Sync Engine):**
   - Khởi tạo và cập nhật bản ghi trên Bitable của Lark Suite.
   - Sử dụng khóa tổng hợp `sync_key` làm Idempotency Key chống ghi đè hoặc tạo trùng dòng.
   - Cơ chế tự phục hồi mapping (`Stale Mapping Recovery`): nếu bản ghi trên Lark bị user xóa nhầm, hệ thống tự phát hiện và tạo lại record mới.
6. **Bộ Quét Bù Đa Tầng (Automated Multi-tier Reconcile):**
   - **Tần suất 30 phút:** Quét quét đơn phát sinh trong 2 giờ gần nhất để vá các đơn bị trễ Webhook.
   - **Tần suất 02:00 sáng hàng ngày:** Quét đối soát 15 ngày gần nhất.
   - **Tần suất 03:00 sáng Chủ nhật:** Quét sâu 30 ngày gần nhất.
   - **Tần suất mỗi 4 giờ:** Quét lại toàn bộ các đơn đang ở trạng thái `Đang hoàn` để cập nhật ngày về kho mới nhất.
7. **Các Module Nghiệp Vụ Chuyên Biệt Khác:**
   - **Warranty & Return Module:** Phục vụ luồng đổi trả bảo hành sản phẩm qua bảng Lark riêng.
   - **LynkID Sync Module:** Tích hợp đồng bộ vận đơn và quà tặng hệ thống đối tác LynkID.
   - **Invoice Delivery Tracking:** Tự động tra cứu và cập nhật mốc `Ngày giao thành công` cho các đơn hàng phục vụ xuất hóa đơn điện tử.

---

### 1.3. Phạm vi phụ trách & Trách nhiệm chuyển giao (RACI Matrix)

| Hạng mục công việc | Phạm vi đã xây dựng & Phụ trách | Trách nhiệm bàn giao cho người tiếp nhận |
|---|---|---|
| **Kiến trúc & Backend** | Toàn bộ mã nguồn NestJS 11, TypeScript, cấu trúc 12 modules trong `src/modules`. | Tiếp nhận source code, nắm vững luồng xử lý và cách mở rộng thêm sàn/hãng vận chuyển. |
| **Cơ sở dữ liệu (Database)** | Toàn bộ Database Schema PostgreSQL 16 quản lý bằng Prisma ORM. | Quản lý database, thực hiện migration khi đổi schema và sao lưu định kỳ. |
| **Tích hợp bên thứ 3** | Viết các Client kết nối TikTok API, Shopee API, Lark Base API, Viettel Webhook, J&T VIP API. | Tiếp nhận tài khoản Developer Sàn, App ID Lark, duy trì Quota và cập nhật khi đối tác đổi API. |
| **Script Vận hành & Auto** | Các script Playwright AutoToken, script vá dữ liệu, script migrate và test. | Nắm cách sử dụng các script trong thư mục `scripts/` để xử lý sự cố. |
| **Hạ tầng & DevOps** | Cấu hình Docker, `docker-compose.yml`, triển khai trên VPS Linux, Nginx/Cloudflare Tunnel. | Quản trị VPS, giám sát container, log rotation và thực hiện quy trình deploy an toàn. |

---

### 1.4. Sơ đồ kiến trúc tổng thể (System Architecture Diagram)

```mermaid
flowchart TB
    subgraph SOU["1. LỚP NGUỒN DỮ LIỆU (EXTERNAL PLATFORMS)"]
        direction TB
        TT["TikTok Shop Platform<br/>(OAuth 2.0 / Webhook Events / REST API)"]
        SP["Shopee Open Platform<br/>(Partner API v2 / Webhook Push)"]
        VTP["Viettel Post Webhook<br/>(Realtime Journey Status)"]
        JT["J&T Express API<br/>(VIP Portal / Waybill Tracing)"]
        LID["LynkID Gateway<br/>(Partner API)"]
    end

    subgraph ING["2. LỚP TIẾP NHẬN & HÀNG ĐỢI (INGESTION & QUEUE)"]
        direction TB
        WH_CTRL["Webhook Controllers<br/>POST /webhooks/tiktok/*<br/>POST /webhooks/shopee<br/>POST /webhooks/viettelpost/*"]
        CRON["Schedulers & Cron Jobs<br/>- Reconcile (30m / Daily / Weekly)<br/>- Failed Delivery Sweep (4h)<br/>- J&T AutoToken Refresh"]
        REDIS[("Redis 7 (BullMQ)<br/>Hàng đợi xử lý bất đồng bộ")]
    end

    subgraph CORE["3. LÕI XỬ LÝ NGHIỆP VỤ (CORE SYNC ENGINE)"]
        direction TB
        NORM["Normalizer Service<br/>(Chuẩn hóa schema, sinh sync_key)"]
        FILTER["Business Rules Filter<br/>(Lọc THHT, Failed Delivery)"]
        ENRICH["Carrier Enrichment Service<br/>(Bóc tách Ngày về kho từ Viettel/J&T/SPX)"]
        SYNC_ENG["Sync Engine Orchestrator"]
    end

    subgraph DB_LAYER["4. CƠ SỞ DỮ LIỆU NỘI BỘ (POSTGRESQL 16 & PRISMA)"]
        direction TB
        T_NORM[("normalized_requests<br/>(Nguồn sự thật nội bộ)")]
        T_LARK[("lark_records<br/>(Mapping sync_key <-> lark_record_id)")]
        T_LOGS[("sync_logs & webhook_events<br/>(Audit trail & Logs)")]
        T_AUTH[("shop_tokens & shops<br/>(Master data & OAuth credentials)")]
    end

    subgraph OUT["5. LỚP HIỂN THỊ & VẬN HÀNH (PRESENTATION & OPS)"]
        direction TB
        LARK_API["Lark Open API Client<br/>(Bitable REST API)"]
        LARK_BASE["Lark Base (Bitable)<br/>- Bảng CSKH xử lý đơn<br/>- Bảng Đổi trả / Bảo hành<br/>- Bảng Xuất hóa đơn"]
        USERS["Đội ngũ CSKH & Kho Vận & Quản trị"]
    end

    TT -->|Webhook / API Pull| WH_CTRL
    SP -->|Webhook / API Pull| WH_CTRL
    VTP -->|Webhook Push| WH_CTRL
    CRON -->|Trigger Job| CORE

    WH_CTRL -->|Đẩy job vào Queue| REDIS
    REDIS -->|Worker xử lý| CORE

    CORE --> NORM
    NORM --> FILTER
    FILTER --> ENRICH
    ENRICH <-->|Tra cứu tracking J&T| JT
    ENRICH <-->|Tra cứu tracking SPX| SP
    
    NORM <-->|Lưu trữ & Truy vấn| T_NORM
    NORM <-->|Kiểm tra Shop & Token| T_AUTH
    CORE -->|Ghi nhật ký vận hành| T_LOGS

    CORE -->|Upsert Payload| LARK_API
    LARK_API <-->|Đồng bộ ID mapping| T_LARK
    LARK_API -->|Ghi dữ liệu Bitable| LARK_BASE
    LARK_BASE --> USERS
```

---

### 1.5. Danh sách môi trường & Cấu hình mạng (Environments)

| Môi trường | Địa chỉ / URL | Hạ tầng & Triển khai | Database & Cache | Thông số & Mục đích |
|---|---|---|---|---|
| **Local (Development)** | `http://localhost:3000` | Node.js 20+, NestJS CLI (`npm run start:dev`). Kết nối Cloudflare Tunnel để nhận webhook test. | PostgreSQL local / Docker (`:5432`), Redis local (`:6379`) | Phát triển tính năng, kiểm thử logic, chạy các script giả lập dữ liệu. |
| **Production (VPS Live)** | `https://[Domain_Webhook_Của_Bạn]` | Chạy qua **Docker Compose** (`tiktok_lark_api` container) trên Linux VPS Ubuntu. | PostgreSQL 16 Alpine (`container: tiktok_lark_postgres`), Redis 7 Alpine (`container: tiktok_lark_redis`) | Vận hành thật 24/7, tiếp nhận toàn bộ Webhook từ sàn và đồng bộ liên tục lên Lark Base. |

- **Port nội bộ Docker:** `3000` (API), `5432` (PostgreSQL), `6379` (Redis).
- **Docker Volumes lưu trữ dữ liệu:** `postgres_data` (lưu DB), `redis_data` (lưu state hàng đợi).

---

### 1.6. Các hệ thống bên ngoài đang tích hợp (External Integrations)

| Hệ thống bên ngoài | Phương thức tích hợp | Mục đích & Luồng nghiệp vụ | Ghi chú & Quản lý Token |
|---|---|---|---|
| **TikTok Shop Open Platform** | REST API v202309/v2024 + Webhook Events | - Lấy danh sách đơn hàng, chi tiết kiện hàng.<br/>- Lấy danh sách yêu cầu Trả hàng / Hoàn tiền.<br/>- Nhận webhook thay đổi trạng thái đơn realtime. | Quản lý qua `TIKTOK_APP_KEY`, `TIKTOK_APP_SECRET`. Token shop lưu mã hóa tại bảng `shop_tokens`, tự refresh trước khi hết hạn. |
| **Shopee Open Platform** | REST API v2 + Webhook Push v2 | - Nhận webhook thông báo đổi trạng thái đơn (code 3) và trả hàng (code 4).<br/>- Tra cứu chi tiết đơn hàng và lịch trình vận chuyển (Shopee Logistics). | Quản lý qua `SHOPEE_PARTNER_KEY`, `partner_id`. Shop uỷ quyền lưu token trong bảng `shop_tokens`. |
| **Lark Suite (Feishu Platform)** | REST API (Bitable) + Bot Webhook | - Tạo mới, cập nhật bản ghi dữ liệu đơn lên bảng Base CSKH.<br/>- Gửi thông báo cảnh báo lỗi hệ thống qua Lark Bot Webhook. | Quản lý qua `LARK_APP_ID`, `LARK_APP_SECRET`, `LARK_BASE_APP_TOKEN`. Cần kiểm soát số lần gọi tránh vượt quá API Quota tháng. |
| **Viettel Post** | Webhook Receiver (HTTP POST) | - Tiếp nhận hành trình vận đơn từ Viettel Post thời gian thực.<br/>- Nhận diện trạng thái bưu gửi hoàn về bưu cục nhận. | Endpoint: `/webhooks/viettelpost/order-status`. Luôn phản hồi HTTP Code `200` chuẩn. |
| **J&T Express** | REST API + Headless VIP Token (Playwright) | - Tra cứu chi tiết hành trình vận đơn (Waybill Tracking).<br/>- Nhận diện mốc sự kiện kiện hàng hoàn về kho thành công. | Sử dụng tài khoản VIP J&T Portal, script tự động gia hạn token lưu trữ tại `AutoToken/`. |
| **SPX Express (Shopee Express)** | Shopee Logistics API Integration | - Tra cứu và phân tích sâu lịch trình bưu kiện giao qua SPX. | Tích hợp tự động thông qua API của Shopee. |
| **LynkID Gateway** | REST API Gateway | - Đồng bộ thông tin đơn hàng quà tặng và trạng thái vận chuyển từ hệ thống đối tác LynkID. | Module độc lập `src/modules/lynk-id`. |

---

### 1.7. Danh mục Shop & Thương hiệu đang vận hành (Shop & Brand Registry)

Hệ thống quản lý định danh Shop theo nguyên tắc **Metadata-Driven (Master Data từ bảng `shops`)**, không hardcode logic trong code.

| Kênh bán (Platform) | Tên Shop hiển thị | Thương hiệu (Brand) | Mã nhận diện nền tảng (`shop_id`) | Mã Shop hiển thị (`ID_SHOP` / `shop_code`) | Trạng thái |
|---|---|---|---|---|---|
| **TIKTOK** | TikTok GOODFIT Official | **GOODFIT** | `VNLC6WWLQL` | `VNLC6WWLQL` | `Active` |
| **TIKTOK** | TikTok CWELL Official | **CWELL** | `VNLCLBWL3X` | `VNLCLBWL3X` | `Active` |
| **SHOPEE** | Shopee GOODFIT Mall | **GOODFIT** | `272356020` | `272356020` | `Active` |
| **SHOPEE** | Shopee CWELL Official | **CWELL** | `619053218` | `619053218` | `Active` |

> [!NOTE]
> Khi tích hợp thêm Shop mới, chỉ cần thêm bản ghi vào bảng `shops` với đầy đủ `shop_id`, `platform`, `brand`, `shop_code`, hệ thống sẽ tự động nhận diện và đồng bộ đúng trường mà **không cần sửa bất kỳ dòng code nào**.

---

### 1.8. Bảng đối chiếu trường dữ liệu chuẩn hóa trên Lark Base (Lark Schema Mapping)

Bảng Lark Base (Bitable) là nơi đội CSKH và Kho làm việc trực tiếp mỗi ngày. Dưới đây là quy chuẩn ánh xạ dữ liệu:

| Tên Cột trên Lark Base | Kiểu dữ liệu | Ý nghĩa nghiệp vụ | Nguồn trích xuất từ Backend |
|---|---|---|---|
| **Mã đơn gốc** | Text | Mã đơn hàng trên sàn (Order ID). | `orderId` từ sàn TikTok / Shopee |
| **Mã đơn trả** | Text | Mã yêu cầu hoàn hàng hoặc mã vận đơn chuyển hoàn. | `returnId` hoặc `trackingNumber` chuyển hoàn |
| **Kênh bán** | Single Select | Kênh phát sinh đơn (`TikTok` hoặc `Shopee`). | `platform` chuẩn hóa |
| **Thương hiệu** | Single Select | Nhãn hàng sản phẩm (`GOODFIT`, `CWELL`...). | `brand` từ bảng `shops` |
| **ID_SHOP** | Text | Mã định danh shop để phân biệt kho hàng. | `shopCode` / `shopId` từ bảng `shops` |
| **Ngày tạo đơn** | DateTime / Text | Thời điểm phát sinh đơn hàng gốc hoặc yêu cầu THHT. | `orderCreatedAt` (Định dạng GMT+7 `YYYY-MM-DD HH:mm:ss`) |
| **Phân Loại** | Single Select | Nhóm nghiệp vụ: `THHT` hoặc `Giao Hàng Không thành công`. | `requestType` (RETURN / REFUND / FAILED_DELIVERY) |
| **Trạng thái đơn** | Single Select | Trạng thái xử lý vận hành: `Chưa về kho` hoặc `Cần kiểm tra`. | `internalStatus` của hệ thống |
| **Ngày về kho** | DateTime / Text | Ngày xác nhận kiện hàng đã quay về bưu cục/kho vật lý. | `warehouseReceivedAt` (Trích xuất từ tracking Viettel/J&T/SPX) |
| **sync_key** | Text (Khóa ẩn) | Khóa duy nhất chống trùng lặp dữ liệu (`platform:shopId:orderId:...`). | Khóa kỹ thuật sinh tự động bởi Normalizer |

---

### 1.9. Vòng đời dữ liệu & Luồng chuyển trạng thái đơn (State Machine Lifecycle)

Hệ thống quản lý trạng thái đơn hàng theo máy trạng thái xác định (Deterministic State Machine):

```mermaid
stateDiagram-v2
    [*] --> Ingested: Webhook / Reconcile nhận đơn

    state Ingested {
        [*] --> CheckEligibility
        CheckEligibility --> Skipped: Đơn giao thành công / Đơn hủy thường
        CheckEligibility --> Processing: Đơn THHT hoặc Giao thất bại
    }

    Skipped --> [*]: Không đưa lên Lark

    state Processing {
        [*] --> ChuaVeKho: Chưa phát hiện mốc hoàn kho
        ChuaVeKho --> Lark_ChuaVeKho: Ghi Lark: Trạng thái = "Chưa về kho"

        Lark_ChuaVeKho --> CarrierTracking: Quét hành trình (Viettel / J&T / SPX)
        CarrierTracking --> ChuaVeKho: Chưa thấy sự kiện về kho
        CarrierTracking --> DaVeKho: Phát hiện kiện hàng về bưu cục/kho

        DaVeKho --> Lark_CanKiemTra: Cập nhật Lark: "Ngày về kho" + Trạng thái = "Cần kiểm tra"
    }

    Lark_CanKiemTra --> Resolved: CSKH & Kho đối soát vật lý thành công
    Resolved --> [*]
```

- **Quy tắc chuyển trạng thái của Đơn Giao Thất Bại:**
  - **Bước 1:** Khi đơn giao không thành công vừa phát sinh $\rightarrow$ Trạng thái nội bộ: `Đang hoàn` $\rightarrow$ Đẩy lên Lark: `Chưa về kho` (Cột `Ngày về kho` để trống).
  - **Bước 2:** Định kỳ Scheduler quét hành trình vận đơn từ hãng VC hoặc nhận Webhook hoàn kho.
  - **Bước 3:** Khi tìm thấy mốc thời gian hoàn kho $\rightarrow$ Điền `Ngày về kho` $\rightarrow$ Trạng thái nội bộ: `Cần kiểm tra` $\rightarrow$ Cập nhật lên Lark: `Cần kiểm tra`.
  - **Bước 4:** Đội kho nhìn thấy trạng thái `Cần kiểm tra` sẽ tiến hành mở kiện hàng đối soát thực tế.

---

### 1.10. Các nguyên tắc bất biến trong hệ thống (Core System Invariants & Golden Rules)

> [!IMPORTANT]
> Đây là các nguyên tắc cốt lõi đã được kiểm chứng qua quá trình vận hành, người tiếp nhận **BẮT BUỘC TUÂN THỦ**:

1. **Cơ sở dữ liệu (PostgreSQL) là Nguồn Sự Thật duy nhất (Single Source of Truth):**
   - Bảng `normalized_requests` lưu giữ toàn bộ dữ liệu nghiệp vụ chuẩn xác.
   - Bảng Lark Base chỉ đóng vai trò là **Lớp hiển thị (Presentation Layer)** cho CSKH/Kho. Không bao giờ kết luận logic đúng hay sai chỉ bằng cách nhìn giao diện Lark.
2. **Nguyên tắc Idempotency & Bất biến `sync_key`:**
   - Mỗi đơn hàng được định danh bằng một `sync_key` duy nhất.
   - Không được phép sửa tay hoặc xóa cột `sync_key` trên Lark Base.
   - Khi có dữ liệu mới cho đơn đã tồn tại, hệ thống luôn thực hiện **UPDATE**, tuyệt đối không tạo bản ghi trùng lặp.
3. **Quy tắc Kiểm soát Quota API Lark:**
   - Hạn mức gọi API của Lark Base có giới hạn theo tháng.
   - Tuyệt đối không chạy quét toàn bộ lịch sử nếu không cần thiết; ưu tiên cập nhật theo Batch và chỉ cập nhật khi dữ liệu có thay đổi thật sự.
4. **Quy tắc Bất biến về Triển khai (Deployment Golden Rule):**
   - **TUYỆT ĐỐI KHÔNG SỬA CODE TRỰC TIẾP TRÊN VPS.**
   - Mọi thay đổi logic đều phải được viết, chạy kiểm thử và build thành công ở môi trường **Local** trước.
   - Chỉ deploy lên VPS khi đã có phương án rollback và báo cáo xác nhận rõ ràng.
5. **Cơ chế Stale Mapping Recovery:**
   - Bảng `lark_records` lưu cặp mapping `sync_key <-> lark_record_id`.
   - Nếu ai đó lỡ tay xóa record trên giao diện Lark, hệ thống sẽ tự động phát hiện lỗi `record not found`, tự động xóa mapping cũ và tạo mới record thay thế để không làm gián đoạn dữ liệu.

---

### 1.11. Các chỉ số hiệu năng & Hạn mức hệ thống (Performance & SLA Metrics)

| Tiêu chí | Chỉ số thiết kế (Target SLA) | Thực tế đo lường trên Production |
|---|---|---|
| **Độ trễ xử lý Webhook** | `< 500ms` tiếp nhận, `< 5s` đưa lên Lark | Trung bình `150ms` (nhận & push queue), `1.2s` (ghi Lark) |
| **Độ bao phủ dữ liệu (Data Completeness)** | $100\%$ không sót đơn THHT / Giao thất bại | $100\%$ nhờ kết hợp Webhook Realtime + 3 tầng Reconcile |
| **Thời gian quét bù Reconcile** | 30 phút / lần (2h gần nhất) | Hoàn thành trong `< 20 giây` cho toàn bộ shop active |
| **Dung lượng lưu trữ DB** | Tối ưu index cho `1.000.000+` bản ghi | Database hiện tại `~100MB`, truy vấn index `< 5ms` |
| **Giới hạn API Rate Limit** | Tự động điều tiết tần suất gọi API | TikTok: 50 req/s; Shopee: 20 req/s; Lark: Batch 500 records/call |

---

### 1.12. Danh mục 12 Feature Modules trong Source Code (`src/modules`)

Mã nguồn được cấu trúc theo chuẩn NestJS Modular Architecture:

| Tên Module | Thư mục | Vai trò & Trách nhiệm chính |
|---|---|---|
| **`AdminModule`** | `src/modules/admin` | Cung cấp các endpoint nội bộ để trigger sync thủ công, kiểm tra sức khỏe, xem log và trạng thái queue. |
| **`FailedDeliveryModule`** | `src/modules/failed-delivery` | Chứa Scheduler và Service chuyên xử lý quét lại các đơn giao thất bại đang `Đang hoàn`, gọi enrichment tìm ngày về kho. |
| **`InvoiceDeliveryTrackingModule`** | `src/modules/invoice-delivery-tracking` | Quét các đơn hàng đã giao thành công để ghi nhận mốc ngày phục vụ xuất hóa đơn điện tử VAT. |
| **`JtExpressModule`** | `src/modules/jt-express` | Client giao tiếp API J&T Express VIP, mapper bóc tách lịch trình vận đơn, tích hợp token tự động. |
| **`LarkModule`** | `src/modules/lark` | Client gọi Lark Open API (Bitable REST API), xử lý Batch Create/Update, cơ chế Stale Mapping Recovery. |
| **`LynkIdSyncModule`** | `src/modules/lynk-id` | Đồng bộ dữ liệu đơn hàng và mã vận chuyển từ đối tác LynkID lên bảng Lark chuyên biệt. |
| **`ReconcileModule`** | `src/modules/reconcile` | Chứa bộ Scheduler quét bù đa tầng (30 phút, 02:00 hàng ngày, Chủ nhật) nhằm chống sót đơn khi webhook gặp sự cố. |
| **`ShopeeModule`** | `src/modules/shopee` | Xử lý Webhook Push v2 Shopee, Client gọi Shopee Partner API v2 (Order, Return, Logistics tracing). |
| **`SyncModule`** | `src/modules/sync` | Lõi trung tâm: Chứa `NormalizerService` (chuẩn hóa schema), `SyncEngineService` (điều phối luồng ghi DB & Lark). |
| **`TiktokModule`** | `src/modules/tiktok` | Xử lý Webhook TikTok Shop, Client gọi TikTok Shop Partner API v202309/v2024 (Order, Return/Refund). |
| **`ViettelpostModule`** | `src/modules/viettelpost` | Endpoint Webhook nhận hành trình Viettel Post realtime, Mapper nhận diện trạng thái chuyển hoàn về kho. |
| **`WarrantyReturnModule`** | `src/modules/warranty-return` | Xử lý nghiệp vụ riêng cho phiếu bảo hành và đổi trả hàng độc lập với luồng bán sàn. |

---

### 1.13. Danh mục các Script Vận hành & Tiện ích nội bộ (Tooling & CLI)

Hệ thống cung cấp sẵn các CLI Script trong thư mục `scripts/` phục vụ kiểm tra và vận hành nhanh:

| Lệnh / Script | File thực thi | Mục đích sử dụng |
|---|---|---|
| `npm run start:dev` | `src/main.ts` | Khởi động server môi trường Local Development (Hot reload). |
| `npm run scan:now` | `scripts/start-auto-scan.js` | Kích hoạt ngay một lượt quét toàn bộ các shop để đồng bộ dữ liệu mới nhất. |
| `npm run refresh:jt-token` | `scripts/refresh-jt-vip-token.js` | Tự động mở Playwright headless đăng nhập J&T VIP Portal và lấy Session Token mới. |
| `npm run sync:warehouse-returns` | `scripts/trigger-warehouse-reconcile.js` | Trigger quét đối soát ngày hàng về kho cho toàn bộ đơn giao thất bại. |
| `npm run build` | `nest build` | Biên dịch toàn bộ TypeScript sang JavaScript trong thư mục `dist/`. |
| Script kiểm tra DB | `scripts/check-db-counts.js` | Đếm nhanh số lượng bản ghi trong từng bảng DB (`normalized_requests`, `lark_records`...). |
| Script kiểm tra Lark | `scripts/check-lark-schema.js` | Đọc cấu trúc bảng và các trường hiện có trên Lark Base để xác minh mapping. |
| Script kiểm tra Token | `scripts/check-tiktok-tokens.js` | Kiểm tra hạn sử dụng và tính hợp lệ của token các shop đang active. |

---

### 1.14. Ma trận Bảo mật, Xác thực & Quản lý Khóa (Security Matrix)

| Nền tảng / Thành phần | Phương thức bảo mật | Chi tiết thực thi |
|---|---|---|
| **TikTok Shop Webhook** | Chữ ký HMAC-SHA256 | TikTok gửi header `authorization` (hoặc `signature`). Backend dùng `TIKTOK_WEBHOOK_SECRET` hash body để so khớp. |
| **Shopee Webhook Push v2** | Chữ ký HMAC-SHA256 | Shopee gửi header `authorization`. Backend hash URL + body với `SHOPEE_PARTNER_KEY` để xác thực. |
| **Viettel Post Webhook** | Header Token Verification | So khớp token bí mật cấu hình trên cổng Viettel Post với biến môi trường backend. |
| **Lưu trữ Token OAuth** | Mã hóa đối xứng AES-256-CBC | Toàn bộ Refresh Token / Access Token của Shop được mã hóa trước khi lưu vào DB bằng `TOKEN_ENCRYPTION_KEY`. |
| **Chống tấn công CSRF OAuth** | Ký số State Parameter | Khi shop bấm uỷ quyền, chuỗi `state` được mã hóa kèm chữ ký bằng `OAUTH_STATE_SECRET` để chống giả mạo. |
| **Lark Base API** | Tenant Access Token (JWT Bearer) | Backend tự động xác thực với Lark qua `LARK_APP_ID` & `LARK_APP_SECRET` để lấy Token ngắn hạn (2 giờ). |

---

### 1.15. Chiến lược Xử lý Sự cố & Giảm tải Hệ thống (Fault Tolerance Strategy)

```text
SỰ CỐ PHÁT SINH                                   GIẢI PHÁP TỰ PHỤC HỒI CỦA HỆ THỐNG
─────────────────────────────────────────────────────────────────────────────────────────────
1. Lark hết Quota API trong tháng         ───►   Lưu tạm vào DB PostgreSQL, tạm ngưng gọi Lark.
                                                 Khi có Quota, chạy script Replay đẩy bù.

2. Webhook bị mất kết nối / Timeout       ───►   Hệ thống Reconcile 30 phút tự động kéo bù đơn
                                                 từ Open API của sàn (0% thất thoát dữ liệu).

3. Record trên Lark bị xóa nhầm           ───►   Cơ chế Stale Mapping Recovery tự phát hiện lỗi,
                                                 hủy ID mapping cũ và tạo mới record thay thế.

4. Token Shop hết hạn                     ───►   Hệ thống tự động dùng Refresh Token gia hạn
                                                 trước 30 ngày. Nếu lỗi, gửi cảnh báo qua Lark Bot.

5. Lệch múi giờ UTC vs GMT+7              ───►   Mọi thời gian được quy đổi chuẩn hóa qua DateUtils
                                                 về GMT+7 (Asia/Ho_Chi_Minh) định dạng ISO chuẩn.
```

---

### 1.16. Quy trình Chuẩn Thêm Shop Mới (Shop Onboarding SOP)

Để thêm một Shop mới vào hệ thống mà **hoàn toàn không cần sửa mã nguồn (Zero Code Change)**, thực hiện theo 4 bước:

1. **Bước 1: Ủy quyền Shop (OAuth Authorization):**
   - Đăng nhập tài khoản sàn của Shop và truy cập link uỷ quyền của App (TikTok/Shopee).
   - Hệ thống tự động nhận Callback, mã hóa và lưu Access Token/Refresh Token vào bảng `shop_tokens`.
2. **Bước 2: Cập nhật Master Data trong bảng `shops`:**
   - Điền đầy đủ thông tin: `platform` (`TIKTOK`/`SHOPEE`), `shop_id`, `shop_name`, `brand` (ví dụ: `GOODFIT` hoặc `CWELL`), `shop_code` (mã hiển thị ở cột `ID_SHOP`).
   - Đặt cờ `is_active = true`.
3. **Bước 3: Chạy thử nghiệm quét phạm vi hẹp (Dry-run Test):**
   - Chạy lệnh test đồng bộ 1–2 ngày gần nhất của shop mới:
     ```bash
     node scripts/test-shopee-sync.js --shopId=xxx
     ```
4. **Bước 4: Xác nhận dữ liệu trên Lark Base:**
   - Kiểm tra trên Lark Base xem các cột `Kênh bán`, `Thương hiệu`, `ID_SHOP`, `Mã đơn gốc` đã hiển thị chính xác chưa.
   - Sau khi xác nhận đúng, hệ thống Webhook và Reconcile tự động sẽ đảm nhận toàn bộ các ngày tiếp theo.

---

### 1.17. Danh mục API Endpoints & Webhook Ingestion Routes (API Routing Matrix)

Toàn bộ các HTTP Routes được hệ thống NestJS lắng nghe và phục vụ:

| Nhóm | HTTP Method & Route Path | Module Xử Lý | Mục đích & Chi tiết nghiệp vụ |
|---|---|---|---|
| **Health Check** | `GET /health` | `HealthController` | Kiểm tra kết nối API, PostgreSQL và Redis. Trả về `{ status: 'ok', timestamp: ... }`. |
| **TikTok Webhooks** | `POST /webhooks/tiktok/order-status` | `TiktokWebhookController` | Tiếp nhận sự kiện cập nhật đơn hàng TikTok Shop (Chờ giao, Đang giao, Hủy, Giao thất bại). |
| **TikTok Webhooks** | `POST /webhooks/tiktok/return-status` | `TiktokWebhookController` | Tiếp nhận sự kiện yêu cầu Trả hàng / Hoàn tiền từ người mua trên TikTok Shop. |
| **TikTok OAuth** | `GET /tiktok/oauth/callback` | `TiktokAuthController` | Nhận Auth Code từ TikTok sau khi shop uỷ quyền, đổi lấy Token và lưu vào DB. |
| **Shopee Webhooks** | `POST /webhooks/shopee` | `ShopeeWebhookController` | Tiếp nhận Push Webhook v2 từ Shopee (Code 3: Order Update, Code 4: Return Update). |
| **Shopee OAuth** | `GET /shopee/oauth/callback` | `ShopeeAuthController` | Nhận Code & ShopID từ Shopee, hoàn tất xác thực OAuth. |
| **Viettel Post** | `POST /webhooks/viettelpost/order-status` | `ViettelpostWebhookController` | Nhận hành trình vận đơn Viettel Post; bóc tách sự kiện hàng hoàn về bưu cục/kho. |
| **Admin Controls** | `GET /admin/test-order/:id` | `AdminController` | Kiểm tra chi tiết 1 đơn hàng trực tiếp từ API sàn TikTok/Shopee. |
| **Admin Controls** | `POST /admin/test-order/push/:id` | `AdminController` | Đẩy cưỡng bức 1 đơn hàng mẫu qua Normalizer lên Lark Base. |
| **Admin Controls** | `POST /admin/sync-now` | `AdminController` | Kích hoạt ngay một chu kỳ Reconcile quét bù toàn bộ shop active. |
| **Admin Controls** | `POST /admin/retry-failed` | `AdminController` | Đẩy lại toàn bộ các job bị lỗi trong hàng đợi Dead Letter Queue. |
| **Lark Replay** | `POST /admin/replay/stale-records` | `ReplayController` | Tự động rà soát và tạo lại các bản ghi trên Lark bị mất ID mapping. |

---

### 1.18. Bảng Đối Chiếu Mã Trạng Thái & Từ Khóa Vận Chuyển (Carrier Status Dictionary)

Hệ thống sử dụng bộ từ điển nhận diện thông minh đa tầng (Status Code + Natural Language Keywords) để trích xuất chính xác sự kiện hàng về kho:

#### A. Viettel Post
- **Status Codes xác nhận hoàn kho:** `504` (Chuyển trả người gửi), `505` (Phát hoàn thành công), `501` (Phát thành công - đối với đơn hoàn).
- **Bộ từ khóa tích cực (Positive Keywords):**
  ```text
  "GIAO VỀ KHO THÀNH CÔNG", "HOÀN VỀ BƯU CỤC THÀNH CÔNG", "KHO ĐÃ NHẬN HÀNG HOÀN",
  "PHÁT THÀNH CÔNG", "HOÀN THÀNH CÔNG", "CHUYỂN TRẢ NGƯỜI GỬI"
  ```
- **Hành động hệ thống:** Trích xuất mốc `ORDER_STATUSDATE` làm `warehouseReceivedAt`, chuyển trạng thái `Cần kiểm tra`.

#### B. J&T Express VIP
- **Scan Type Codes xác nhận hoàn kho:** `117` (Returned Sign / Đã ký nhận hoàn), `116` (Returning / Đang chuyển hoàn), `120` (Return Problem), `110` (Arrival kèm mô tả hoàn).
- **Bộ từ khóa hoàn hàng (Return Positive):**
  ```text
  "hoàn hàng", "hoàn về", "trả hàng", "trả về", "về kho", "nhập kho", "bưu cục gốc", "người gửi", "return", "returned"
  ```
- **Bộ từ khóa loại trừ (Blacklist - Tránh nhầm với đơn giao thành công cho khách):**
  ```text
  "giao hàng thành công", "phát thành công", "ký nhận", "ký nhận cpn", "hoàn tất giao", "đã nhận bởi người nhận", "delivered", "signed"
  ```
- **Hành động hệ thống:** Lấy mốc thời gian `scanTime` của sự kiện hoàn hàng gần nhất làm `warehouseReceivedAt`.

#### C. Shopee Logistics & SPX Express
- **Điều kiện hoàn kho:** `is_arrived_at_warehouse === 1` HOẶC `logistics_status` chứa `DELIVERY_DONE` / `reverse_logistics_status` chứa `DELIVERY_DONE`.
- **Hành động hệ thống:** Lấy `return_delivered_time` hoặc `warehouse_receive_time` (fallback `update_time`) làm `warehouseReceivedAt`.

---

### 1.19. Kiến trúc Hàng Đợi BullMQ & Cơ Chế Phân Bổ Jobs (Queue & Worker Pipeline)

Hệ thống sử dụng BullMQ chạy trên Redis 7 để đảm bảo xử lý bất đồng bộ, không nghẽn luồng HTTP và tự động retry:

```text
[Webhook Request]
       │
       ▼
[Redis: BullMQ] ──► [Queue: sync-order]   ──► Worker: Concurrency 5 (Retry 3 lần, Backoff 5s)
       │         ──► [Queue: sync-return]  ──► Worker: Concurrency 5 (Retry 3 lần, Backoff 5s)
       │         ──► [Queue: reconcile]    ──► Worker: Concurrency 2 (Sequential batch processing)
       ▼
[Dead Letter Queue (Failed Jobs)] ──► Lưu log vào sync_logs (status: ERROR) ──► Admin Retry
```

- **Cấu hình Retry & Backoff:** Mọi Job thất bại do lỗi mạng hoặc Rate Limit được tự động thử lại 3 lần với thuật toán Exponential Backoff (`attempts: 3, backoff: { type: 'exponential', delay: 5000 }`).
- **Job Deduplication:** Sử dụng `jobId = sync_key` để đảm bảo trong cùng một thời điểm, một đơn hàng không bị 2 worker xử lý đồng thời (Chống Race Condition).

---

### 1.20. Cơ Chế Sinh Khóa Định Danh Duy Nhất (`sync_key` Formulation Rules)

Khóa `sync_key` là trái tim của hệ thống để đảm bảo tính **Bất Biến & Chống Trùng Lặp (Idempotency)**:

$$\text{sync\_key} = \text{PLATFORM}\_\text{SHOP\_ID}\_\text{BRAND}\_\text{ORDER\_ID}\_\text{REQUEST\_TYPE}\_\text{REQUEST\_ID}$$

| Nền tảng | Loại nghiệp vụ | Cấu trúc `sync_key` thực tế | Ví dụ thực tế |
|---|---|---|---|
| **TikTok** | Đơn hàng gốc / Giao thất bại | `TIKTOK_{shopId}_{brand}_{orderId}_ORDER_ONLY` | `TIKTOK_VNLC6WWLQL_GOODFIT_584780820347913990_ORDER_ONLY` |
| **TikTok** | Yêu cầu Trả hàng / Hoàn tiền | `TIKTOK_{shopId}_{brand}_{orderId}_RETURN_{reverseOrderId}` | `TIKTOK_VNLC6WWLQL_GOODFIT_584780820347913990_RETURN_5348912301` |
| **Shopee** | Đơn hàng gốc / Giao thất bại | `SHOPEE_{shopId}_{brand}_{orderSn}_ORDER_ONLY` | `SHOPEE_272356020_GOODFIT_260715PTAK784D_ORDER_ONLY` |
| **Shopee** | Yêu cầu Trả hàng / Hoàn tiền | `SHOPEE_{shopId}_{brand}_{orderSn}_RETURN_{returnSn}` | `SHOPEE_272356020_GOODFIT_260715PTAK784D_RETURN_26071902UBJPSJR` |

---

### 1.21. Danh Mục Biến Môi Trường `.env` Toàn Diện (Master Environment Variables)

| Tên Biến Môi Trường | Ý nghĩa & Mục đích sử dụng | Môi trường bắt buộc | Giá trị mẫu / Định dạng |
|---|---|---|---|
| `APP_ENV` | Môi trường thực thi (`development` / `production`). | All | `production` |
| `APP_PORT` | Port lắng nghe HTTP của backend server. | All | `3000` |
| `APP_BASE_URL` | Domain chính thức dùng để cấu hình Webhook URL trên sàn. | All | `https://webhook.yourcompany.com` |
| `APP_TIMEZONE` | Múi giờ chuẩn hóa hệ thống. | All | `Asia/Ho_Chi_Minh` |
| `DATABASE_URL` | Chuỗi kết nối PostgreSQL 16 (kèm connection pool). | All | `postgresql://postgres:password@postgres:5432/tiktok_lark_sync?schema=public` |
| `REDIS_HOST` | Địa chỉ host Redis (tên service trong Docker Network). | All | `redis` (VPS) hoặc `localhost` (Local) |
| `REDIS_PORT` | Cổng kết nối Redis. | All | `6379` |
| `TIKTOK_APP_KEY` | App Key trên cổng TikTok Shop Partner. | All | `6d8...` |
| `TIKTOK_APP_SECRET` | App Secret dùng để ký và giải mã API TikTok. | All | `secret_xxx` |
| `TIKTOK_WEBHOOK_SECRET` | Secret key xác thực chữ ký Webhook TikTok. | All | `whsec_xxx` |
| `TIKTOK_REDIRECT_URI` | URL nhận Callback sau khi uỷ quyền shop TikTok. | All | `https://your-domain.com/tiktok/oauth/callback` |
| `SHOPEE_PARTNER_KEY` | Partner Key từ Shopee Open Platform. | All | `shpee_partner_key_xxx` |
| `SHOPEE_API_TIMEOUT_MS` | Thời gian timeout khi gọi API Shopee. | Production | `20000` (20 giây) |
| `LARK_APP_ID` | App ID của ứng dụng Lark Suite / Feishu. | All | `cli_a1b2c3d4e5` |
| `LARK_APP_SECRET` | App Secret để lấy Tenant Access Token của Lark. | All | `lark_sec_xxx` |
| `LARK_BASE_APP_TOKEN` | App Token của bảng Lark Base CSKH. | All | `app_token_xxx` |
| `LARK_TABLE_ID_CSKH` | Table ID của bảng chính lưu đơn CSKH / Kho. | All | `tbl_xxx` |
| `LARK_BOT_WEBHOOK_URL` | Webhook URL của Lark Bot gửi thông báo cảnh báo. | Production | `https://open.larksuite.com/open-apis/bot/v2/hook/xxx` |
| `TOKEN_ENCRYPTION_KEY` | Khóa đối xứng 32 ký tự mã hóa OAuth Tokens (AES-256). | All (Bảo mật cao) | `32_characters_random_secret_key!` |
| `OAUTH_STATE_SECRET` | Khóa bí mật dùng để ký và xác thực OAuth State CSRF. | All | `random_state_secret_xxx` |
| `SYNC_MIN_DATE` | Mốc thời gian tối thiểu để bắt đầu đồng bộ lên Lark. | All | `2026-07-15T00:00:00+07:00` |

---

# 2. MÃ NGUỒN VÀ CẤU TRÚC DỰ ÁN (CODEBASE & ARCHITECTURE)

---

### 2.1. Repository & Chiến lược quản lý nhánh (Repository & Branching Strategy)

- **Mô hình quản lý mã nguồn:** Git-based Repository.
- **Nhánh chính (Production Branch):** `main` (hoặc `master`). Đây là nhánh chứa toàn bộ mã nguồn ổn định nhất đang được đóng gói chạy trên Production VPS.
- **Quy ước đặt tên nhánh phát triển:**
  - `feature/<ten-tinh-nang>`: Dành cho phát triển module/tính năng mới (ví dụ: `feature/lazada-integration`, `feature/admin-dashboard`).
  - `hotfix/<ma-loi-nghiep-vu>`: Dành cho xử lý các lỗi khẩn cấp trên production (ví dụ: `hotfix/shopee-return-update-time`, `hotfix/lark-stale-mapping`).
  - `refactor/<ten-module>`: Tối ưu cấu trúc mã nguồn mà không thay đổi nghiệp vụ.
- **Quy tắc bất biến khi Merge & Deploy:**
  - Tuyệt đối không push code trực tiếp lên VPS khi chưa kiểm thử ở Local.
  - Phải vượt qua `npm run build` ($0$ TypeScript errors) trước khi tạo Pull Request hoặc Merge.
  - Mỗi lần chuẩn bị deploy VPS bắt buộc lập **Báo cáo thay đổi (Change Report)** ghi rõ danh sách file sửa đổi và kế hoạch rollback.

---

### 2.2. Ý nghĩa cấu trúc cây thư mục toàn diện (Codebase Directory Tree)

```text
tiktok-lark-sync/
├── .env.example                 # Mẫu khai báo biến môi trường chuẩn
├── docker-compose.yml           # Khởi chạy 3 services: API, PostgreSQL 16, Redis 7
├── Dockerfile                   # Multi-stage Docker build cho NestJS app
├── package.json                 # Khai báo dependencies, scripts và cấu hình Jest
├── tsconfig.json                # Cấu hình TypeScript compiler
├── prisma/
│   └── schema.prisma            # Định nghĩa Data Model PostgreSQL qua Prisma ORM
├── AutoToken/                   # Lưu trữ phiên session và Token tự động của J&T VIP
├── scripts/                     # Thư mục chứa toàn bộ CLI scripts vận hành
│   ├── start-auto-scan.js       # Script trigger quét toàn diện các shop
│   ├── refresh-jt-vip-token.js  # Script Playwright tự động gia hạn token J&T VIP
│   ├── trigger-warehouse-reconcile.js # Script quét đối soát ngày về kho
│   ├── check-db-counts.js       # Script đếm bản ghi các bảng DB
│   └── hotfix-*.js              # Các script sửa lỗi dữ liệu và replay lịch sử
└── src/                         # Mã nguồn chính của ứng dụng
    ├── main.ts                  # Entry point: Bootstrap NestJS app, CORS, global pipes
    ├── app.module.ts            # Root Module: Nạp Config, Schedule, BullMQ, Prisma và 12 sub-modules
    ├── health.controller.ts     # Endpoint GET /health phục vụ monitor và container healthcheck
    ├── common/                  # Các tiện ích và hằng số dùng chung toàn dự án
    │   ├── constants.ts         # Khai báo tên Queue, Job, Platform, Request Type, Status
    │   ├── prisma/              # PrismaService bọc kết nối cơ sở dữ liệu
    │   └── utils/
    │       └── shop-mapping.util.ts # Tiện ích chuẩn hóa metadata Brand & ID_SHOP
    └── modules/                 # 12 Feature Modules nghiệp vụ độc lập
        ├── admin/               # Endpoints quản trị nội bộ, test order, manual trigger
        ├── failed-delivery/     # Bộ quét và làm giàu dữ liệu đơn giao thất bại (4h/lần)
        ├── invoice-delivery-tracking/ # Quét ngày giao thành công phục vụ xuất hóa đơn
        ├── jt-express/          # Client API J&T Express VIP & Mapper bóc tách hành trình
        ├── lark/                # Client Lark Bitable REST API & Stale Mapping Recovery
        ├── lynk-id/             # Module đồng bộ đơn quà tặng đối tác LynkID
        ├── reconcile/           # Schedulers quét bù 3 tầng (30m, hàng ngày, hàng tuần)
        ├── shopee/              # Webhook receiver & Client gọi Shopee Open Platform API v2
        ├── sync/                # Lõi trung tâm: NormalizerService & SyncEngineService
        ├── tiktok/              # Webhook receiver & Client gọi TikTok Shop Partner API
        ├── viettelpost/         # Webhook receiver & Mapper bóc tách hành trình Viettel Post
        └── warranty-return/     # Module xử lý luồng đổi trả bảo hành sản phẩm riêng biệt
```

---

### 2.3. Ngôn ngữ, Framework & Bảng phiên bản phụ thuộc (Tech Stack & Versioning)

| Thành phần | Công nghệ / Thư viện | Phiên bản | Vai trò & Mục đích sử dụng |
|---|---|---|---|
| **Runtime** | Node.js (LTS) | `v20.x+` | Môi trường thực thi JavaScript/TypeScript phía server. |
| **Language** | TypeScript | `v5.7.3` | Đảm bảo tính chặt chẽ về Type Safety, Interface và Data Model. |
| **Framework** | NestJS | `v11.0.1` | Kiến trúc module hóa, Dependency Injection, Controller/Service/Mapper. |
| **Database** | PostgreSQL | `16-alpine` | Cơ sở dữ liệu quan hệ lưu trữ Single Source of Truth. |
| **ORM** | Prisma ORM | `v7.8.0` | Quản lý schema, migrations, type-safe query với PostgreSQL. |
| **Queue & Cache** | Redis + BullMQ | `Redis 7` / `BullMQ 5.79.2` | Hàng đợi xử lý bất đồng bộ các webhook và reconcile jobs. |
| **HTTP Client** | Axios / Nest Axios | `Axios 1.18.1` / `Nest Axios 4.0.1` | Gọi REST APIs tới TikTok, Shopee, Lark, Viettel, J&T. |
| **Automation** | Playwright | `v1.62.1` | Chạy trình duyệt headless tự động lấy token J&T VIP Portal. |
| **Security** | Crypto-JS / Crypto | `Crypto-JS 4.2.0` / Native `crypto` | Mã hóa đối xứng AES-256-CBC token shop, hash HMAC-SHA256 chữ ký. |
| **Scheduler** | `@nestjs/schedule` | `v6.1.3` | Quản lý các tác vụ Cron định kỳ (Reconcile, Sweep, AutoToken). |

---

### 2.4. Quy ước viết code & Tiêu chuẩn phát triển (Coding Standards & Conventions)

1. **Quy tắc Đặt tên (Naming Conventions):**
   - **File & Thư mục:** Dùng dạng `kebab-case` kèm hậu tố vai trò rõ ràng (ví dụ: `sync-engine.service.ts`, `tiktok-webhook.controller.ts`, `viettelpost.mapper.ts`, `shop-mapping.util.ts`).
   - **Class, Interface, Type, Enum:** Dùng dạng `PascalCase` (ví dụ: `NormalizerService`, `NormalizedData`, `ShopMeta`).
   - **Biến, Thuộc tính, Hàm:** Dùng dạng `camelCase` (ví dụ: `orderCreatedAt`, `warehouseReceivedAt`, `buildSyncKey()`).
   - **Hằng số toàn cục (Constants):** Dùng dạng `UPPER_SNAKE_CASE` (ví dụ: `PLATFORMS`, `REQUEST_TYPES`, `QUEUE_NAMES`).
2. **Kiến trúc Phân tách Trách nhiệm (Layered Separation of Concerns):**
   - **Controller Layer:** Chỉ tiếp nhận HTTP Request, validate chữ ký / input DTO, chuyển tiếp ngay cho Service hoặc đẩy Job vào BullMQ Queue. Tuyệt đối không viết logic nghiệp vụ phức tạp trong Controller.
   - **Service Layer:** Chứa toàn bộ nghiệp vụ lõi (Business Logic), điều phối luồng dữ liệu giữa Database, Mapper và các Client ngoài.
   - **Mapper Layer:** Chịu trách nhiệm bóc tách, chuyển đổi dữ liệu từ format thô của sàn/hãng VC sang format chuẩn nội bộ.
   - **Client Layer:** Đóng gói các hàm gọi HTTP ra API ngoài (TikTok, Shopee, Lark...), xử lý headers, auth token và timeout.
3. **Quy chuẩn Định dạng Thời gian & Múi giờ (Strict Timezone Convention):**
   - Không dùng `new Date().toISOString()` hoặc `toISOString().split('T')[0]` trực tiếp để làm dữ liệu hiển thị cho người dùng vì sẽ bị lệch giờ UTC (-7 tiếng so với Việt Nam).
   - **Luôn luôn** sử dụng hàm chuẩn `formatLarkDateTime()` hoặc `Intl.DateTimeFormat` với timezone cứng `'Asia/Ho_Chi_Minh'` để sinh chuỗi ngày giờ định dạng `YYYY/MM/DD HH:mm` hoặc `YYYY-MM-DD HH:mm:ss`.

---

### 2.5. Quy trình tạo Branch, Code Review & Merge an toàn (Git & Deployment SOP)

Quy trình chuẩn 5 bước bắt buộc tuân thủ trước khi đưa code lên Production:

```mermaid
flowchart LR
    A["1. Tạo nhánh mới<br/>(feature/ hoặc hotfix/)"] --> B["2. Viết code & Test Local<br/>(npm run start:dev)"]
    B --> C["3. Kiểm tra Build<br/>(npm run build)"]
    C --> D["4. Lập báo cáo thay đổi<br/>(Change Report)"]
    D --> E["5. Review, Merge & Deploy VPS<br/>(Có phương án Rollback)"]
```

1. **Bước 1: Tạo nhánh riêng:** Tạo branch từ nhánh chính: `git checkout -b hotfix/fix-return-date`.
2. **Bước 2: Kiểm thử kỹ lưỡng ở Local:**
   - Chạy server local: `npm run start:dev`.
   - Chạy script kiểm thử dữ liệu thực tế: `node scripts/test-shopee-sync.js`.
   - Đối chiếu dữ liệu DB local để đảm bảo không làm vỡ các trường dữ liệu khác.
3. **Bước 3: Xác minh Build không lỗi:** Chạy `npm run build` để kiểm tra toàn bộ type TypeScript.
4. **Bước 4: Lập Báo cáo Thay đổi (Change Report):**
   - Mô tả rõ vấn đề cần sửa.
   - Danh sách các file bị thay đổi.
   - Logic nghiệp vụ thay đổi ra sao.
   - Tác động tới dữ liệu cũ (có cần chạy replay/repair DB hay Lark không).
5. **Bước 5: Merge & Deploy:** Sau khi được phê duyệt, tiến hành deploy lên VPS theo quy trình chuẩn và kiểm tra log runtime sau khi khởi động.

---

### 2.6. Những phần code khó hiểu hoặc có xử lý đặc biệt (Complex & Tricky Implementations)

Dưới đây là 5 khối logic phức tạp nhất trong hệ thống mà người tiếp nhận cần lưu ý đặc biệt:

#### 2.6.1. Cơ chế Tự Phục Hồi Mapping trên Lark Base (`Lark Stale Mapping Recovery`)
- **Vị trí file:** [`src/modules/lark/lark-record.service.ts`](file:///d:/E/tiktok/src/modules/lark/lark-record.service.ts)
- **Bối cảnh & Vấn đề:** Trong quá trình vận hành, nhân viên CSKH/Kho có thể vô tình xóa mất dòng bản ghi trên bảng Lark Base. Khi backend cố gắng `UPDATE` theo `lark_record_id` cũ đã lưu trong DB, Lark sẽ trả về mã lỗi `1254043` (`RecordIdNotFound`).
- **Cách xử lý đặc biệt:**
  1. Service bắt lỗi `1254043` hoặc chuỗi `RecordIdNotFound`.
  2. Tự động xóa dòng mapping cũ trong bảng DB `lark_records`.
  3. Gọi API tìm kiếm trên Lark theo `sync_key`.
  4. Nếu tìm thấy dòng trùng `sync_key` trên Lark $\rightarrow$ Tái liên kết `lark_record_id` mới và update.
  5. Nếu không tìm thấy trên Lark $\rightarrow$ Tự động chuyển sang `CREATE` bản ghi mới tinh và lưu mapping mới vào DB.
  6. **Kết quả:** Hệ thống tự chữa lành mapping mà không làm gián đoạn luồng đồng bộ.

#### 2.6.2. Thuật toán Lọc Đơn Giao Thất Bại TikTok Đa Ngôn Ngữ (`isTikTokFailedDeliveryFinal`)
- **Vị trí file:** [`src/modules/sync/normalizer.service.ts`](file:///d:/E/tiktok/src/modules/sync/normalizer.service.ts)
- **Bối cảnh & Vấn đề:** API của TikTok Shop trả về lý do hủy đơn (`cancel_reason`) bằng nhiều thứ tiếng tùy thuộc vào phiên bản locale của bưu tá hoặc hệ thống điều phối (Tiếng Việt: *"Giao hàng thất bại / Thất lạc"*, Tiếng Pháp: *"Livraison echoue / colis"*). Nếu chỉ kiểm tra `status === 'CANCELLED'` thì sẽ bị lấy nhầm cả các đơn do khách hàng tự hủy trước khi giao.
- **Cách xử lý đặc biệt:**
  - Chuẩn hóa Unicode loại bỏ dấu tiếng Việt (`normalize('NFD').replace(/[\u0300-\u036f]/g, '')`).
  - Kiểm tra kết hợp 4 điều kiện nghiêm ngặt:
    1. Trạng thái đơn: `status === 'CANCELLED'`.
    2. Người khởi tạo hủy: `cancellation_initiator` là `SYSTEM` hoặc `LOGISTICS`.
    3. Có thông tin vận đơn và đơn vị vận chuyển (`tracking_number` / `shipping_provider`).
    4. Lý do hủy khớp với từ điển thất bại vận chuyển (Việt: `that bai`, `that lac`; Pháp: `livraison echoue`, `colis`).

#### 2.6.3. Tự động Đăng nhập Trích xuất Token J&T VIP Portal qua Playwright Headless
- **Vị trí file:** [`scripts/refresh-jt-vip-token.js`](file:///d:/E/tiktok/scripts/refresh-jt-vip-token.js)
- **Bối cảnh & Vấn đề:** Cổng tra cứu khách hàng VIP của J&T Express (`vip.jtexpress.vn`) không cung cấp luồng OAuth 2.0 chuẩn cho bên thứ 3, đồng thời phiên đăng nhập thường xuyên bị hết hạn sau 24–48 giờ.
- **Cách xử lý đặc biệt:**
  - Sử dụng thư viện Playwright khởi tạo trình duyệt Chromium ở chế độ Headless.
  - Tự động điền tài khoản, mật khẩu VIP, mô phỏng hành vi đăng nhập của người dùng.
  - Lắng nghe response mạng để bắt lấy Session Cookie và Bearer Token được cấp.
  - Tự động lưu Token vào thư mục `AutoToken/` dưới dạng file JSON được mã hóa để Backend load vào memory sử dụng.

#### 2.6.4. Thuật toán Phân giải Địa chỉ Kho Gửi (`resolveWarehouseLocation`)
- **Vị trí file:** [`src/modules/sync/normalizer.service.ts`](file:///d:/E/tiktok/src/modules/sync/normalizer.service.ts)
- **Bối cảnh & Vấn đề:** Đội CSKH cần biết kiện hàng ban đầu được gửi đi từ Kho Hà Nội hay Kho TPHCM để điều phối nhận hàng hoàn.
- **Cách xử lý đặc biệt:**
  - Kiểm tra theo mã Warehouse ID chính thức của TikTok (`7084142100186515206` $\rightarrow$ `Hà Nội`, `7488899273935341318` $\rightarrow$ `TPHCM`).
  - Fallback tìm kiếm chuỗi văn bản thông minh (Text Matching) trong toàn bộ JSON payload (bao gồm địa chỉ trung tâm điều phối, Hub bưu cục: `20-HNI`, `HN2 SOC`, `51-HCM`, `Bình Dương`, `Hà Đông`...).

#### 2.6.5. Xử lý Candidate ID Matching Linh Hoạt cho Viettel Post Webhook
- **Vị trí file:** [`src/modules/viettelpost/viettelpost.service.ts`](file:///d:/E/tiktok/src/modules/viettelpost/viettelpost.service.ts)
- **Bối cảnh & Vấn đề:** Webhook của Viettel Post gửi mã đơn hàng không đồng nhất: có lúc đặt mã đơn gốc ở `ORDER_REFERENCE`, có lúc để mã vận đơn ở `ORDER_NUMBER`, có lúc thêm đuôi `DH` ở cuối mã.
- **Cách xử lý đặc biệt:**
  - Service xây dựng một mảng các mã ứng viên (`candidateIds`): `[orderRef, orderNum, orderNumClean, receiverName, noteStr]`.
  - Thực hiện câu truy vấn đa điều kiện (Composite OR Query) kết hợp tìm kiếm trường khóa chính và tìm kiếm sâu vào bên trong cột JSON `payload->'Mã đơn gốc'`.

---

### 2.7. Nợ kỹ thuật, Code tạm & Kế hoạch hoàn thiện (Technical Debt & Backlog)

| Hạng mục nợ kỹ thuật | Hiện trạng trong Codebase | Mức độ rủi ro | Hướng xử lý đề xuất cho người tiếp nhận |
|---|---|---|---|
| **1. File script rác ở thư mục gốc** | Có nhiều file `check-*.js`, `test-*.js`, `scratch_*.js` sinh ra trong quá trình debug khẩn cấp. | Thấp (Không ảnh hưởng runtime) | Gom nhóm toàn bộ script tạm vào thư mục `scripts/archive/` để làm sạch workspace. |
| **2. Điều tiết API Rate Limit của Lark** | Hiện tại dựa vào sleep 250ms khi fallback đơn lẻ. Nếu batch lớn có thể gặp rate limit 429. | Trung bình | Bổ sung cơ chế Token Bucket Rate Limiter (giới hạn cứng 5 req/s) vào `LarkApiClient`. |
| **3. Module Bảo hành & Hóa đơn đang tắt Cron** | `INVOICE_DELIVERY_TRACKING_CRON_ENABLED=false` và `WarrantyReturnModule` chạy manual. | Thấp | Cần kiểm thử toàn diện nghiệp vụ bảo hành với team CSKH trước khi đổi cờ sang `true`. |
| **4. Thiếu Giao diện Quản trị Trực quan (Web UI)** | Toàn bộ thao tác trigger sync, kiểm tra token, tra cứu log đều phải thực hiện qua Terminal/Scripts. | Trung bình | Xây dựng Admin Dashboard đơn giản (React/Vite hoặc NestJS AdminJS) theo kế hoạch `frontend_plan.md`. |
| **5. Cảnh báo tự động khi Token Sàn sắp hết hạn** | Hiện chỉ có script kiểm tra chủ động `scripts/check-tiktok-tokens.js`. | Trung bình | Viết một Cron Job hàng tuần tự động kiểm tra hạn Token và gửi tin nhắn cảnh báo vào nhóm Lark CSKH qua Lark Bot. |

---

# 3. CÁCH CÀI ĐẶT VÀ CHẠY HỆ THỐNG (INSTALLATION & LOCAL SETUP)

---

### 3.1. Yêu cầu phần mềm và phiên bản tối thiểu (Prerequisites)

Để thiết lập và chạy hệ thống từ một máy tính hoàn toàn mới, người tiếp nhận cần cài đặt sẵn:

| Phần mềm / Công cụ | Phiên bản khuyến nghị | Mục đích sử dụng |
|---|---|---|
| **Operating System** | Windows 10/11, macOS hoặc Linux (Ubuntu 20.04+) | Hệ điều hành môi trường phát triển. |
| **Node.js** | `v20.x` LTS (Active) | Runtime thực thi TypeScript/JavaScript. |
| **npm** | `v10.x+` (Đi kèm Node.js) | Trình quản lý package và dependencies. |
| **Docker Desktop / Docker Engine** | `v24.x+` kèm Docker Compose `v2.x+` | Chạy container PostgreSQL và Redis ở Local. |
| **Git** | `v2.40+` | Quản lý mã nguồn dự án. |
| **PostgreSQL Client (Tùy chọn)** | DBeaver, TablePlus hoặc pgAdmin | Giao diện đồ họa truy vấn dữ liệu trực tiếp. |

---

### 3.2. Cài đặt Dependencies & Trình duyệt Headless Playwright

Mở Terminal tại thư mục gốc của dự án (`d:/E/tiktok`) và thực hiện lần lượt các lệnh:

```bash
# 1. Cài đặt toàn bộ Node.js packages từ package.json:
npm install

# 2. Cài đặt browser binary cho Playwright (Phục vụ tool tự động lấy token J&T VIP):
npx playwright install chromium

# 3. Sinh mã nguồn Prisma Client từ schema.prisma:
npx prisma generate
```

---

### 3.3. Cấu hình biến môi trường Local (`.env`)

Tạo file `.env` từ file mẫu `.env.example`:

```bash
# Trên Windows PowerShell:
Copy-Item .env.example .env

# Trên Linux/macOS:
cp .env.example .env
```

Điền các thông số cấu hình Local vào file `.env` (Sử dụng các thông tin an toàn trong Password Manager/Vault nội bộ, **tuyệt đối không xin pass/token qua tin nhắn chat không mã hóa**):

```env
# ============================================
# App Local Configuration
# ============================================
APP_ENV=development
APP_PORT=3000
APP_BASE_URL=http://localhost:3000
APP_TIMEZONE=Asia/Ho_Chi_Minh

# ============================================
# Database Local (PostgreSQL)
# ============================================
DATABASE_URL=postgresql://postgres:<POSTGRES_PASSWORD_LOCAL>@localhost:5432/tiktok_lark_sync?schema=public

# ============================================
# Redis Local (BullMQ)
# ============================================
REDIS_HOST=localhost
REDIS_PORT=6379

# ============================================
# TikTok Shop Credentials
# ============================================
TIKTOK_APP_KEY=<TIKTOK_APP_KEY_TRONG_VAULT>
TIKTOK_APP_SECRET=<TIKTOK_APP_SECRET_TRONG_VAULT>
TIKTOK_WEBHOOK_SECRET=<TIKTOK_WEBHOOK_SECRET_TRONG_VAULT>
TIKTOK_REDIRECT_URI=http://localhost:3000/tiktok/oauth/callback

# ============================================
# Shopee Credentials
# ============================================
SHOPEE_PARTNER_KEY=<SHOPEE_PARTNER_KEY_TRONG_VAULT>
SHOPEE_API_TIMEOUT_MS=20000

# ============================================
# Lark Base Credentials
# ============================================
LARK_APP_ID=<LARK_APP_ID_TRONG_VAULT>
LARK_APP_SECRET=<LARK_APP_SECRET_TRONG_VAULT>
LARK_BASE_APP_TOKEN=<LARK_BASE_APP_TOKEN_TRONG_VAULT>
LARK_TABLE_ID_CSKH=<LARK_TABLE_ID_TRONG_VAULT>
LARK_BOT_WEBHOOK_URL=<LARK_BOT_WEBHOOK_TRONG_VAULT>

# ============================================
# Security & Encryption
# ============================================
OAUTH_STATE_SECRET=<RANDOM_32_CHAR_SECRET>
TOKEN_ENCRYPTION_KEY=<RANDOM_32_CHAR_ENCRYPTION_KEY>
SYNC_MIN_DATE=2026-07-15T00:00:00+07:00
```

---

### 3.4. Khởi động Cơ sở dữ liệu và Nạp dữ liệu mẫu (Database & Seed Data)

1. **Khởi động PostgreSQL & Redis qua Docker:**
   ```bash
   # Khởi chạy 2 service db & redis chạy ngầm:
   docker compose up -d postgres redis
   ```
2. **Đồng bộ Schema vào Database Local:**
   ```bash
   # Tạo các bảng trong PostgreSQL:
   npx prisma db push
   ```
3. **Nạp dữ liệu Master Data các Shop mẫu:**
   ```bash
   # Nạp cấu hình các shop GOODFIT, CWELL vào bảng shops:
   node scripts/add-shop-local.js
   ```

---

### 3.5. Khởi động và Dừng hệ thống

#### A. Môi trường Development (Local)
```bash
# Khởi động ứng dụng chế độ Hot Reload (tự biên dịch lại khi sửa code):
npm run start:dev

# Kiểm tra sức khỏe hệ thống:
curl http://localhost:3000/health
# Kết quả mong đợi: {"status":"ok","timestamp":"..."}
```

#### B. Môi trường Production (Local Docker)
```bash
# Build và chạy toàn bộ 3 containers (API, DB, Redis):
docker compose up -d --build

# Xem log thời gian thực:
docker logs -f tiktok_lark_api

# Dừng toàn bộ hệ thống:
docker compose down
```

---

### 3.6. Chạy Kiểm thử và Test Scripts

Hệ thống cung cấp sẵn các bộ test script để kiểm tra độc lập từng module:

```bash
# 1. Chạy Unit Test kiểm thử logic nghiệp vụ:
npm run test

# 2. Test đồng bộ dữ liệu Shopee với shop mẫu:
node scripts/test-shopee-sync.js

# 3. Test lấy chi tiết đơn hàng TikTok:
node scripts/test-tiktok-order.js

# 4. Test kết nối và cấu trúc bảng Lark Base:
node scripts/check-lark-schema.js

# 5. Test lấy Token J&T VIP Portal qua Playwright:
node scripts/refresh-jt-vip-token.js
```

---

### 3.7. Các lỗi cài đặt thường gặp và cách khắc phục (Setup Troubleshooting)

| Lỗi gặp phải (Error Symptom) | Nguyên nhân chính (Root Cause) | Cách khắc phục từng bước (Actionable Fix) |
|---|---|---|
| `@prisma/client did not initialize yet` | Chưa sinh Prisma Client sau khi cài đặt hoặc sửa schema. | Chạy lệnh `npx prisma generate`. |
| `Executable doesn't exist at .../chromium` | Playwright chưa tải trình duyệt Chromium về máy. | Chạy lệnh `npx playwright install chromium`. |
| `Execution of scripts is disabled on this system` (PowerShell) | PowerShell chặn thực thi script file do chính sách bảo mật. | Sử dụng `npm.cmd` thay vì `npm` hoặc chạy: `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned`. |
| `ECONNREFUSED 127.0.0.1:5432` hoặc `:6379` | Container PostgreSQL hoặc Redis chưa khởi động. | Kiểm tra bằng `docker ps`, chạy `docker compose up -d postgres redis`. |
| `Invalid Token Encryption Key length` | Khóa `TOKEN_ENCRYPTION_KEY` không đủ độ dài 32 ký tự. | Tạo chuỗi bí mật đúng 32 bytes (256-bit) và cập nhật vào file `.env`. |

---

# 4. DATABASE VÀ DỮ LIỆU (DATABASE & DATA MANAGEMENT)

---

### 4.1. Loại Database và vị trí từng môi trường

- **Hệ quản trị CSDL:** PostgreSQL 16 Alpine.
- **ORM:** Prisma ORM `v7.8.0` (Client Type-Safe).
- **Vị trí môi trường Local:** `localhost:5432` (Docker service `postgres` hoặc local instance). Database name: `tiktok_lark_sync`.
- **Vị trí môi trường Production:** Container `tiktok_lark_postgres` trên VPS Linux, lưu trữ bền vững tại Docker Volume `postgres_data`.

---

### 4.2. Sơ đồ Thực thể và Quan hệ Dữ liệu quan trọng (ERD)

```mermaid
erDiagram
    SHOPS ||--o{ TIKTOK_TOKENS : "1 Shop có 1 Token (TikTok)"
    SHOPS ||--o{ SHOPEE_TOKENS : "1 Shop có 1 Token (Shopee)"
    SHOPS ||--o{ NORMALIZED_REQUESTS : "1 Shop có nhiều Đơn hàng"
    NORMALIZED_REQUESTS ||--o| LARK_RECORDS : "1 Đơn tương ứng 1 Lark Record ID (qua sync_key)"
    NORMALIZED_REQUESTS ||--o{ SYNC_LOGS : "1 Đơn có nhiều vết nhật ký Sync"
    SHOPS ||--o{ WEBHOOK_EVENTS : "Tiếp nhận Webhook events theo Shop"

    SHOPS {
        int id PK "Tự tăng"
        string platform "TIKTOK / SHOPEE"
        string shop_id "ID kỹ thuật từ Sàn"
        string shop_code "Mã hiển thị ID_SHOP"
        string shop_name "Tên Shop"
        string shop_cipher "TikTok Shop Cipher"
        string brand "GOODFIT / CWELL"
        boolean is_active "Trạng thái bật/tắt sync"
        datetime created_at
        datetime updated_at
    }

    TIKTOK_TOKENS {
        int id PK
        string open_id UK
        string shop_id UK
        string access_token "Mã hóa AES-256"
        string refresh_token "Mã hóa AES-256"
        datetime access_token_expired_at
        datetime refresh_token_expired_at
    }

    SHOPEE_TOKENS {
        int id PK
        string shop_id UK
        string access_token "Mã hóa AES-256"
        string refresh_token "Mã hóa AES-256"
        datetime access_token_expired_at
        datetime refresh_token_expired_at
    }

    NORMALIZED_REQUESTS {
        int id PK
        string sync_key UK "Khóa duy nhất chống trùng"
        string platform "TIKTOK / SHOPEE"
        string shop_id "Shop ID"
        string brand "Thương hiệu"
        string order_id "Mã đơn gốc"
        string request_id "Mã đơn trả / hoàn"
        string request_type "ORDER / RETURN / REFUND / CANCEL"
        string internal_status "Chưa về kho / Cần kiểm tra"
        boolean is_complaint "Cờ khiếu nại"
        datetime order_created_at "Ngày tạo đơn (GMT+7)"
        datetime warehouse_received_at "Ngày về kho (GMT+7)"
        jsonb payload "Dữ liệu JSONB hoàn chỉnh"
        datetime created_at
        datetime updated_at
    }

    LARK_RECORDS {
        int id PK
        string sync_key UK "Khóa liên kết với NormalizedRequest"
        string lark_app_token "App Token Base"
        string lark_table_id "Table ID Bitable"
        string lark_record_id "Record ID thật trên Lark"
        datetime last_synced_at "Thời điểm sync gần nhất"
    }

    SYNC_LOGS {
        int id PK
        string trace_id "Trace ID của lượt chạy"
        string sync_key "Khóa đơn hàng"
        string action "CREATE / UPDATE / SKIP / ERROR"
        string source "WEBHOOK / CRON / MANUAL_RETRY"
        string status "SUCCESS / FAILED"
        text error_message "Chi tiết lỗi nếu thất bại"
        jsonb payload_snapshot "Snapshot dữ liệu tại thời điểm sync"
        datetime created_at
    }

    WEBHOOK_EVENTS {
        int id PK
        string platform "TIKTOK / SHOPEE / VIETTELPOST"
        string event_type "Loại sự kiện"
        string event_id "ID sự kiện chống trùng"
        string shop_id "Shop nhận event"
        string order_id "Mã đơn liên quan"
        jsonb raw_payload "Dữ liệu thô gửi từ sàn"
        boolean signature_valid "Tính hợp lệ của chữ ký"
        boolean processed "Đã xử lý hay chưa"
        datetime processed_at
    }

    WARRANTY_RETURN_RECORDS {
        int id PK
        string lark_record_id UK "Record ID trên bảng Bảo hành"
        string source_order_code "Mã đơn nguồn"
        string tracking_number "Mã vận đơn bảo hành"
        string channel "Kênh bán"
        string brand "Thương hiệu"
        datetime customer_received_at "Khách nhận"
        datetime warehouse_received_at "Kho nhận"
        string status "PENDING / COMPLETED"
    }
```

---

### 4.3. Đặc tả chi tiết 8 bảng cơ sở dữ liệu (Data Dictionary)

1. **`shops`:** Master Data danh sách gian hàng, sàn, thương hiệu, ID_SHOP hiển thị và trạng thái kích hoạt `is_active`.
2. **`normalized_requests`:** Nguồn sự thật (Single Source of Truth) lưu trữ toàn bộ các đơn hàng bất thường đã chuẩn hóa, chứa `sync_key`, `warehouse_received_at`, `internal_status`, và `payload` dạng JSONB.
3. **`lark_records`:** Bảng ánh xạ 1-1 giữa `sync_key` nội bộ và `lark_record_id` của bản ghi thực tế trên bảng Bitable.
4. **`tiktok_tokens` & `shopee_tokens`:** Lưu trữ Access/Refresh Token được mã hóa AES-256 của từng shop.
5. **`webhook_events`:** Lưu vết raw JSON payload tiếp nhận từ sàn/đơn vị vận chuyển kèm cờ `signature_valid` và `processed`.
6. **`sync_logs`:** Audit log chi tiết từng hành động đồng bộ (`CREATE`, `UPDATE`, `SKIP`, `ERROR`), snapshot payload và thông báo lỗi.
7. **`warranty_return_records`:** Bảng nghiệp vụ độc lập quản lý phiếu đổi trả bảo hành sản phẩm.

---

### 4.4. Migration và Seed Data

- **Tạo migration mới ở Local:**
  ```bash
  npx prisma migrate dev --name <ten_thay_doi>
  ```
- **Áp dụng migration trên Production VPS:**
  ```bash
  npx prisma migrate deploy
  ```
- **Seed dữ liệu Master Data:** Nạp các shop mẫu qua script `node scripts/add-shop-local.js`.

---

### 4.5. Scheduled Jobs & Schedulers nội bộ (Cron Jobs)

Các tác vụ định kỳ được điều phối bởi `@nestjs/schedule` và BullMQ Queue:

| Tác vụ định kỳ | Tần suất chạy (Cron Expression) | Module phụ trách | Mục đích nghiệp vụ |
|---|---|---|---|
| **Reconcile 30 phút** | `*/30 * * * *` (Mỗi 30 phút) | `ReconcileModule` | Quét bù các đơn phát sinh trong 2 giờ gần nhất để chống sót đơn do trễ Webhook. |
| **Reconcile Daily** | `0 2 * * *` (02:00 sáng hàng ngày) | `ReconcileModule` | Quét đối soát sâu toàn bộ đơn hàng trong 15 ngày gần nhất. |
| **Reconcile Weekly** | `0 3 * * 0` (03:00 sáng Chủ nhật) | `ReconcileModule` | Quét tổng thể toàn bộ đơn hàng trong 30 ngày gần nhất. |
| **Failed Delivery Sweep**| `0 */4 * * *` (Mỗi 4 giờ) | `FailedDeliveryModule` | Quét các đơn đang ở trạng thái `Đang hoàn` để cập nhật mốc `Ngày về kho` mới. |
| **J&T VIP Token Refresh**| `0 6 * * *` (06:00 sáng hàng ngày) | `JtExpressModule` / Script | Tự động chạy headless Playwright đăng nhập lấy session token mới cho portal VIP. |

---

### 4.6. Hướng dẫn Sao lưu (Backup) và Khôi phục (Restore) Database

#### A. Lệnh Sao Lưu Dữ Liệu (Backup Database)
```bash
# Tạo file backup nhị phân nén (.dump) từ container postgres:
docker exec -t tiktok_lark_postgres pg_dump -U postgres -d tiktok_lark_sync -F c -b -v -f /tmp/backup_$(date +%Y%m%d_%H%M%S).dump

# Copy file backup ra thư mục lưu trữ an toàn trên VPS:
docker cp tiktok_lark_postgres:/tmp/backup_*.dump /data/backups/
```

#### B. Lệnh Phục Hồi Dữ Liệu (Restore Database)
```bash
# Copy file backup vào container và chạy pg_restore:
docker cp /data/backups/backup_file.dump tiktok_lark_postgres:/tmp/restore.dump
docker exec -i tiktok_lark_postgres pg_restore -U postgres -d tiktok_lark_sync -v --clean --if-exists /tmp/restore.dump
```

---

### 4.7. Chính sách lưu trữ, xoá và bảo vệ dữ liệu (Retention Policy)

- **Dữ liệu đơn hàng (`normalized_requests`, `lark_records`):** Lưu trữ vĩnh viễn phục vụ đối soát lịch sử nhiều năm.
- **Dữ liệu Audit Log (`sync_logs`, `webhook_events`):** Duy trì lưu trữ tối thiểu 90 ngày. Sau 90 ngày, có thể chạy cron script dọn dẹp các log thành công cũ (`status = 'SUCCESS' AND created_at < NOW() - INTERVAL '90 days'`) để giải phóng dung lượng.
- **Bảo vệ dữ liệu nhạy cảm:** Toàn bộ token được mã hóa AES-256. Không lưu thông tin thẻ ngân hàng hoặc mật khẩu khách hàng cá nhân.

---

### 4.8. Những truy vấn và thao tác có nguy cơ ảnh hưởng Production (Danger Zone)

> [!CAUTION]
> Nghiêm cấm thực hiện các thao tác sau trực tiếp trên môi trường Production:

1. **Lệnh `npx prisma db push --force-reset`:** Xóa sạch toàn bộ tables và dữ liệu production.
2. **Lệnh `TRUNCATE TABLE normalized_requests` hoặc `lark_records`:** Làm mất toàn bộ Nguồn sự thật và phá vỡ ánh xạ ID với bảng Lark Base.
3. **Cập nhật hàng loạt cột `sync_key`:** Phá vỡ logic Idempotency dẫn đến việc hệ thống tạo trùng lặp hàng nghìn dòng mới trên Lark.
4. **Xóa dữ liệu trong bảng `shops`:** Làm hệ thống ngừng quét đơn của shop đó ngay lập tức.

---

# 5. TRIỂN KHAI VÀ HẠ TẦNG (DEPLOYMENT & INFRASTRUCTURE)

---

### 5.1. Vị trí hạ tầng & Thông số máy chủ Production

- **Hạ tầng máy chủ:** Linux VPS Ubuntu 22.04 LTS (Dedicated / Cloud Server).
- **Cấu hình tối thiểu:** 2 vCPU, 4GB RAM, 50GB SSD Storage.
- **Mô hình triển khai:** Đóng gói toàn bộ qua **Docker Compose** chạy 3 containers:
  1. `tiktok_lark_api`: Chạy ứng dụng NestJS (Port nội bộ `3000`).
  2. `tiktok_lark_postgres`: Chạy PostgreSQL 16 Alpine (Port nội bộ `5432`, volume `postgres_data`).
  3. `tiktok_lark_redis`: Chạy Redis 7 Alpine (Port nội bộ `6379`, volume `redis_data`).

---

### 5.2. Quy trình Build và Triển khai chi tiết (Deployment Pipeline)

Quy trình chuẩn 6 bước khi triển khai phiên bản mới lên VPS:

```mermaid
flowchart TD
    V1["1. Local Test & Build Check<br/>(npm run build)"] --> V2["2. Backup Database Production<br/>(pg_dump .dump)"]
    V2 --> V3["3. Đẩy code lên Server<br/>(Git pull / SCP)"]
    V3 --> V4["4. Chạy Migration DB nếu có<br/>(npx prisma migrate deploy)"]
    V4 --> V5["5. Rebuild Container<br/>(docker compose up -d --build)"]
    V5 --> V6["6. Verify Runtime Logs & Health<br/>(curl /health && docker logs)"]
```

1. **Bước 1 (Tại Local):** Xác nhận code chạy pass, kiểm tra `npm run build` thành công.
2. **Bước 2 (Trên VPS):** Chạy lệnh sao lưu DB tạo bản snapshot trước khi deploy.
3. **Bước 3 (Trên VPS):** Kéo code mới nhất về thư mục dự án trên VPS: `git pull origin main`.
4. **Bước 4 (Trên VPS):** Thực thi migration (nếu có thay đổi DB schema): `docker exec -it tiktok_lark_api npx prisma migrate deploy`.
5. **Bước 5 (Trên VPS):** Rebuild và khởi động lại container:
   ```bash
   docker compose up -d --build api
   ```
6. **Bước 6 (Trên VPS):** Kiểm tra log runtime xác nhận server khởi động thành công:
   ```bash
   docker logs -f --tail 100 tiktok_lark_api
   curl http://localhost:3000/health
   ```

---

### 5.3. Domain, DNS, SSL & Reverse Proxy (Network Ingress)

- **Domain Webhook:** `https://[Domain_Webhook_Của_Bạn]` (Cấu hình trên portal TikTok, Shopee, Viettel Post).
- **Reverse Proxy / SSL:** Sử dụng **Cloudflare Tunnel** hoặc **Nginx Reverse Proxy** kèm chứng chỉ Let's Encrypt SSL tự động gia hạn.
- **Luồng định tuyến:**
  ```text
  Internet (Webhook HTTPS 443) ──► Cloudflare / Nginx (SSL Termination) ──► Docker API (Port 3000)
  ```

---

### 5.4. Quy trình Rollback khi Deploy gặp sự cố (Rollback SOP)

Nếu sau khi deploy phát hiện lỗi nghiêm trọng (API crash, logic sai):
1. **Rollback Code:**
   ```bash
   # Quay về commit ổn định trước đó:
   git checkout <COMMIT_HASH_ON_DINH>
   docker compose up -d --build api
   ```
2. **Rollback Database (Nếu có migration làm hỏng dữ liệu):**
   ```bash
   # Khôi phục file backup đã tạo ở Bước 2:
   docker exec -i tiktok_lark_postgres pg_restore -U postgres -d tiktok_lark_sync -v --clean --if-exists /tmp/restore_truoc_deploy.dump
   ```
3. **Xác nhận trạng thái sau Rollback:** Gọi `GET /health` và kiểm tra log container.

---

### 5.5. Checklist kiểm tra sau khi Deploy (Smoke Test Checklist)

- [ ] Gọi `GET /health` trả về HTTP `200` và `{"status":"ok"}`.
- [ ] Container `tiktok_lark_api` không bị restart (`STATUS: Up X minutes`).
- [ ] Không có lỗi kết nối cơ sở dữ liệu (`PrismaClientInitializationError`).
- [ ] Không có lỗi kết nối Redis Queue (`ECONNREFUSED`).
- [ ] Thử trigger test 1 đơn hàng qua endpoint `POST /admin/test-order/push/:id` và kiểm tra hiển thị trên Lark Base.

---

### 5.6. Người và bộ phận chịu trách nhiệm hạ tầng

| Vai trò hạ tầng | Đơn vị / Người phụ trách | Kênh liên hệ |
|---|---|---|
| **Quản trị VPS / Server** | Kỹ thuật viên hệ thống / DevOps Lead | Email nội bộ / Slack / Zalo kỹ thuật |
| **Nhà cung cấp VPS Cloud** | Đơn vị cho thuê máy chủ (Cloud Provider) | Portal hỗ trợ / Hotline Ticket |
| **Quản trị Tên miền / Cloudflare** | IT Admin Công ty | IT Helpdesk |

---

# 6. TÍCH HỢP BÊN NGOÀI (EXTERNAL INTEGRATIONS SPECIFICATION)

---

### 6.1. Tích hợp TikTok Shop Open Platform

- **Mục đích:** Nhận Webhook realtime đơn hàng/hoàn tiền; gọi API lấy chi tiết đơn, hành trình kiện hàng và danh sách THHT.
- **APIs & Webhooks đang dùng:**
  - `POST /webhooks/tiktok/order-status` (Nhận sự kiện đơn hàng).
  - `POST /webhooks/tiktok/return-status` (Nhận sự kiện hoàn tiền/trả hàng).
  - TikTok Order API `v202309/orders/detail`, Reverse Order API `v202309/returns`.
- **Quản lý Credentials:** `TIKTOK_APP_KEY`, `TIKTOK_APP_SECRET`, `TIKTOK_WEBHOOK_SECRET` trong `.env`. Token shop lưu mã hóa tại bảng `tiktok_tokens`.
- **Hạn mức & Chi phí:** Miễn phí cho Developer Partner; Rate limit mặc định 50 req/s.
- **Cách kiểm tra khi lỗi:** Chạy script `node scripts/check-tiktok-tokens.js` để kiểm tra hạn token; kiểm tra log chữ ký `signature_valid` trong bảng `webhook_events`.

---

### 6.2. Tích hợp Shopee Open Platform

- **Mục đích:** Nhận Webhook Push v2; gọi Partner API v2 tra cứu đơn hàng, yêu cầu THHT và lịch trình vận chuyển (Shopee Logistics).
- **APIs & Webhooks đang dùng:**
  - `POST /webhooks/shopee` (Tiếp nhận Push Code 3: Order, Code 4: Return).
  - Shopee API endpoints: `/api/v2/order/get_order_detail`, `/api/v2/returns/get_return_detail`, `/api/v2/logistics/get_tracking_info`.
- **Quản lý Credentials:** `SHOPEE_PARTNER_KEY`, `partner_id` trong `.env`. Token shop lưu tại bảng `shopee_tokens`.
- **Hạn mức & Chi phí:** Miễn phí; Rate limit 20 req/s.
- **Cách kiểm tra khi lỗi:** Chạy script `node scripts/test-shopee-sync.js` để kiểm tra phản hồi API Shopee.

---

### 6.3. Tích hợp Lark Suite / Feishu Open Platform

- **Mục đích:** Ghi và cập nhật bản ghi dữ liệu đơn hàng lên bảng Bitable CSKH; gửi cảnh báo qua Lark Bot Webhook.
- **APIs đang dùng:**
  - Bitable API: `batch_create`, `batch_update`, `search`, `update`.
  - Bot Webhook: `POST https://open.larksuite.com/open-apis/bot/v2/hook/xxx`.
- **Quản lý Credentials:** `LARK_APP_ID`, `LARK_APP_SECRET`, `LARK_BASE_APP_TOKEN`, `LARK_TABLE_ID_CSKH` trong `.env`.
- **Hạn mức & Quota:** Gói Lark có hạn mức số lượt gọi API trong tháng (Monthly Quota).
- **Cách kiểm tra khi lỗi:** Chạy script `node scripts/check-lark-schema.js` để kiểm tra kết nối và hạn mức API.

---

### 6.4. Tích hợp Viettel Post

- **Mục đích:** Nhận Webhook hành trình bưu gửi thời gian thực để xác định mốc kiện hàng chuyển hoàn về bưu cục/kho.
- **Webhook Endpoint:** `POST /webhooks/viettelpost/order-status`.
- **Giao thức:** Yêu cầu server phản hồi HTTP Code `200` chuẩn.
- **Cách kiểm tra khi lỗi:** Tra cứu bảng `webhook_events` với `platform = 'VIETTELPOST'`.

---

### 6.5. Tích hợp J&T Express VIP Portal (Dual-Engine Token Architecture)

- **Mục đích:** Tra cứu hành trình chi tiết các vận đơn chuyển hoàn qua J&T Express để phát hiện các sự kiện hàng hoàn về kho (`117 - Returned Sign` / Ký nhận trả lại thành công, `116 - Returning` / Đang chuyển hoàn).
- **APIs được sử dụng:**
  - J&T Open Platform Trace API: `https://ylopenapi.jtexpress.vn/webopenplatformapi/api/logistics/trace`
  - J&T VIP Portal API: `https://ylvipapi.jtexpress.vn/`
- **Cơ chế Cấp & Duy trì Session Token Kép (Dual-Engine Architecture):**
  1. **Động cơ 1: Tiện ích Trình duyệt Chrome Extension (`AutoToken/`) - *Khuyến nghị & Tiện lợi nhất*:**
     - **Vị trí thư mục:** `d:/E/tiktok/AutoToken/` (Bao gồm `manifest.json`, `background.js`, `content.js`, `popup.html`, `popup.js`, `style.css`).
     - **Nguyên lý hoạt động:** Cài đặt trực tiếp lên trình duyệt Chrome của nhân sự CSKH/Kho/Kế toán. Mỗi khi nhân sự mở và đăng nhập vào portal `https://khachhang.jtexpress.vn`, Service Worker ngầm (`background.js`) sẽ tự động bắt request header `AuthToken` (JWT token dạng `eyJ...`).
     - **Tự động đẩy về VPS:** Extension thực hiện POST token tức thì về endpoint API của backend:
       `POST http://<VPS_IP>:3000/admin/warranty-return/update-token`
     - **Hot-Reload Không Gián Đoạn:** Backend (`JtVipAuthService`) nhận token, tự động lưu vào file `.env`, cập nhật bộ nhớ cache memory (TTL 6 tiếng) và kích hoạt quét bù đơn ngay lập tức mà **không cần khởi động lại container API**.
  2. **Động cơ 2: Chạy Ngầm Headless Playwright (`scripts/refresh-jt-vip-token.js`) - *Phương án Dự phòng*:**
     - Tự động mở trình duyệt Chromium ngầm, điền tài khoản mật khẩu VIP cấu hình trong `.env`, giải mã Captcha và trích xuất token.
- **Cách kiểm tra khi lỗi:**
  - Kiểm tra trạng thái Extension bằng cách click vào icon `J&T VIP Token Auto-Sync` trên thanh công cụ Chrome.
  - Hoặc kiểm tra log backend: `docker logs tiktok_lark_api 2>&1 | grep -i "J&T VIP AuthToken"`.

---

# 7. VẬN HÀNH VÀ XỬ LÝ SỰ CỐ (OPERATIONS & TROUBLESHOOTING GUIDE)

---

### 7.1. Dashboard và Nơi xem Logs

1. **Xem Log Runtime Container API (VPS):**
   ```bash
   # Xem log trực tiếp:
   docker logs -f --tail 200 tiktok_lark_api

   # Tìm kiếm lỗi trong log:
   docker logs tiktok_lark_api 2>&1 | grep -i "error"
   ```
2. **Tra cứu Nhật ký Đồng bộ trong Database:**
   ```sql
   -- Xem 20 lượt đồng bộ lỗi gần nhất:
   SELECT sync_key, action, source, error_message, created_at 
   FROM sync_logs 
   WHERE status = 'FAILED' 
   ORDER BY created_at DESC 
   LIMIT 20;
   ```
3. **Tra cứu Webhook nhận được gần nhất:**
   ```sql
   SELECT platform, event_type, order_id, signature_valid, processed, created_at 
   FROM webhook_events 
   ORDER BY created_at DESC 
   LIMIT 20;
   ```

---

### 7.2. Cẩm nang Xử lý Sự cố Phổ biến (Troubleshooting Matrix)

#### Sự cố 1: Lark trả lỗi "This month's API call quota has been exceeded"
- **Dấu hiệu:** Log hiển thị `Lark update failed: This month's API call quota has been exceeded`. Bản ghi mới không xuất hiện trên Lark.
- **Nguyên nhân:** Ứng dụng Lark đã dùng hết hạn mức gọi API được cấp trong tháng.
- **Cách kiểm tra:** Chạy script `node scripts/check-lark-schema.js` để kiểm tra response lỗi từ Lark.
- **Cách xử lý:**
  1. Dữ liệu đơn hàng vẫn an toàn và được lưu đầy đủ trong bảng `normalized_requests` của Database PostgreSQL.
  2. Báo cáo quản lý liên hệ quản trị viên Lark nâng hạn mức gói API hoặc đợi cấp lại quota vào đầu tháng mới.
  3. Sau khi có Quota lại, chạy script Replay đẩy bù dữ liệu lên Lark:
     ```bash
     node scripts/hotfix-replay-warehouse-status.js
     ```

#### Sự cố 2: Đơn giao thất bại đã về kho nhưng không cập nhật "Ngày về kho" trên Lark
- **Dấu hiệu:** Đội kho báo kiện hàng đã về thực tế nhưng trạng thái trên Lark vẫn là `Chưa về kho` và cột `Ngày về kho` bị trống.
- **Nguyên nhân:** Đơn vị vận chuyển (J&T hoặc Viettel) chưa cập nhật event hoàn hàng lên hệ thống, hoặc token J&T VIP bị hết hạn.
- **Cách kiểm tra:** Chạy lệnh tra cứu hành trình vận đơn: `node scripts/test-jt-api.js --billCode=<MA_VAN_DON>`.
- **Cách xử lý:**
  1. Nếu token J&T hết hạn: Chạy `npm run refresh:jt-token` để cấp mới token.
  2. Kích hoạt quét đối soát mốc ngày về kho: `npm run sync:warehouse-returns`.

#### Sự cố 3: Bản ghi trên Lark bị mất liên kết (`RecordIdNotFound` / `1254043`)
- **Dấu hiệu:** Log xuất hiện cảnh báo `🩹 [Self-Heal] Stale mapping detected`.
- **Nguyên nhân:** Ai đó đã thao tác xóa dòng bản ghi thủ công trực tiếp trên giao diện Lark Base.
- **Cách xử lý:** Cơ chế Self-Heal của hệ thống sẽ tự động bắt lỗi, xóa mapping cũ trong DB và tạo lại record mới trên Lark mà không cần can thiệp thủ công.

#### Sự cố 4: Webhook TikTok hoặc Shopee báo lỗi 401 / Invalid Signature
- **Dấu hiệu:** Cột `signature_valid = false` trong bảng `webhook_events`.
- **Nguyên nhân:** `TIKTOK_WEBHOOK_SECRET` hoặc `SHOPEE_PARTNER_KEY` trong file `.env` bị sai lệch so với cổng Developer của sàn.
- **Cách xử lý:** Kiểm tra lại Secret key trên Portal Developer của sàn và cập nhật lại file `.env`, sau đó khởi động lại container API.

---

### 7.3. Quy trình Khẩn cấp khi Production gặp sự cố (Incident Response SOP)

```text
BƯỚC 1: XÁC ĐỊNH PHẠM VI ──► Kiểm tra /health và docker logs tiktok_lark_api
           │
BƯỚC 2: CÔ LẬP SỰ CỐ     ──► Dừng service lỗi nếu gây spam API: docker compose stop api
           │
BƯỚC 3: KIỂM TRA DỮ LIỆU ──► Đảm bảo Database PostgreSQL an toàn, không bị mất mát
           │
BƯỚC 4: SỬA LỖI & FIX    ──► Sửa lỗi tại Local -> Verify build -> Deploy hotfix lên VPS
           │
BƯỚC 5: REPLAY BÙ DỮ LIỆU──► Chạy script quét bù Reconcile để đồng bộ dữ liệu thiếu sót
```

---

# 8. TÀI KHOẢN, QUYỀN TRUY CẬP VÀ BẢO MẬT (ACCOUNTS, ACCESS & SECURITY)

---

### 8.1. Danh mục Hệ thống & Quyền hạn cần chuyển giao

| Hệ thống / Nền tảng | Loại tài khoản | Vai trò cần chuyển giao | Ghi chú & Nơi quản trị |
|---|---|---|---|
| **Linux VPS Production** | SSH Root / Sudo User | Quyền quản trị máy chủ cao nhất | Chuyển giao SSH Public Key của người tiếp nhận. |
| **TikTok Shop Partner** | Developer Account | App Owner / Admin | Chuyển quyền Quản trị viên ứng dụng TikTok Shop Partner. |
| **Shopee Open Platform** | Partner Account | App Admin | Chuyển quyền Quản trị viên Shopee Open Platform. |
| **Lark Suite Developer** | Developer Console | App Administrator | Quyền quản trị ứng dụng Bitable & Bot trên Lark Developer. |
| **J&T Express VIP Portal** | VIP Customer Account | Tài khoản tra cứu bưu phẩm | Thông tin đăng nhập portal VIP `vip.jtexpress.vn`. |
| **Viettel Post Portal** | Customer / API Partner | Webhook Configuration | Tài khoản quản trị webhook trên cổng Viettel Post. |

---

### 8.2. Rà soát Tài khoản phụ thuộc Email cá nhân & Kế hoạch xoay vòng khóa (Key Rotation)

1. **Chuyển đổi Email đăng ký:** Toàn bộ các tài khoản Developer sàn và cổng đối tác phải được chuyển sang **Email nhóm dùng chung của công ty** (ví dụ: `tech-admin@yourcompany.com`).
2. **Kế hoạch Xoay vòng Khóa (Key Rotation Plan sau khi bàn giao):**
   - Đổi mật khẩu SSH Root và thay đổi danh sách `authorized_keys` trên VPS (xóa Public Key của người rời đi).
   - Đổi mật khẩu Database PostgreSQL trong file `.env` trên VPS.
   - Tạo mới `OAUTH_STATE_SECRET` và `TOKEN_ENCRYPTION_KEY` nếu cần thiết.
   - Thu hồi toàn bộ quyền truy cập GitHub/GitLab repository của người rời đi.
3. **Bảo mật Thông tin Đăng nhập:** Toàn bộ mật khẩu, API Keys và SSH Private Keys phải được lưu trữ tập trung trên công cụ Quản lý Mật khẩu Doanh nghiệp (Bitwarden, 1Password, Keeper), **tuyệt đối không gửi văn bản thô qua Zalo, Telegram hoặc Email**.

---

# 9. CÔNG VIỆC TỒN ĐỌNG VÀ RỦI RO (BACKLOG & RISKS)

---

### 9.1. Danh mục Công việc Tồn đọng & Mức độ hoàn thành (Task Backlog)

| Tên Hạng Mục Công Việc | Mức độ hoàn thành | Mức ưu tiên | Mô tả chi tiết & Bước tiếp theo |
|---|---|---|---|
| **Lõi Đồng bộ TikTok / Shopee** | $100\%$ (Production Ready) | Cao | Hệ thống lõi hoạt động ổn định, 0% sót đơn qua Webhook & Reconcile. |
| **Xử lý Ngày về kho Viettel & J&T** | $100\%$ (Production Ready) | Cao | Đã bóc tách chính xác mốc ngày kiện hàng hoàn về kho/bưu cục. |
| **Dọn dẹp Script rác thư mục gốc** | $70\%$ (Hoàn thành một phần) | Trung bình | Gom các file `check-*.js`, `test-*.js` vào thư mục `scripts/archive/`. |
| **Token Bucket Rate Limiter Lark** | $60\%$ (Thiết kế xong) | Trung bình | Tích hợp thư viện điều tiết 5 req/s cho Lark API để tránh lỗi 429 khi batch lớn. |
| **Tự động hóa Module Bảo hành** | $80\%$ (Chạy Manual) | Thấp | Hiện đang tắt Cron tự động; cần chốt quy trình với CSKH trước khi bật `true`. |
| **Xây dựng Admin Web Dashboard** | $30\%$ (Đã có bản thiết kế) | Thấp | Xây dựng giao diện Web theo kế hoạch `frontend_plan.md` để theo dõi hệ thống. |

---

### 9.2. Ma trận Rủi ro & Biện pháp Giảm thiểu (Risk Management)

| Rủi ro tiềm ẩn (Risk) | Khả năng xảy ra | Mức độ tác động | Biện pháp phòng ngừa & Giảm thiểu |
|---|---|---|---|
| **Hết hạn mức Quota API Lark** | Trung bình | Cao | Tối ưu gom batch 500 records/lần, chỉ update khi có thay đổi, nâng cấp gói Lark kịp thời. |
| **Shop gỡ quyền / Token sàn hết hạn** | Thấp | Cao | Cơ chế Auto Refresh Token trước 30 ngày; gửi cảnh báo sớm qua Lark Bot. |
| **J&T đổi giao diện Portal VIP** | Thấp | Trung bình | Cập nhật lại bộ selector trong script Playwright `refresh-jt-vip-token.js`. |
| **VPS bị đầy ổ cứng do Logs/Docker** | Thấp | Trung bình | Thiết lập log rotation cho Docker (`max-size: 100m`, `max-file: 3`) và cron dọn log cũ. |

---

# 10. KẾ HOẠCH BÀN GIAO VÀ BIÊN BẢN XÁC NHẬN (HANDOVER PLAN & SIGN-OFF)

---

### 10.1. Trình tự 7 bước thực hiện buổi bàn giao (Handover Agenda)

1. **Bước 1 (Trước buổi họp):** Gửi tài liệu bàn giao này cho người tiếp nhận đọc và nghiên cứu trước 1–2 ngày.
2. **Bước 2 (Kiến trúc & Luồng nghiệp vụ):** Trình bày tổng quan sơ đồ kiến trúc 5 tầng, luồng dữ liệu Webhook, cơ chế Reconcile và máy trạng thái `Chưa về kho` $\rightarrow$ `Cần kiểm tra`.
3. **Bước 3 (Demo Trực tiếp):** Demo cài đặt từ đầu ở Local, khởi động Docker, chạy thử nghiệm quét đơn và tra cứu database.
4. **Bước 4 (Thực hành có giám sát):** Cho người tiếp nhận tự thao tác các lệnh deploy, kiểm tra log, chạy script lấy token J&T VIP và trigger reconcile.
5. **Bước 5 (Giải đáp thắc mắc):** Trả lời toàn bộ các câu hỏi kỹ thuật chuyên sâu và các trường hợp ngoại lệ.
6. **Bước 6 (Chuyển giao quyền quản trị):** Chuyển giao tài khoản Developer sàn, App Lark, cấu hình SSH Key trên VPS và xoay vòng mật khẩu.
7. **Bước 7 (Ký biên bản nghiệm thu):** Hai bên rà soát checklist và ký biên bản xác nhận hoàn tất bàn giao.

---

### 10.2. Tiêu chí Nghiệm thu Bàn giao (Acceptance Criteria Checklist)

Người tiếp nhận được coi là đã tiếp nhận thành công khi tự thực hiện được các tiêu chí sau:

- [ ] **Tiêu chí 1:** Tự cài đặt và khởi động thành công hệ thống từ đầu trên máy Local (`npm run start:dev` + `docker compose up -d`).
- [ ] **Tiêu chí 2:** Tự truy cập được vào PostgreSQL và Redis để xem dữ liệu đơn hàng và trạng thái hàng đợi.
- [ ] **Tiêu chí 3:** Tự chạy được script lấy Token J&T VIP (`npm run refresh:jt-token`) và script quét bù (`npm run scan:now`).
- [ ] **Tiêu chí 4:** Hiểu rõ cách xử lý khi Lark báo lỗi hết Quota API hoặc khi phát hiện Stale Mapping.
- [ ] **Tiêu chí 5:** Tự thực hiện được quy trình Deploy và Rollback an toàn trên môi trường máy chủ VPS.
- [ ] **Tiêu chí 6:** Nắm toàn bộ thông tin đăng nhập và quyền Admin của các hệ thống bên ngoài mà không cần phụ thuộc vào tài khoản cá nhân của người bàn giao.

---

### 10.3. Mẫu Biên bản Bàn giao & Xác nhận trách nhiệm (Sign-Off Form)

```text
========================================================================================
                         BIÊN BẢN BÀN GIAO HỆ THỐNG PHẦN MỀM
Dự án: Hệ thống đồng bộ đơn hàng TikTok / Shopee / Vận chuyển lên Lark Base (tiktok-lark-sync)
Thời gian bàn giao: Ngày ..... tháng ..... năm 2026
Địa điểm: ..............................................................................

BÊN BÀN GIAO (Người phát triển hệ thống):
- Họ và tên: ............................................................................
- Chức vụ: .............................................................................

BÊN TIẾP NHẬN (Kỹ thuật viên / DevOps tiếp nhận):
- Họ và tên: ............................................................................
- Chức vụ: .............................................................................

NỘI DUNG XÁC NHẬN BÀN GIAO:
1. Đã bàn giao đầy đủ toàn bộ mã nguồn dự án, cấu hình Docker, Database Schema và tài liệu kỹ thuật.
2. Đã bàn giao toàn bộ quyền quản trị VPS, Database, Redis, TikTok Partner, Shopee Partner, Lark App.
3. Bên tiếp nhận đã thực hành chạy thử nghiệm hệ thống, deploy, xem log và xử lý sự cố thành công.
4. Hai bên thống nhất chuyển giao toàn bộ trách nhiệm vận hành hệ thống kể từ ngày ký biên bản.

          ĐẠI DIỆN BÊN BÀN GIAO                                ĐẠI DIỆN BÊN TIẾP NHẬN
           (Ký và ghi rõ họ tên)                                (Ký và ghi rõ họ tên)
========================================================================================
```

---

# 11. CẨM NANG THAO TÁC CHUẨN (STANDARD OPERATING PROCEDURES - SOPs)

---

### SOP 1: Quy trình Thêm Shop Mới (Zero Code Change)

Hệ thống được thiết kế theo kiến trúc Dynamic Master Data, cho phép thêm bất kỳ Shop TikTok hoặc Shopee mới nào mà **không cần sửa một dòng mã nguồn hay khởi động lại Server**:

```mermaid
flowchart LR
    A["1. Người quản lý Shop<br/>Ủy quyền OAuth"] --> B["2. Lấy Authorization Code<br/>hoặc Token từ Sàn"]
    B --> C["3. Insert Shop vào DB<br/>(Bảng shops)"]
    C --> D["4. Lưu Token vào DB<br/>(tiktok/shopee_tokens)"]
    D --> E["5. Hệ thống tự động<br/>kích hoạt quét (Active)"]
```

#### Các bước thực hiện chi tiết:

1. **Bước 1: Ủy quyền ứng dụng trên Sàn:**
   - **Với TikTok Shop:** Gửi link ủy quyền cho chủ shop:
     `https://services.tiktokshops.com/open/authorize?service_id=<SERVICE_ID>`
     Sau khi chủ shop duyệt, sàn sẽ redirect về URL callback chứa `code`.
   - **Với Shopee:** Gửi link ủy quyền Shopee Partner:
     `https://partner.shopeemobile.com/api/v2/shop/auth_partner?partner_id=<ID>&redirect=<URL>`
2. **Bước 2: Lấy Token từ sàn:**
   - Gọi API trao đổi `code` lấy `access_token` và `refresh_token`.
3. **Bước 3: Nạp Shop vào Database PostgreSQL:**
   ```sql
   INSERT INTO shops (platform, shop_id, shop_code, shop_name, shop_cipher, brand, is_active, created_at, updated_at)
   VALUES ('TIKTOK', '749881234567890', 'VNLC_NEW_SHOP', 'TikTok Shop Mới', 'GCP_xxxxxx', 'GOODFIT', true, NOW(), NOW());
   ```
4. **Bước 4: Lưu Token mã hóa vào Database:**
   - Sử dụng script tiện ích có sẵn để mã hóa AES-256 và lưu token:
     ```bash
     node scripts/add-shop-local.js --platform=TIKTOK --shopId=749881234567890 --code=<AUTH_CODE>
     ```
5. **Bước 5: Kiểm tra kết quả:**
   - Chạy lệnh quét thử nghiệm cho shop mới:
     ```bash
     node scripts/test-tiktok-order.js --shopId=749881234567890
     ```

---

### SOP 2: Quy trình Xử lý khi Lark Bitable bị Sửa Cột / Đổi Cấu trúc

Nếu đội ngũ CSKH vô tình đổi tên cột hoặc thêm cột mới trên bảng Lark Base:

1. **Kiểm tra schema hiện tại của bảng Lark Base:**
   ```bash
   node scripts/check-lark-schema.js
   ```
   *Script sẽ in ra danh sách toàn bộ các trường (Fields) và Field ID tương ứng.*
2. **Đối chiếu tên cột trong Codebase:**
   - Mở file [`src/modules/lark/lark-record.service.ts`](file:///d:/E/tiktok/src/modules/lark/lark-record.service.ts)
   - Kiểm tra mapping 10 trường:
     - `Mã đơn gốc`
     - `Mã đơn trả`
     - `ID_SHOP`
     - `Loại đơn`
     - `Thương hiệu`
     - `Trạng thái`
     - `Ngày tạo đơn`
     - `Ngày về kho`
     - `Kho gửi`
     - `Chi tiết đơn`
3. **Xử lý:**
   - Nếu CSKH đổi tên cột (ví dụ từ `Kho gửi` thành `Kho xuất hàng`), bạn có 2 cách:
     - *Cách 1 (Khuyến nghị):* Yêu cầu CSKH đổi lại đúng tên cột chuẩn ban đầu.
     - *Cách 2:* Cập nhật hằng số tên field trong `lark-record.service.ts` và deploy lại API.

---

### SOP 3: Quy trình Quét lại Toàn bộ Lịch sử (Historical Backfill / Full Reconcile)

Khi cần đồng bộ bù dữ liệu của các tháng trước (hoặc khi mới kết nối hệ thống lần đầu):

1. **Tạm thời điều chỉnh mốc thời gian bắt đầu trong file `.env` trên VPS:**
   ```env
   # Đổi ngày bắt đầu quét về mốc mong muốn (vd: từ 01/01/2026):
   SYNC_MIN_DATE=2026-01-01T00:00:00+07:00
   ```
2. **Chạy script quét toàn diện phân trang:**
   ```bash
   node scripts/full-sync.js --days=60
   ```
3. **Theo dõi tiến độ trong Database:**
   ```sql
   SELECT platform, count(*) as total_orders, min(order_created_at), max(order_created_at) 
   FROM normalized_requests 
   GROUP BY platform;
   ```
4. **Đẩy bù mốc `Ngày về kho` cho các đơn hoàn thành công:**
   ```bash
   node scripts/hotfix-replay-warehouse-status.js
   ```
5. **Khôi phục lại `SYNC_MIN_DATE` ban đầu trong file `.env`.**

---

### SOP 4: Quy trình Xử lý khi Token Sàn Hết Hạn / Hủy Ủy Quyền

1. **Dấu hiệu nhận biết:** Log hiển thị `Token expired` hoặc `Invalid access_token (error code: 105002)`.
2. **Bước 1: Chạy script kiểm tra thời hạn toàn bộ token:**
   ```bash
   node scripts/check-tiktok-tokens.js
   ```
3. **Bước 2: Cấp lại Refresh Token:**
   - Nếu `refresh_token` vẫn còn hạn: Hệ thống tự động refresh hoặc chạy thủ công:
     ```bash
     curl -X POST http://localhost:3000/admin/refresh-token/<SHOP_ID>
     ```
   - Nếu `refresh_token` đã hết hạn (sau 365 ngày): Yêu cầu chủ shop thực hiện ủy quyền lại theo **SOP 1** để lấy `code` mới.

---

### SOP 5: Cấu hình và Vận hành Headless AutoToken J&T Express VIP

Hệ thống sử dụng Playwright để tự động đăng nhập portal VIP của J&T Express nhằm duy trì Session Token:

1. **Cấu hình thông tin đăng nhập trong file `.env`:**
   ```env
   JT_VIP_USERNAME=<USERNAME_VIP_TRONG_VAULT>
   JT_VIP_PASSWORD=<PASSWORD_VIP_TRONG_VAULT>
   JT_VIP_CUSTOMER_CODE=<MA_KHACH_HANG_VIP>
   ```
2. **Chạy script làm mới Token thủ công:**
   ```bash
   node scripts/refresh-jt-vip-token.js
   ```
   *Quá trình thực thi sẽ mở trình duyệt Chromium ngầm, truy cập `vip.jtexpress.vn`, tự động điền form, giải mã Captcha (nếu có), trích xuất Bearer Token và ghi vào file `AutoToken/jt_token.json`.*
3. **Kiểm tra file Token sinh ra:**
   ```bash
   cat AutoToken/jt_token.json
   ```

---

### SOP 6: Bảo trì & Dọn dẹp Định kỳ Máy chủ Production (Server Maintenance)

Thực hiện định kỳ mỗi tháng một lần vào khung giờ thấp điểm (00:00 - 02:00):

```bash
# 1. Kiểm tra dung lượng ổ cứng VPS:
df -h

# 2. Dọn dẹp các Docker images/containers/build cache không sử dụng (an toàn):
docker system prune -f

# 3. Xem kích thước Database PostgreSQL:
docker exec -it tiktok_lark_postgres psql -U postgres -d tiktok_lark_sync -c "SELECT pg_size_pretty(pg_database_size('tiktok_lark_sync'));"

# 4. Chạy VACUUM ANALYZE để tối ưu hóa chỉ mục CSDL:
docker exec -it tiktok_lark_postgres psql -U postgres -d tiktok_lark_sync -c "VACUUM ANALYZE;"

# 5. Dọn dẹp log đồng bộ cũ hơn 90 ngày:
docker exec -it tiktok_lark_postgres psql -U postgres -d tiktok_lark_sync -c "DELETE FROM sync_logs WHERE created_at < NOW() - INTERVAL '90 days' AND status = 'SUCCESS';"
```

---

### SOP 7: Cài đặt và Sử dụng Chrome Extension "J&T VIP Token Auto-Sync" (`AutoToken/`)

Đây là công cụ tiện ích giúp tự động hóa 100% việc bắt và làm mới Token J&T VIP Portal mà không sợ bị chặn Captcha:

```mermaid
flowchart LR
    A["1. Nhân sự CSKH/Kế toán<br/>mở trình duyệt Chrome"] --> B["2. Đăng nhập vào<br/>khachhang.jtexpress.vn"]
    B --> C["3. Extension ngầm bắt<br/>AuthToken JWT (eyJ...)"]
    C --> D["4. Gửi POST về VPS<br/>/admin/warranty-return/update-token"]
    D --> E["5. Backend nạp Token<br/>và kích hoạt quét bù ngay"]
```

#### Hướng dẫn cài đặt cho nhân sự tiếp nhận / CSKH:

1. **Bước 1: Mở trang quản lý Tiện ích của Chrome:**
   - Mở trình duyệt Google Chrome, truy cập vào đường dẫn: `chrome://extensions/`
2. **Bước 2: Bật Chế độ Dành cho Nhà phát triển:**
   - Gạt nút **"Chế độ dành cho nhà phát triển" (Developer mode)** ở góc trên cùng bên phải màn hình sang trạng thái **BẬT (ON)**.
3. **Bước 3: Tải Tiện ích đã giải nén:**
   - Nhấn nút **"Tải tiện ích đã giải nén" (Load unpacked)** ở góc trên bên trái.
   - Chọn thư mục `AutoToken/` trong thư mục dự án (`d:/E/tiktok/AutoToken`).
4. **Bước 4: Kiểm tra cấu hình địa chỉ Server VPS:**
   - Mở file [`AutoToken/background.js`](file:///d:/E/tiktok/AutoToken/background.js), dòng 3:
     `const VPS_ENDPOINT = 'http://<VPS_IP>:3000/admin/warranty-return/update-token';`
   - Đảm bảo `<VPS_IP>` là địa chỉ IP máy chủ Production hoặc Domain public của backend.
5. **Bước 5: Thử nghiệm thực tế:**
   - Mở tab mới, truy cập và đăng nhập vào portal `https://khachhang.jtexpress.vn`.
   - Bấm vào biểu tượng mảnh ghép Extension trên Chrome $\rightarrow$ Chọn ghim **J&T VIP Token Auto-Sync**.
   - Mở popup Extension: Bạn sẽ thấy dòng thông báo màu xanh:
     `✅ Đã đồng bộ Token JWT lên VPS thành công lúc [Thời gian thực]`.
   - Phía máy chủ VPS sẽ ngay lập tức nhận token và thực hiện quét đối soát mốc ngày hoàn kho mà không cần gõ lệnh thủ công.

---

# 12. DANH MỤC CLI SCRIPTS VẬN HÀNH (OPERATIONAL CLI RUNBOOK)

Thư mục `scripts/` chứa các công cụ CLI phục vụ toàn bộ các thao tác kỹ thuật:

| Tên Script File | Cú pháp thực thi | Mục đích sử dụng chi tiết |
|---|---|---|
| `scripts/verify-env.js` | `node scripts/verify-env.js` | Kiểm tra tính hợp lệ của toàn bộ biến môi trường `.env` trước khi khởi động. |
| `scripts/add-shop-local.js` | `node scripts/add-shop-local.js` | Nạp nhanh cấu hình shop mẫu vào bảng `shops` ở Local/Prod. |
| `scripts/check-lark-schema.js` | `node scripts/check-lark-schema.js` | Tra cứu Field IDs, tên cột và kiểm tra kết nối API Lark Base Bitable. |
| `scripts/check-tiktok-tokens.js` | `node scripts/check-tiktok-tokens.js` | Kiểm tra thời hạn `access_token` và `refresh_token` của toàn bộ các shop TikTok. |
| `scripts/daily-reconcile.js` | `node scripts/daily-reconcile.js` | Trigger quét đối soát thủ công đơn hàng trong 15 ngày gần nhất. |
| `scripts/full-sync.js` | `node scripts/full-sync.js --days=30` | Quét toàn diện lịch sử N ngày để backfill dữ liệu. |
| `scripts/get-shopee-tokens.js` | `node scripts/get-shopee-tokens.js` | Lấy và giải mã token Shopee từ Database để kiểm tra. |
| `scripts/refresh-jt-vip-token.js`| `node scripts/refresh-jt-vip-token.js`| Chạy Playwright headless tự động đăng nhập lấy token mới cho portal J&T VIP. |
| `scripts/test-jt-api.js` | `node scripts/test-jt-api.js --billCode=...` | Tra cứu chi tiết lịch trình một mã vận đơn J&T Express cụ thể. |
| `scripts/test-tiktok-order.js` | `node scripts/test-tiktok-order.js --orderId=...` | Gọi API TikTok lấy chi tiết 1 đơn hàng và in cấu trúc JSON. |
| `scripts/test-shopee-sync.js` | `node scripts/test-shopee-sync.js` | Kiểm tra toàn diện luồng lấy đơn và THHT từ Shopee Open API. |
| `scripts/hotfix-replay-warehouse-status.js` | `node scripts/hotfix-replay-warehouse-status.js` | Quét lại toàn bộ đơn trong DB, kiểm tra tracking vận chuyển và cập nhật mốc ngày về kho lên Lark. |
| `scripts/view-queue-status.js` | `node scripts/view-queue-status.js` | Xem số lượng jobs đang chờ (`waiting`), đang chạy (`active`), lỗi (`failed`) trong Redis BullMQ. |

---

# 13. BẢNG TRA CỨU MÃ TRẠNG THÁI LIÊN NỀN TẢNG (CROSS-PLATFORM STATUS MAPPING)

---

### 13.1. Ma trận Trạng thái Đơn hàng & Phân loại Nghiệp vụ

| Nền tảng (Platform) | Mã trạng thái thô (Raw Status) | Loại đơn (`request_type`) | Trạng thái nội bộ (`internal_status`) | Hiển thị trên Lark Base |
|---|---|---|---|---|
| **TikTok Shop** | `CANCELLED` (Lý do bưu tá giao thất bại) | `ORDER` | `Chưa về kho` / `Cần kiểm tra` | `Chưa về kho` / `Cần kiểm tra` |
| **TikTok Shop** | `RETURN_REQUEST_CREATED` / `AFTER_SALE_APPLY` | `RETURN` | `Chưa về kho` | `Chưa về kho` |
| **TikTok Shop** | `RETURN_PACKAGE_DELIVERED` / `PACKAGE_RECEIVED` | `RETURN` | `Cần kiểm tra` | `Cần kiểm tra` |
| **Shopee** | `IN_CANCEL` / `CANCELLED` (Buyer cancel/Delivery failed) | `CANCEL` / `ORDER` | `Chưa về kho` / `Cần kiểm tra` | `Chưa về kho` / `Cần kiểm tra` |
| **Shopee** | `REQUESTED` / `PROCESSING` (Return/Refund) | `RETURN` | `Chưa về kho` | `Chưa về kho` |
| **Shopee** | `ACCEPTED` / `REFUND_PAID` / `CLOSED` | `RETURN` | `Cần kiểm tra` | `Cần kiểm tra` |

---

### 13.2. Từ điển Sự kiện Vận chuyển Xác định "Ngày về kho"

| Đơn vị vận chuyển | Mã / Tên sự kiện nhận biết kiện hàng đã hoàn về | Hành động của Hệ thống |
|---|---|---|
| **Viettel Post** | `STATUS_NAME` chứa `Chuyển hoàn thành công`, `Phát hoàn thành công`, `Giao thành công cho người gửi` | Trích xuất `STATUS_DATE` $\rightarrow$ gán `warehouse_received_at` $\rightarrow$ Đổi trạng thái `Cần kiểm tra`. |
| **J&T Express VIP** | `scanTypeCode = '117'` (`Returned Sign` - Ký nhận trả lại thành công) | Trích xuất `scanTime` $\rightarrow$ gán `warehouse_received_at` $\rightarrow$ Đổi trạng thái `Cần kiểm tra`. |
| **J&T Express VIP** | `scanTypeCode = '116'` (`Returning` - Đang hoàn hàng) | Giữ nguyên trạng thái `Chưa về kho`, tiếp tục theo dõi qua Cron. |
| **SPX Express** | `tracking_status` = `RETURN_SUCCESS` / `DELIVERED_TO_SENDER` | Trích xuất thời điểm sự kiện $\rightarrow$ gán `warehouse_received_at` $\rightarrow$ Đổi trạng thái `Cần kiểm tra`. |

---

# 14. CÂU HỎI THƯỜNG GẶP VÀ TÌNH HUỐNG ĐẶC BIỆT (FAQs)

---

#### Q1: Làm thế nào để biết hệ thống có đang bị sót đơn hàng nào không?
- **Trả lời:** Hệ thống có cơ chế bảo vệ 3 lớp: Webhook realtime tiếp nhận ngay lập tức, Reconcile 30 phút quét bù khoảng trễ 2 giờ, và Reconcile Daily 02:00 sáng quét sâu 15 ngày. Để kiểm tra số lượng đơn so với sàn, bạn có thể chạy:
  ```bash
  node scripts/daily-reconcile.js
  ```
  Và so khớp tổng số lượng đơn ghi nhận trong ngày tại bảng `normalized_requests` với trang quản trị Seller Center của shop.

---

#### Q2: Nếu Lark Base đạt đến giới hạn 50.000 dòng bản ghi của gói miễn phí thì sao?
- **Trả lời:** Khi bảng đạt xấp xỉ 50.000 dòng, quản trị viên Lark cần:
  1. Tạo một Bảng Bitable mới (ví dụ: `CSKH_2027`) hoặc nâng cấp gói Lark Doanh nghiệp.
  2. Cập nhật `LARK_TABLE_ID_CSKH` mới vào file `.env` trên VPS.
  3. Khởi động lại container API: `docker compose up -d --build api`.
  *Lưu ý: Hệ thống sẽ tự động tạo các bản ghi mới trên bảng mới mà không làm mất dữ liệu lịch sử trong PostgreSQL.*

---

#### Q3: Tại sao một số đơn hàng có trạng thái `Cần kiểm tra` nhưng cột `Ngày về kho` bị lệch vài tiếng so với thực tế?
- **Trả lời:** Điều này thường do định dạng múi giờ từ đối tác:
  - Một số API sàn gửi mốc Unix Timestamp theo chuẩn UTC (+0).
  - Hệ thống tự động chuyển đổi toàn bộ mốc thời gian về múi giờ Việt Nam (`Asia/Ho_Chi_Minh` - GMT+7).
  - Nếu đơn vị vận chuyển quét mã nhập kho lúc 14:00 nhưng server vận chuyển đẩy log chậm 1 giờ, mốc thời gian hiển thị trên Lark là mốc thời gian thực tế của bưu cục (`scanTime`), không phải thời gian nhận Webhook.

---

#### Q4: Khi khởi động lại VPS, hệ thống có tự chạy lại không?
- **Trả lời:** **Có**. File `docker-compose.yml` được cấu hình chính sách `restart: unless-stopped` cho toàn bộ 3 containers (`api`, `postgres`, `redis`). Khi VPS reboot, Docker daemon sẽ tự động khởi động lại toàn bộ hệ thống mà không cần người can thiệp.

---

#### Q5: Làm sao để thêm một từ khóa mới nhận biết Kho Hà Nội hay TPHCM?
- **Trả lời:** Mở file [`src/modules/sync/normalizer.service.ts`](file:///d:/E/tiktok/src/modules/sync/normalizer.service.ts), tìm hàm `resolveWarehouseLocation()`, bổ sung thêm từ khóa vào mảng `hnKeywords` hoặc `hcmKeywords`, sau đó chạy `npm run test` và deploy lại API.

---

# 15. CẤU TRÚC JSON PAYLOAD VÀ MẪU DỮ LIỆU ĐẶC TẢ (DATA CONTRACTS & SAMPLE PAYLOADS)

---

### 15.1. Mẫu Payload Webhook TikTok Shop (`ORDER_STATUS_CHANGE`)

```json
{
  "type": 1,
  "shop_id": "749881234567890",
  "timestamp": 1771987200,
  "data": {
    "order_id": "578912345678901234",
    "order_status": "CANCELLED",
    "cancel_reason": "Package delivery failed: recipient unreachable",
    "cancel_user": "LOGISTICS_OPERATOR",
    "update_time": 1771987150
  }
}
```

---

### 15.2. Mẫu Payload Webhook Shopee (Push Code 4: `RETURN_UPDATE`)

```json
{
  "shop_id": 123456789,
  "code": 4,
  "timestamp": 1771987250,
  "data": {
    "return_sn": "260826000000000",
    "ordersn": "260826ABCD1234",
    "status": "ACCEPTED",
    "update_time": 1771987240,
    "tracking_number": "SPXVN0123456789",
    "refund_amount": 250000
  }
}
```

---

### 15.3. Mẫu Payload Webhook Viettel Post (Hành trình vận đơn)

```json
{
  "DATA": [
    {
      "ORDER_NUMBER": "VT0123456789",
      "ORDER_REFERENCE": "578912345678901234",
      "STATUS_DATE": "26/08/2026 14:30:00",
      "STATUS_NAME": "Chuyển hoàn thành công về Bưu cục nhận hàng",
      "NOTE": "Đã phát hoàn thành công cho người gửi tại kho Hà Nội",
      "LOC_NAME": "Bưu cục Thanh Xuân - Hà Nội"
    }
  ]
}
```

---

### 15.4. Mẫu Payload Response từ J&T Express VIP API

```json
{
  "code": "1",
  "msg": "Success",
  "data": [
    {
      "billCode": "841234567890",
      "details": [
        {
          "scanTime": "2026-08-26 15:10:00",
          "scanTypeName": "Ký nhận trả lại",
          "scanTypeCode": "117",
          "desc": "Bưu kiện đã được trả lại và ký nhận thành công tại Bưu cục kho gửi Hà Nội"
        },
        {
          "scanTime": "2026-08-25 10:00:00",
          "scanTypeName": "Đang chuyển hoàn",
          "scanTypeCode": "116",
          "desc": "Bưu kiện đang trong quá trình chuyển hoàn về người gửi"
        }
      ]
    }
  ]
}
```

---

### 15.5. Mẫu Payload Bản ghi Chuẩn hóa (`normalized_requests.payload`)

```json
{
  "Mã đơn gốc": "578912345678901234",
  "Mã đơn trả": "RT5789123456",
  "ID_SHOP": "VNLC6WWLQL",
  "Loại đơn": "Hoàn tiền",
  "Thương hiệu": "GOODFIT",
  "Trạng thái": "Cần kiểm tra",
  "Ngày tạo đơn": 1771900000000,
  "Ngày về kho": 1771987800000,
  "Kho gửi": "Hà Nội",
  "Chi tiết đơn": "1x Băng quấn bảo vệ cổ tay GoodFit GF101 (Đen) | Lý do: Khách không ưng ý"
}
```

---

# 16. HƯỚNG DẪN MỞ RỘNG HỆ THỐNG (DEVELOPER EXTENSION & SCALING GUIDE)

---

### 16.1. Hướng dẫn Tích hợp Sàn Thương Mại Điện Tử Mới (Ví dụ: Lazada Open Platform)

Để tích hợp thêm một sàn mới, lập trình viên thực hiện theo 4 bước chuẩn kiến trúc:

```mermaid
flowchart LR
    A["1. Thêm Enum Sàn<br/>(schema.prisma)"] --> B["2. Tạo Module Client<br/>(src/modules/lazada)"]
    B --> C["3. Viết Mapper Chuẩn hóa<br/>(lazada.mapper.ts)"]
    C --> D["4. Đăng ký Webhook Route<br/>(lazada.controller.ts)"]
```

1. **Bước 1:** Mở `prisma/schema.prisma`, mở rộng cột `platform` trong bảng `shops`, `normalized_requests` hỗ trợ giá trị `LAZADA`.
2. **Bước 2:** Tạo thư mục `src/modules/lazada/` bao gồm `lazada-api.client.ts` và `lazada.service.ts` để gọi API Open Platform của sàn mới.
3. **Bước 3:** Viết hàm chuẩn hóa dữ liệu trong `src/modules/sync/normalizer.service.ts` để map response đơn hàng của sàn mới về đối tượng `NormalizedData`.
4. **Bước 4:** Tạo Webhook Controller `lazada.controller.ts` để tiếp nhận sự kiện realtime từ sàn và đẩy job vào hàng đợi BullMQ.

---

### 16.2. Hướng dẫn Mở rộng Quy mô Khi Vượt Quá 100+ Gian Hàng (Scaling to 100+ Shops)

Khi doanh nghiệp phát triển mở rộng lên hàng trăm gian hàng với hàng chục nghìn đơn hàng mỗi ngày:

1. **Tách biệt Service API và Service Worker (Decoupled Worker Pattern):**
   - Chạy 1 container riêng chuyên nhận Webhook (`api-server`) với cấu hình CPU thấp.
   - Chạy cụm 3–5 container Worker (`queue-worker`) độc lập chuyên xử lý hàng đợi BullMQ và gọi API đồng bộ.
2. **Tối ưu hóa Phân luồng theo Shop (Job Sharding by Shop ID):**
   - Phân chia hàng đợi Redis thành các queue chuyên biệt (`sync:tiktok`, `sync:shopee`, `sync:reconcile`) để các tác vụ không chiếm dụng tài nguyên lẫn nhau.
3. **Thiết lập Connection Pooling cho PostgreSQL:**
   - Cấu hình `pgbouncer` đứng trước PostgreSQL để duy trì ổn định hàng nghìn kết nối đồng thời từ các workers.

---

# 17. QUY CHUẨN XÂY DỰNG GIAO DIỆN QUẢN TRỊ ADMIN DASHBOARD (FRONTEND ROADMAP)

Hệ thống đã có sẵn nền tảng REST APIs hoàn chỉnh tại `AdminController`. Dưới đây là thiết kế kiến trúc đề xuất cho giao diện Frontend Web Dashboard (theo kế hoạch `frontend_plan.md`):

```mermaid
flowchart TD
    UI["Frontend SPA<br/>(React 18 + Vite + Tailwind CSS)"] 
    UI -->|REST APIs| AC["AdminController (/admin/*)"]
    AC --> DB["PostgreSQL<br/>(Shop / Order / Logs)"]
    AC --> RD["Redis BullMQ<br/>(Queue Metrics)"]
```

### Danh sách các Màn hình Quản trị (Admin Screens):

1. **Màn hình Tổng quan (Overview Dashboard):**
   - Card thống kê: Tổng số đơn hoàn trong ngày, Tỷ lệ đơn đã về kho (`%`), Số lượng job đang chờ trong Queue.
   - Biểu đồ thời gian thực: Lưu lượng Webhook tiếp nhận theo giờ (TikTok vs Shopee vs Viettel Post).
2. **Màn hình Quản lý Gian hàng (Shop Management):**
   - Bảng danh sách các Shop (`shops` table).
   - Nút gạt bật/tắt quét đơn (`is_active`).
   - Cảnh báo thời hạn Token của từng shop (Đèn xanh: >30 ngày, Đèn vàng: <7 ngày, Đèn đỏ: Đã hết hạn).
   - Nút bấm ủy quyền nhanh (OAuth One-Click Flow).
3. **Màn hình Tra cứu & Replay Đơn hàng (Order Explorer & Replay):**
   - Bộ lọc tìm kiếm: Mã đơn gốc, Mã đơn trả, ID_SHOP, Thương hiệu, Trạng thái.
   - Nút `Replay Sync`: Kích hoạt đồng bộ lại ngay lập tức một đơn hàng cụ thể lên Lark Base.
4. **Màn hình Giám sát Hàng đợi & Nhật ký Lỗi (Queue & Sync Logs Monitor):**
   - Xem trực quan các job trong BullMQ (Waiting, Active, Failed).
   - Bảng tra cứu `sync_logs` có phân trang, tô màu mã lỗi và xem nhanh JSON payload snapshot.

---

# 18. DANH BẠ LIÊN HỆ VÀ ĐƯỜNG DÂY NÓNG KỸ THUẬT (COMMUNICATION DIRECTORY)

---

### 18.1. Ma trận Phân cấp Xử lý Sự cố (Incident Escalation Matrix)

```mermaid
flowchart TD
    E1["CẤP ĐỘ 1: Kỹ thuật viên Tiếp nhận (L1)<br/>- Khởi động lại service, kiểm tra log<br/>- Chạy script lấy lại token J&T / Reconcile"] -->|Không khắc phục được trong 30 phút| E2["CẤP ĐỘ 2: Trưởng nhóm Kỹ thuật / DevOps (L2)<br/>- Can thiệp Database, Rollback phiên bản<br/>- Cấu hình lại hạ tầng VPS / Docker / Cloudflare"]
    E2 -->|Sự cố diện rộng / Đối tác lỗi API| E3["CẤP ĐỘ 3: Trưởng phòng CSKH & Ban Quản lý (L3)<br/>- Làm việc với sàn TikTok / Shopee / Lark Support<br/>- Thông báo quy trình vận hành thủ công tạm thời"]
```

---

### 18.2. Danh bạ Hỗ trợ Kỹ thuật Các Nền tảng Bên ngoài

| Hệ thống đối tác | Kênh hỗ trợ chính thức | Thời gian phản hồi cam kết | Ghi chú & Đầu mối |
|---|---|---|---|
| **TikTok Shop Partner Support** | Ticket trên cổng Partner Center / Email: `partner-support@tiktok.com` | 24 - 48 giờ | Cung cấp `App Key` và `Trace ID` khi gửi ticket. |
| **Shopee Open Platform Support** | Portal: `partner.shopeemobile.com` $\rightarrow$ Help Center | 12 - 24 giờ | Cung cấp `Partner ID`, `Shop ID` và mã lỗi HTTP. |
| **Lark Suite Support** | Live Chat trực tiếp trong ứng dụng Lark / Lark CS Team | 15 - 30 phút | Liên hệ Lark Success Manager của công ty. |
| **J&T Express Technical Team** | Hotline Kỹ thuật bưu cục / Quản lý tài khoản VIP | Giờ hành chính | Đầu mối phụ trách tài khoản doanh nghiệp. |
| **Viettel Post IT Department** | Hotline Viettel Post / Cổng hỗ trợ Webhook Developer | Giờ hành chính | Đầu mối IT phụ trách tích hợp Webhook. |

---

# 19. TỔNG KẾT VÀ BẢN QUYỀN HỆ THỐNG

Tài liệu bàn giao này là tài sản trí tuệ và tài liệu hướng dẫn kỹ thuật nội bộ của công ty. Toàn bộ mã nguồn dự án, cấu trúc cơ sở dữ liệu, các thuật toán bóc tách dữ liệu thông minh và tài liệu hướng dẫn được chuyển giao trọn vẹn cho đội ngũ kỹ thuật tiếp nhận.

> **Chúc đội ngũ tiếp nhận vận hành hệ thống luôn ổn định, chính xác và phát triển thêm nhiều tính năng đột phá mới!** 🚀

---
*Tài liệu bàn giao hoàn chỉnh được biên soạn và bảo lưu nội bộ dự án `tiktok-lark-sync`.*





