# Báo cáo cá nhân · Day 28

- MSSV: 2A202603067
- Họ và tên: Đặng Gia Tuấn
- Mã nhóm và vai trò: `VICIEO40` (Nhóm VICIEO) · P3 · Trưởng sửa nhãn

## Việc đã thực hiện

- **T4 (`ket-qua/triage.json`):** Phân loại 8 episode (`#33–#40` trong mẫu `VICIEO40`) và phản biện ≥ 5 episode của Hoàng Minh Hải (`#1–#8`); bóc tách các ca thiếu điểm do cảm biến/che khuất (`SNS`: `L1326`, `L1412`, `L1432`, `L1302`) khỏi các ca thiếu do hồi quy `cls=5` của v2 (`MDL`: `L1259`, `L1104`, `L1292`, `L1237`).
- **T5 (`ket-qua/fixes.csv`):** Lập, kiểm tra thứ tự và xuất **29/30 thao tác** sửa nhãn có bằng chứng LiDAR/hình học (6 `delete_label` cho nhãn trùng, 9 `split/merge/set_class` cho track tách/nhảy, 14 `set_yaw` bằng radian cho các đoạn lật hướng 180° ngược chiều chạy).
- **T6 (`report/team/group_report.md`):** Cung cấp phần căn cứ sửa nhãn và khuyến nghị rà bổ sung ngoài 30 thao tác.

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm:** Khi kiểm tra 5 ca `size` của `cls=3` (`L1140`, `L1172`, `L1415`, `L1115`, `L1110`), cụm điểm LiDAR BEV thực tế dài `11,26–12,29 m` khớp với nhãn gốc và v1 (`11,8–12,8 m`), trong khi v2 co chiều dài xuống hệ số đúng `1,61×` (`6,0–7,9 m`). Nếu sửa nhãn cho khớp v2 thì sẽ phá hỏng dữ liệu chuẩn; do đó nhóm giữ nguyên toàn bộ kích thước `cls=3`, chỉ sửa các lỗi nhãn thật sự (`L1378` lật yaw 180° khi chạy `14,1 m/s`, `L1225/1233` tách track, `L1144` trùng `0,03 m`, `L1471/1490` nhảy track & sai class).
- **Điều đã học:** Sửa nhãn phải dựa trên cụm điểm LiDAR, quỹ đạo chuyển động và tính nhất quán vật lý, tuyệt đối không sửa để "chiều" dự đoán mô hình. Với thao tác `split` trong `fixes.csv`, phải kiểm tra kỹ ID sinh mới theo đúng thứ tự dòng (`30003`, `30011`) trước khi gắn `set_class` hoặc `merge` ở các dòng kế tiếp.
