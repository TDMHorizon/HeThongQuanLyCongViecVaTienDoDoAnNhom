# Thiết kế Cơ chế Đồng bộ GitHub Thông minh & Tối ưu Quota API

> Tài liệu phục vụ viết báo cáo Đồ án Cơ sở (Chương Thiết kế Hệ thống) và bảo vệ trước Hội đồng.

---

## 1. Bối cảnh & Bài toán Kỹ thuật
Hệ thống tích hợp **GitHub Tiến độ Dashboard** cho phép Giảng viên và Sinh viên theo dõi dòng thời gian `commit`, `pull requests`, `branches` và thống kê tỷ trọng đóng góp code theo từng thành viên trong nhóm.

Tuy nhiên, khi kết nối trực tiếp tới **GitHub REST API** ở chế độ công khai (chưa gắn Personal Access Token), GitHub áp đặt giới hạn nghiêm ngặt:
- **Không có Token:** Tối đa **60 lượt gọi (requests) / giờ** trên mỗi địa chỉ IP.
- **Có Token:** Tối đa **5.000 lượt gọi / giờ**.
- Mỗi lần lấy đầy đủ dữ liệu một Repository gồm 5 truy vấn song song (`/repos`, `/commits`, `/contributors`, `/branches`, `/pulls`).

Nếu thiết kế theo hướng *Polling liên tục* (mỗi 10–30 giây tự động gọi lại) hoặc *Reload nào cũng gọi GitHub*, hệ thống sẽ nhanh chóng chạm ngưỡng `HTTP 403 Rate Limit Exceeded` chỉ sau vài phút khi nhiều sinh viên hoặc giảng viên cùng xem.

---

## 2. Giải pháp Kiến trúc 3 Lớp (Role-Based + Cooldown 5 Phút + ETag Cache)

Hệ thống giải quyết triệt để bài toán trên thông qua mô hình **Backend Proxy + SQLite Cache** tại bảng phụ trợ `lien_ket_github` (bảo toàn 9 bảng chuẩn BCNF) kết hợp 3 lớp tối ưu sau:

### Lớp 1 — Chính sách Làm mới Theo Vai trò (Role-Based Auto-Sync)
| Vai trò | Hành vi mặc định khi mở tab GitHub | Lý do thiết kế |
| :--- | :--- | :--- |
| **Giảng viên (`GVPTMH`)** | **BẬT (`autoSync = true`)** | Giảng viên mở tab GitHub để chấm/kiểm tra tiến độ mới nhất của từng nhóm, cần số liệu tự động cập nhật ngay khi truy cập. |
| **Sinh viên** | **TẮT (`autoSync = false`)** | Sinh viên mở dashboard nhiều lần trong ngày khi đang code; mặc định đọc dữ liệu tức thì từ cache SQLite (`0` request ra GitHub), có thể tự bật công tắc **`Tự làm mới khi mở`** hoặc bấm nút **`🔄 Làm mới`** khi vừa `git push`. |

### Lớp 2 — Giới hạn Tần suất Cooldown 5 Phút (`300 giây`)
- Trên mỗi liên kết `ma_do_an` trong `lien_ket_github`, server lưu mốc `last_synced_at`.
- Cả **tự động làm mới** lẫn **bấm nút thủ công `Làm mới`** đều đi qua bộ kiểm tra thời gian:
  $$\text{elapsed} = t_{\text{hiện tại}} - t_{\text{last\_synced\_at}}$$
- Nếu $\text{elapsed} < 300\text{s}$ (chưa đủ 5 phút) và không có cờ ép buộc (`force=1`):
  - Server **không gửi truy vấn nào ra GitHub**, trả về dữ liệu từ `cached_payload_json` kèm `syncMeta.status = "cooldown"` và `remainingSeconds`.
  - Giao diện hiển thị cảnh báo nhỏ kèm bộ đếm ngược (`MM:SS`) và cung cấp nút phụ **`⚡ Bắt buộc làm mới ngay`** (`force=1`) cho tình huống Giảng viên cần kiểm tra gấp ngay khi sinh viên vừa push bài lúc bảo vệ.

### Lớp 3 — Kiểm tra Thay đổi Bằng HTTP `ETag` (`If-None-Match` / `304 Not Modified`)
- Mỗi lần kéo thành công từ GitHub, server lưu `ETag` của danh sách `/commits` vào metadata `_meta.commitsEtag` bên trong `cached_payload_json`.
- Khi quá 5 phút và có yêu cầu kiểm tra lại, server gửi duy nhất **1 request** tới `/commits` kèm header `If-None-Match: <commitsEtag>`:
  - **Nếu repo chưa có commit mới:** GitHub trả về **`HTTP 304 Not Modified`**. Theo quy chuẩn của GitHub API, phản hồi `304` **không bị trừ vào quota `60 requests/giờ`**. Server chỉ gia hạn `last_synced_at` để bắt đầu chu kỳ 5 phút mới và giữ nguyên cache (tiết kiệm 100% quota).
  - **Nếu có commit mới (`HTTP 200 OK`):** Server mới tiến hành kéo đầy đủ `repo`, `contributors`, `branches`, `pulls` và cập nhật lại cache SQLite.

