# CVScreen

CVScreen là ứng dụng web hỗ trợ sàng lọc hồ sơ ứng viên theo mô tả công việc (JD). Ứng dụng dùng Django 5, Django REST Framework và giao diện Django Templates. Dịch vụ AI bên ngoài xử lý CV, JD và tính điểm đối sánh. CVScreen lưu các phiên đối sánh và kết quả vào SQLite hoặc PostgreSQL để xem lại.

## Luồng sử dụng

1. Mở `/overview/` để tải CV và JD, chọn hồ sơ và chạy đối sánh. Mở `/jd-editor/` để soạn JD và tạo nội dung từ yêu cầu bằng AI.
2. Mở `/resume/` để xem các phiên và kết quả sàng lọc.
3. Mở `/detailed-profile/` để xem thông tin ứng viên, kỹ năng và điểm đối sánh. Đường dẫn `/detailed-profile/<result_id>/` mở một kết quả cụ thể.

## Chạy trên máy bằng SQLite

Dùng Python 3.11 như trong Dockerfile. Chạy các lệnh sau từ thư mục gốc của repo bằng PowerShell.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
Copy-Item .env_example .env
```

Chỉnh `.env` theo mẫu dưới đây. Thay `DJANGO_SECRET_KEY` bằng khóa riêng và đặt `AI_URL` thành địa chỉ gốc của dịch vụ AI đang chạy, bỏ dấu `/` cuối địa chỉ. `TINYMCE_API_KEY` là khóa Tiny Cloud dùng để tải trình soạn thảo JD.

```dotenv
DJANGO_DEBUG=on
DJANGO_ADMIN=off
DJANGO_SECRET_KEY=replace-with-a-local-secret-key
SQLITE_URL=sqlite:///db.sqlite3
ACCEPT_RESUME_FILE_TYPE_UPLOAD='.txt, .pdf, .doc, .docx'
AI_URL=http://localhost:8000
TINYMCE_API_KEY=your-tiny-cloud-api-key
```

```powershell
.\.venv\Scripts\python.exe manage.py check
.\.venv\Scripts\python.exe manage.py migrate
.\.venv\Scripts\python.exe manage.py runserver 8080
```

Mở `http://localhost:8080/overview/`. Nếu dùng PostgreSQL ngoài Docker, cấu hình `DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` và `DB_PORT` (mặc định `5432`). Django chọn PostgreSQL khi có `DB_HOST` và dùng `SQLITE_URL` trong các trường hợp còn lại.

## Chạy bằng Docker Compose

Giữ file `.env` ở thư mục gốc. Compose khởi động Django và PostgreSQL, đồng thời đặt `AI_URL=http://cv_ai:8000` cho container web. Để dùng cấu hình này, chạy dịch vụ AI riêng trên mạng `cv_network` với tên hoặc bí danh `cv_ai`.

```powershell
docker network create cv_network
docker compose -f docker/dev/docker-compose.yml up -d --build
docker compose -f docker/dev/docker-compose.yml exec cv_web python manage.py migrate
```

Bỏ qua lệnh tạo mạng nếu `cv_network` đã tồn tại. Giao diện ở `http://localhost:8080/overview/`. PostgreSQL dùng cổng `5433` từ máy host.

## API chính

| Phương thức và đường dẫn | Chức năng |
| --- | --- |
| `GET /api/resumes/`, `GET /api/jobdescriptions/` | Lấy danh sách CV và JD từ dịch vụ AI. |
| `POST /api/resumes/upload/`, `POST /api/jobdescriptions/upload/` | Tải tệp qua trường `file` trong `multipart/form-data`. |
| `DELETE /api/resumes/<id>/delete/`, `DELETE /api/jobdescriptions/<id>/delete/` | Xóa CV hoặc JD trên dịch vụ AI. |
| `POST /api/process-with-ai/` | Chuyển yêu cầu đối sánh có `job_description_id` đến dịch vụ AI và lưu kết quả. |
| `POST /api/generate-jd-from-llm/` | Tạo nội dung JD từ trường `prompt_content`. |
| `GET /api/resumes-new/`, `GET /api/all-match-results/` | Đọc các phiên sàng lọc và kết quả đã lưu. |

## Cấu trúc repo

| Thư mục | Nội dung |
| --- | --- |
| `config/` | Cấu hình Django, định tuyến giao diện và API. |
| `apps/overview/` | Tổng quan, trình soạn thảo JD, tích hợp AI và mô hình dữ liệu đối sánh. |
| `apps/resume/` | Màn hình sàng lọc và API quản lý kết quả đã lưu. |
| `apps/detailed_profile/` | Màn hình chi tiết ứng viên và API đọc kết quả đối sánh. |
| `apps/templates/`, `apps/static/` | Giao diện HTML, JavaScript, CSS và tài nguyên tĩnh. |
| `docker/dev/` | Dockerfile và cấu hình Compose cho môi trường phát triển. |
