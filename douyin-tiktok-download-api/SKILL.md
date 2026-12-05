---
name: douyin-tiktok-download-api
description: >-
  Dùng mỗi khi người dùng gửi link TikTok, Douyin hoặc Bilibili và muốn tải
  video không watermark, lấy metadata, comment, hoặc tải nhiều video của một
  tài khoản để phân tích hook và kịch bản. Dùng Douyin_TikTok_Download_API
  (Evil0ctal) khi đã có server DTK, dùng yt-dlp kèm tikwm khi chưa có.
---

# Tải video TikTok / Douyin không watermark

Nguồn: `Evil0ctal/Douyin_TikTok_Download_API`, bản 5.1.13, giấy phép Apache-2.0.
Source đã clone tại `~/workspace/tools/douyin-tiktok-download-api/`, tài liệu đầy đủ tại
`~/workspace/tools/douyin-tiktok-download-api/documents/en/` (18 trang, bản tiếng Anh)
và `documents/zh/` (bản tiếng Trung).

Skill này tải video công khai để phân tích, học hỏi hoặc lưu trữ cá nhân. Chỉ tải video
công khai, video của chính người dùng, hoặc video đã được chủ sở hữu cho phép. Không tải
video riêng tư, trả phí, có DRM, không tải hàng loạt để đăng lại, không xóa watermark hay
thông tin tác giả để đăng lại dưới tên khác.

## 1. Trạng thái trên máy này (đã kiểm chứng 25/11/2026)

- Máy này KHÔNG có Docker, RAM trống chỉ khoảng 500 MB, CPU chia sẻ 1.5 core.
- Stack DTK đầy đủ cần Docker Compose v2.24 trở lên, 2 GB RAM cho lõi (4 GB cho an toàn,
  8 GB nếu bật browser), khoảng 15 GB đĩa, gồm Postgres 17 + TimescaleDB, Redis 8, api,
  worker. Máy này không đủ điều kiện chạy stack đó, đừng cố `docker compose up` ở đây.
- Đường tải trực tiếp hôm nay đã kiểm chứng được: `yt-dlp` 2026.11.23 trong venv
  `~/workspace/tools/yt-dlp-venv/bin/yt-dlp`, kèm API tikwm làm fallback. Video test
  `https://www.tiktok.com/@scout2015/video/6718335390845095173` tải về được 1.3 MB,
  file `~/workspace/downloads/tiktok-test/test-worst.mp4`, đã xác minh bằng `ffprobe`.
- Mạng từ máy này tới CDN TikTok chậm (video 1.25 MB mất khoảng 57 giây, tốc độ trung bình
  khoảng 22 KB/s, có lúc timeout rồi tự retry). Lệnh tải có thể mất vài phút với video dài,
  cứ để chạy nền, đừng kết luận là hỏng chỉ vì chậm.

## 2. Tải ngay trên máy này (không cần server DTK)

- Dùng đúng venv đã cài, đừng dùng `pip install yt-dlp` hệ thống (máy này chặn PEP 668,
  cài hệ thống sẽ lỗi `ModuleNotFoundError`).

- Tải 1 video, ưu tiên chất lượng tốt nhất:

```bash
~/workspace/tools/yt-dlp-venv/bin/yt-dlp --no-warnings --no-playlist \
  --extractor-args "tiktok:api_hostname=api22-normal-c-useast2a.tiktokv.com" \
  -f "bestvideo[ext=mp4]+bestaudio[ext=m4a]/best[ext=mp4]/best" \
  -o "~/workspace/downloads/tiktok/%(uploader)s-%(id)s.%(ext)s" "<LINK_TIKTOK>"
```

- Tham số `--extractor-args "tiktok:api_hostname=api22-normal-c-useast2a.tiktokv.com"`
  đã kiểm chứng là cần thiết trên máy này: không có nó, bản 720p timeout 10 lần rồi bỏ.
  Có nó, bản 540p tải được, bản tốt nhất cũng nên thử với tham số này trước.

- Nếu bản tốt nhất vẫn timeout, hạ xuống bản nhẹ để lấy được file trước rồi báo rõ cho
  người dùng biết chất lượng đã hạ:

```bash
~/workspace/tools/yt-dlp-venv/bin/yt-dlp --no-warnings --no-playlist \
  --extractor-args "tiktok:api_hostname=api22-normal-c-useast2a.tiktokv.com" \
  -f "worstvideo+worstaudio/worst" \
  -o "~/workspace/downloads/tiktok/%(id)s.%(ext)s" "<LINK_TIKTOK>"
```

- Lấy metadata không tải file, để xem tiêu đề, tác giả, lượt xem trước khi tải:

```bash
~/workspace/tools/yt-dlp-venv/bin/yt-dlp --dump-json --no-playlist "<LINK_TIKTOK>"
```

- Tải nhiều video của 1 tài khoản (giới hạn số lượng, đừng tải cả kênh không giới hạn):