---

## 3. Sơ đồ Tuần tự (Sequence Diagram)

```mermaid
sequenceDiagram
    actor User as Giảng viên / Sinh viên
    participant UI as GitHubDashboardView.jsx
    participant API as server.js (Port 4173)
    participant DB as SQLite (lien_ket_github)
    participant GH as api.github.com

    User->>UI: Mở tab GitHub Tiến độ
    alt Vai trò = GVPTMH (hoặc SV tự bật công tắc)
        UI->>API: GET /api/github/dashboard?projectId=...&autoSync=1
    else Vai trò = Sinh viên (mặc định tắt)
        UI->>API: GET /api/github/dashboard?projectId=...&autoSync=0
        API->>DB: Đọc cached_payload_json
        API-->>UI: Trả Cache ngay (0 request tới GitHub)
    end

    alt autoSync=1 hoặc bấm nút "🔄 Làm mới"
        API->>DB: Kiểm tra last_synced_at
        alt Chưa đủ 5 phút & không phải force=1
            API-->>UI: Trả Cache + status="cooldown", remainingSeconds
            UI-->>User: Cảnh báo nhỏ đếm ngược + nút "⚡ Bắt buộc làm mới ngay"
        else Đã quá 5 phút hoặc force=1
            API->>GH: GET /commits kèm If-None-Match (ETag)
            alt GitHub trả 304 Not Modified
                GH-->>API: 304 (Không trừ quota API)
                API->>DB: Gia hạn last_synced_at = now
                API-->>UI: Trả Cache + status="not_modified"
            else GitHub trả 200 OK (có thay đổi)
                GH-->>API: Dữ liệu mới + ETag mới
                API->>DB: Cập nhật cached_payload_json + last_synced_at
                API-->>UI: Trả Snapshot mới + status="synced"
            end
        end
    end
```

---

## 4. Hiệu quả Tiết kiệm Quota API & Câu hỏi Phản biện Mẫu

### Bảng so sánh mức tiêu thụ GitHub API (với 1 lớp 10 nhóm, mỗi nhóm mở xem 20 lần/giờ)
| Phương án | Số lượt gọi GitHub / giờ | Nguy cơ chạm giới hạn 60 req/giờ |
| :--- | :--- | :--- |
| Gọi trực tiếp mỗi lần mở trang (không cache) | $10 \times 20 \times 5 = \mathbf{1.000\text{ requests}}$ | **Bị khóa ngay sau 1 phút** |
| Polling tự động mỗi 60 giây trên trình duyệt | $10 \times 60 \times 5 = \mathbf{3.000\text{ requests}}$ | **Bị khóa ngay lập tức** |
| **Role-Based + Cooldown 5 phút + `ETag 304` (Giải pháp của nhóm)** | **0 request** khi đang cooldown hoặc chưa có commit mới (`304`); chỉ tốn **5 request** khi thực sự có commit mới sau $\ge 5$ phút | **An toàn vượt mức, vận hành mượt ngay cả khi không cần Token** |

### Gợi ý trả lời Hội đồng khi Bảo vệ
> **Câu hỏi:** *"Nếu sinh viên vừa đẩy code lên GitHub mà hệ thống lưu cache thì Giảng viên xem có bị dữ liệu cũ không, và nếu đồng bộ liên tục có bị GitHub chặn IP không?"*
>
> **Trả lời:** *"Hệ thống phân tách theo vai trò: với Sinh viên mặc định đọc từ cache SQLite và tự bấm 'Làm mới' khi cần; còn với Giảng viên, mỗi khi Giảng viên bấm vào GitHub của nhóm là hệ thống tự động kiểm tra đồng bộ. Để không bị GitHub chặn giới hạn 60 lượt/giờ, bọn em kết hợp 2 cơ chế: (1) Cooldown 5 phút kèm đếm ngược (có nút 'Bắt buộc làm mới ngay' nếu Giảng viên cần kiểm tra gấp lúc chấm bài), và (2) dùng chuẩn HTTP `ETag` (`If-None-Match`) — nếu nhóm không có commit mới, GitHub trả về `304 Not Modified` và không trừ vào quota 60 lượt/giờ."*
