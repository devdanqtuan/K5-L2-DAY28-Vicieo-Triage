# Báo cáo cá nhân · Day 28

- MSSV: 2A202603272
- Họ và tên: Nguyễn Thị Hồng Hạnh
- Mã nhóm và vai trò: `VICIEO40` (Nhóm VICIEO) · P4 · Trưởng báo cáo

## Việc đã thực hiện

- **T4 (`ket-qua/triage.json`):** Phân loại 8 episode (`#25–#32` trong mẫu `VICIEO40`) và phản biện ≥ 5 episode của Đặng Gia Tuấn (`#33–#40`), bảo đảm các ca `miss` đều đối chiếu số điểm LiDAR, góc mất điểm cung góc và kết quả v1.
- **T6 (`report/team/group_report.md`, `ket-qua/decision.md`, `ket-qua/present.pdf`):** Tổng hợp báo cáo một trang gửi đội mô hình, xây dựng bảng quyết định đa đối tượng (`Rework` cho mô hình v2, `Rework` cục bộ cho bộ nhãn, `Hold` cho dữ liệu cảm biến/khoảng đứt) kèm điều kiện định lượng để đổi quyết định, và hoàn thiện bộ 5 slide trình bày `present.pdf`.

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm:** Đối chiếu cặp hộp trên toàn bộ `6816` hộp nhãn xác nhận `v2` mất `245` TP từng khớp ở `v1` (riêng `cls=5` mất `210` TP) và không khôi phục thêm bất kỳ hộp nào (`0` ca `v1 miss → v2 hit`). Đồng thời mẫu `VICIEO40` cho phân bố `26 MDL / 10 SNS / 4 LBL / 0 PRC` do ưu tiên episode cấu trúc và `miss/fp ≥ 3 frame`, nên chỉ dùng để mô tả mẫu v2 chứ không quy phần trăm tuyến tính lên `−3,60 điểm %` recall.
- **Điều đã học:** Một quyết định kỹ thuật có giá trị (`Rework` hay `Hold`) cần tách rõ từng thành phần (mô hình vs nhãn vs cảm biến), nêu rõ giới hạn suy luận của phép lấy mẫu và gắn kèm ngưỡng số liệu cụ thể làm điều kiện chuyển sang `Release`.