```bash
~/workspace/tools/yt-dlp-venv/bin/yt-dlp --no-warnings \
  --extractor-args "tiktok:api_hostname=api22-normal-c-useast2a.tiktokv.com" \
  --playlist-end 10 -o "~/workspace/downloads/tiktok/%(id)s.%(ext)s" \
  "https://www.tiktok.com/@<HANDLE>"
```

- Cập nhật yt-dlp trước khi đổ lỗi cho TikTok, vì TikTok đổi chữ ký thường xuyên và
  yt-dlp cũ là nguyên nhân hỏng số 1:

```bash
~/workspace/tools/yt-dlp-venv/bin/pip install -q --upgrade yt-dlp
~/workspace/tools/yt-dlp-venv/bin/yt-dlp --version
```

- Sau mỗi lần tải, kiểm chứng file thật bằng `ffprobe` (độ dài, kích thước, codec), đừng
  chỉ tin dòng `100%` của yt-dlp. Báo cho người dùng: link gốc, đường dẫn file, dung lượng,
  độ dài, chất lượng đã tải được.

- Video đã ghim KHÔNG có trong danh sách `--flat-playlist` của yt-dlp. Kiểm chứng 25/11/2026
  với @nhacua_sausau: yt-dlp liệt kê 327 video, cao nhất 174.100 view, 0 video trên 1 triệu;
  nhưng trang profile thật có 758 video và đúng 3 video trên 1 triệu, cả 3 đều là video ghim.
  Khi người dùng hỏi video top view hoặc video ghim, đừng tin riêng danh sách yt-dlp, phải
  đối chiếu với trang profile trên trình duyệt hoặc API tikwm.

- Với 3 video ghim đó, yt-dlp chỉ trả đúng 1 format là audio MP3 trên mọi api_hostname đã thử,
  dù metadata vẫn đúng (27 triệu view, 60 giây). Đường tikwm mới lấy được link video không
  watermark. Khi yt-dlp chỉ trả audio cho 1 video TikTok, đừng kết luận video đó không có
  hình, chuyển ngay sang tikwm ở mục 3.

## 3. Fallback tikwm (khi yt-dlp không lấy được link)

- API công khai `https://www.tikwm.com/api/?url=<LINK_TIKTOK>` trả JSON, đã kiểm chứng
  trả `code 0` và có `title`, `cover`, `play` (link MP4 không watermark), `music`.
  Giới hạn khoảng 1 request/giây, đừng gọi dồn dập.

```bash
curl -s "https://www.tikwm.com/api/?url=<LINK_TIKTOK>"
```

- Lấy link `play` trong JSON rồi tải bằng `curl -L -o ten-file.mp4 "<LINK_PLAY>"`.
  Gọi API tikwm bằng `curl` kèm User-Agent trình duyệt, đừng dùng urllib mặc định của
  Python vì sẽ bị trả 403. Nếu tikwm cũng lỗi, báo rõ cả 2 đường đều lỗi và dừng lại,
  đừng tự đổi sang tool lạ chưa kiểm chứng.

## 4. Dùng server DTK đầy đủ (khi có máy chạy Docker)

- Đây mới là cách dùng đúng của repo này: 1 lệnh `docker compose up` cho ra REST API,
  MCP server và web console, tự duy trì pool identity, lưu archive vào Postgres.
  Triển khai trên máy có Docker (PC của người dùng hoặc VPS 4 vCPU / 8 GB RAM), không
  triển khai trên máy Muse hiện tại.

- Các bước chuẩn, theo `documents/en/01-quickstart.md`:

```bash
git clone https://github.com/Evil0ctal/Douyin_TikTok_Download_API.git
cd Douyin_TikTok_Download_API
POSTGRES_PASSWORD=$(openssl rand -hex 24)
REDIS_PASSWORD=$(openssl rand -hex 24)
cat > .env <<EOF
DTK_SECRET_KEY=$(openssl rand -base64 48)
POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
REDIS_PASSWORD=${REDIS_PASSWORD}
DTK_DATABASE_URL=postgresql+asyncpg://dtk:${POSTGRES_PASSWORD}@postgres:5432/dtk
DTK_REDIS_URL=redis://:${REDIS_PASSWORD}@redis:6379/0
EOF
docker compose -p dtk -f docker/compose.yml up -d --wait --wait-timeout 300
docker compose -p dtk -f docker/compose.yml logs api
```

- Lấy setup token trong log của `api`, mở `http://127.0.0.1:8000/setup?token=...` để tạo
  tài khoản admin đầu tiên. Token sống 24 giờ, sai 5 lần thì hủy. Không có mật khẩu mặc
  định, không đặt secret yếu, không public cổng 8000 ra internet khi chưa có TLS.

- Không bật profile `browser` trên máy yếu: container browser tốn khoảng 2.57 GB RAM lúc
  nóng và 1.7 GB image. Không có browser thì pool Douyin/TikTok trống, phải import cookie
  thủ công; Bilibili vẫn mint được không cần browser. Muốn tải TikTok tự động thì bật
  `--profile browser` và thêm `DTK_BROWSER_RPC_URL=http://browser-rpc:9000` vào `.env`.

