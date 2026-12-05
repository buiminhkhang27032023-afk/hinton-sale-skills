---
name: hinton-meta-ads-library
description: >-
  Soi quảng cáo đối thủ qua Meta Ads Library (bản riêng Hinton): quét theo từ
  khóa hoặc Page ID, xếp hạng ad thắng và đối thủ, phân tích
  hook/offer/format/CTA, soi landing page, tải creative, xuất báo cáo HTML, viết
  hook/kịch bản, theo dõi định kỳ. Dùng khi: soi đối thủ, spy ads, ads library,
  thư viện quảng cáo, tìm ad thắng, competitor ads, quét ads hằng ngày.
---
# Hinton Meta Ads Library (private)

## Thư mục chạy
Luôn chạy từ `~/workspace/hinton-meta-ads-library` (có `package.json` và `tools/ad-library/scrape.js`).
Không clone repo public. Kết quả trong `output/` — dữ liệu nội bộ, không commit, không gửi ra ngoài.
> Ghi chú local-only (chỉ bản cài trên máy Muse này, không đẩy lên GitHub): bản gốc trên GitHub ghi thư mục chạy là `/home/box/shared/hinton-meta-ads-library` (máy bot Grok). Trên máy Muse này đường dẫn đó không tồn tại, nên bản local dùng `~/workspace/hinton-meta-ads-library`. Tools dùng đường dẫn tương đối theo `__dirname` nên chạy đúng ở cả hai nơi; bản sao nguồn tại `~/workspace/hinton-meta-ads-library/` giữ nguyên y như GitHub.

Lần đầu: `cd ~/workspace/hinton-meta-ads-library && npm install` rồi `npm run doctor`.
Lỗi lạ: `npm run doctor`.

Repo private: `buiminhkhang27032023-afk/hinton-meta-ads-library`.

## Bước 0
- Chỉ xem thị trường: làm luôn.
- Muốn góc test / viết ads: hỏi gộp 1 lần (sản phẩm, giá, đối tượng, kênh chốt, điểm mạnh). Không rõ từ khóa: tự nghĩ 2–3 cách gọi phổ biến của ngách.

## Quy trình

### 1. Lấy dữ liệu
```bash
cd ~/workspace/hinton-meta-ads-library
node tools/ad-library/scrape.js --q "khóa học AI" --max 60
node tools/ad-library/scrape.js --page-id 123456789 --status all --max 100
```
`--sort top|new`, `--loose`, `--country VN`, `--status active|inactive|all`, `--media all|image|video`, `--out`, `--headed`.
Quét 2–3 cách gọi cùng ngách rồi gộp file.

### 2. Xếp hạng
```bash
node tools/ad-library/rank.js output/<f1>.json output/<f2>.json --top 15 --match "AI|khóa học"
node tools/ad-library/pages.js output/<f1>.json output/<f2>.json --top 10 --match "AI|khóa học"
```
Điểm ≈ ngày chạy + 2× biến thể. Luôn truyền `--match`. Ngách mới toàn ad vài ngày: phân tích mục Đang test, không gọi là ad thắng.

### 3. Phân tích
Bảng: Hook | Offer | Format | CTA | Mục tiêu (tin nhắn vs web) | days_running / variants.
Tổng hợp pattern, khoảng trống, 3 góc test. Khi đề xuất cho khóa AI Hinton, kết hợp skill chuyển đổi `h-c-ads-ra-chuy-n-i`.
Báo cáo người dùng ngắn tiếng Việt, không đính ảnh trừ khi được hỏi.

### 4. Đào sâu (khi cần)
- LP: `node tools/ad-library/lp.js output/<file>.json --top 10 --match "..."` hoặc `--url`
- Creative: `node tools/ad-library/download.js ...` → `output/creative/`
- Báo cáo HTML: viết `output/phan-tich-*.md` rồi `node tools/ad-library/report.js ... --notes ...`
- Viết hook/kịch bản: học cấu trúc, viết lại theo offer của người dùng — không chép nguyên văn đối thủ.

### 5. Theo dõi định kỳ
Dùng routine Grok Bot (không cron máy). Copy `watchlist.example.json` → `watchlist.json`. Không điền Discord/Telegram webhook trừ khi được yêu cầu rõ. Chạy thử: `node tools/ad-library/watch.js`.

## Lưu ý
- Thư viện không có số chi tiêu; "chạy lâu" chỉ là tín hiệu gián tiếp.
- Link ảnh/video hết hạn nhanh — tải ngay nếu cần giữ.
- 0 ad / bị chặn: `--headed`, giảm `--max`, chờ rồi thử lại.
- Tiết kiệm token: gộp quét, chỉ đọc JSON top cần thiết, không mở browser Ads Manager cho việc này.
