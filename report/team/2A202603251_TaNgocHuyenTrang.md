# Báo cáo cá nhân · Day 28

- MSSV: 2A202603251
- Họ và tên: Tạ Ngọc Huyền Trang
- Mã nhóm và vai trò: `VICIEO40` (Nhóm VICIEO) · P2 · Trưởng phân loại

## Việc đã thực hiện

- **T4 (`ket-qua/sample40.json`, `ket-qua/triage.json`):** Lấy mẫu cố định đúng một lần bằng mã nhóm `VICIEO40` (40/1009 episode: 16 `id`, 15 `miss`, 5 `size`, 2 `cls`, 1 `yaw`, 1 `fp`), điều phối chia đều 8 episode/người và phản biện chéo vòng tròn.
- **Phân loại & phản biện trực tiếp:** Tự phân loại 8 episode (`#9–#16`) và phản biện ≥ 5 episode của Lâm Hoài Kim Ngân (`#17–#24`); kiểm tra mọi mục đều có mã nguyên nhân hợp lệ và câu bằng chứng chứa số liệu định lượng (số điểm LiDAR, khoảng cách, v1 vs v2, khoảng đứt) trước khi tổng hợp `ket-qua/triage.json`.
- **T5:** Lọc các ca `LBL` rõ ràng kèm số liệu LiDAR (`L1144`, `L1385/1404/1434`, `L1225/1233`, `L1378`, `L1471/1490`) chuyển Đặng Gia Tuấn lập `ket-qua/fixes.csv`.

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm:** Khi kiểm tra các ca `id` phía dự đoán (`side=P`) trong mẫu `VICIEO40`, cùng loại `id` nhưng có hai nguyên nhân hoàn toàn khác nhau: `03-id-P20032-7` và `01-id-P20260-56` là **LBL** (nhãn trùng/chồng lấn tại cùng xe `1040` điểm và `107` điểm), trong khi `03-id-P20230-47`, `02-id-P20042-6`, `04-id-P20225-39` là **MDL** (tracker v2 nhảy nhầm sang xe khác cách tới `6,7 m`, còn v1 giữ tách biệt).
- **Điều đã học:** Không bao giờ được gán nguyên nhân hàng loạt theo loại episode (`id`, `miss`, `size`) mà phải kiểm tra số liệu cụ thể của từng ca và so đối chứng với v1. Đồng thời việc chốt mã nhóm và lấy mẫu cố định đúng một lần giúp cả nhóm làm việc trên cùng một tập đối chứng nhất quán.