- Tạo API key trong console (API keys, chỉ tick scope cần dùng: `tiktok:read` để đọc,
  `media:write` để tải, `transcription:write` để chuyển giọng nói thành text). Key đầy đủ
  `dtk_...` chỉ hiện 1 lần duy nhất, mất thì phải tạo key mới. Không ghi key vào skill,
  file hay chat.

- Gọi API parse 1 link (mẫu chuẩn, `?wait=25` để server chờ tối đa 25 giây):

```bash
curl -sS -X POST 'http://127.0.0.1:8000/api/v1/parse?wait=25' \
  -H "X-API-Key: ${API_KEY}" -H 'content-type: application/json' \
  -d '{"url":"https://www.tiktok.com/@user/video/123"}'
```

- Nếu trả `202` kèm `task_id` thì poll `GET /api/v1/tasks/<task_id>` cho tới khi xong.
  Lỗi thì đọc `error.code` (ví dụ `IDENTITY_POOL_EXHAUSTED` nghĩa là hết identity, cần
  mint hoặc import cookie), đừng đoán theo message.

- Kiểm tra sức khỏe: `curl http://127.0.0.1:8000/readyz` phải trả 200, console ở
  `http://127.0.0.1:8000/`, lệnh `docker compose -p dtk -f docker/compose.yml exec api dtk diagnose`
  phải PASS hết.

## 5. Dùng qua MCP (AI agent gọi trực tiếp server DTK)

- Endpoint MCP: `http://127.0.0.1:8000/mcp/` (giữ dấu `/` cuối, `/mcp` không có slash sẽ
  redirect 307). Transport streamable-http, xác thực bằng API key qua header
  `Authorization: Bearer dtk_...` hoặc `X-API-Key: dtk_...`. Cookie session của console
  không dùng được ở đây.

- 10 tool: `parse_url`, `get_video`, `get_user`, `list_user_posts`, `list_comments`,
  `get_content_history`, `pool_status`, `download_media`, `transcribe_video`,
  `get_task_result`. Mọi id đều là string, TikTok id vượt quá số nguyên an toàn của JS
  nên đừng parse thành số. Key cần scope tương ứng: tool đọc cần `tiktok:read`,
  `download_media` cần `media:write`, `transcribe_video` cần `transcription:write`.

- MCP không có tool đọc cookie hay identity, agent không lấy được credential của server
  qua MCP. Quản lý identity, proxy, user vẫn làm bằng console hoặc REST.

## 6. Dùng qua CLI `dtk` (cứu hộ, khi console không vào được)

- Trong container: `docker compose -p dtk -f docker/compose.yml exec api dtk <lệnh>`.
  Trên máy dev: `uv sync --all-extras` rồi `uv run dtk --help`. CLI mở thẳng Postgres
  và Redis, bypass API key, scope, rate limit và cache, không có audit trail, chỉ dùng
  khi cần cứu hộ (tạo user, đổi mật khẩu, backup, diagnose), không dùng làm đường tải
  hàng ngày.

## 7. Trình bày kết quả cho người dùng

- Báo đúng 3 thứ: link gốc, file đã tải về ở đâu (đường dẫn đầy đủ), và đã kiểm chứng
  file chạy được hay chưa (độ dài, dung lượng). Nếu chỉ lấy được metadata mà chưa tải
  được file thì nói rõ là chưa tải được, đừng báo là xong.

- Khi tải để phân tích đối thủ: kèm tiêu đề, tác giả, caption, số liệu (view, like,
  comment) nếu lấy được, và gợi ý hook/kịch bản chỉ từ nội dung thật của video đó,
  không bịa số liệu.

- Khi server DTK chưa có: nói thẳng là đang dùng đường yt-dlp tạm trên máy này, và
  muốn dùng đủ tính năng (comment, search, tải hàng loạt, archive) thì cần triển khai
  DTK trên máy có Docker. Đừng hứa là DTK đang chạy khi chưa chạy.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Douyin_TikTok_Download_API](https://github.com/Evil0ctal/Douyin_TikTok_Download_API) for the source, releases, and full documentation. Carry the repo path and version into any install task and verify the checkout is v5 (file `docker/compose.yml` must exist).
- [Demo](https://demo.douyin.wtf) for trying the console without installing anything. Sign in with the prefilled demo account, 30 requests per 10 seconds. Do not build on the demo, it can be reset without notice.

## Alternatives for better results

- Tải 1 video lẻ để xem hoặc phân tích thì yt-dlp ở mục 2 là nhanh nhất, không cần dựng server.
- Soi đối thủ theo tài khoản, hashtag, từ khóa, comment, hoặc cần lưu archive lâu dài thì dùng server DTK ở mục 4.
- Chỉ cần tách audio để chép lời thì tải video về rồi dùng `ffmpeg` hoặc tool `transcribe_video` của DTK, đừng tải lại file audio riêng.
