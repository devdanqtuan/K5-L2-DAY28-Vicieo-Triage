# Báo cáo cá nhân · Day 28

- MSSV: 2A202603275
- Họ và tên: Hoàng Minh Hải
- Mã nhóm và vai trò: `VICIEO40` (Nhóm VICIEO) · P5 · Điều phối

## Việc đã thực hiện

- **T1 (`TEAM.md`):** Chốt tên nhóm `VICIEO`, mã nhóm `VICIEO40`, phân vai P1–P5 và kiểm tra môi trường Python + gói dữ liệu cục bộ bằng `check_setup.py` và `pytest`.
- **T4 (`ket-qua/triage.json`):** Phân loại 8 episode (`#1–#8` trong mẫu `VICIEO40`) và phản biện ≥ 5 episode của Tạ Ngọc Huyền Trang (`#9–#16`).
- **T5 & T6 (Kiểm soát mốc nộp & bảo mật dữ liệu):** Rà soát tính hợp lệ của 29 dòng trong `ket-qua/fixes.csv`, kiểm tra danh sách tệp trong `.gitignore` để không lộ dữ liệu thô VinFast hay ảnh chụp BEV lên Git/slide, chuẩn bị quy trình đối chiếu `git diff --cached --name-only` cho hai tag `fixes-d28` và `nop-d28`.

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm:** Khi rà soát `check_setup.py` và bộ kiểm thử `pytest -q tests` (`9 passed`), toàn bộ giao thức BEV IoU ≥ 0,3 và hàm lấy mẫu xác định FNV-1a trên `VICIEO40` cho kết quả trùng khớp hoàn toàn giữa CLI (`evalkit`) và giao diện `error_triage.html`. Kiểm tra logic áp dụng tuần tự của `fixes.csv` xác nhận 29/29 thao tác hợp lệ và không vượt giới hạn 30 dòng.
- **Điều đã học:** Với bài lab có mốc nộp cứng (chấm `fixes.csv` một lần tại tag `fixes-d28`), việc kiểm tra tuần tự thay đổi track ID sau `split`/`merge` và kiểm tra danh sách tệp stage trước khi commit là bước chốt chặn bắt buộc để tránh sai sót không thể sửa lại.
