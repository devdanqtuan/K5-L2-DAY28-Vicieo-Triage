# Báo cáo cá nhân · Day 28

- MSSV: 2A202603305
- Họ và tên: Lâm Hoài Kim Ngân
- Mã nhóm và vai trò: `VICIEO40` (Nhóm VICIEO) · P1 · Trưởng đánh giá

## Việc đã thực hiện

- **T2 (`ket-qua/metrics_repro.md`):** Chạy `evalkit --metrics all` cho cả `v1` và `v2` tại BEV IoU ≥ 0,3; kiểm chứng độ nhạy với `--iou 0.5` và `--consecutive-idsw`; đối chiếu khớp 100% với báo cáo đội mô hình (`83,4% → 79,8%`, IDSW `49 → 94`, Frag `207 → 225`).
- **T3 (`ket-qua/slices.md`):** Cắt lát recall theo khoảng cách, class 1–5, mật độ điểm LiDAR (`support.csv`, `src=label`) và thời gian/khoảng đứt (`gaps`) với cùng mẫu số `6816` hộp nhãn.
- **T4 (`ket-qua/triage.json`):** Phân loại 8 episode (`#17–#24` trong mẫu `VICIEO40`) và phản biện ≥ 5 episode của Nguyễn Thị Hồng Hạnh (`#25–#32`).
- **T6 (`report/team/group_report.md`):** Tính recall có trọng số an toàn VRU (`w=2` cho class 4–5, `w=1` cho class 1–3) và cung cấp bảng tử/mẫu cho slide 2–3 (`ket-qua/present.pdf`).

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm:** Khi kiểm tra lại lát theo từng class trên cùng 6816 hộp nhãn, chỉ riêng **Class 5** sụt từ `84,5% (441/522)` xuống `44,3% (231/522)` (**−40,2 điểm %**, chiếm 210/245 TP bị mất), trong khi các class còn lại (`cls != 5`) chỉ giảm `−0,6 điểm %` (`83,3% → 82,7%`). Khi gắn trọng số 2 cho VRU (class 4–5), recall tụt **−5,42 điểm %** (`83,52% → 78,10%`), nặng hơn 1,5 lần so với recall thường (`−3,60 điểm %`).
- **Điều đã học:** Một chỉ số tổng hợp duy nhất (`−3,6 điểm %`) dễ che giấu điểm sụp đổ cục bộ theo class và đặc biệt là các lỗi nền của cảm biến (`< 8` điểm LiDAR chỉ đạt `8,2% / 8,0%` ở cả v1 và v2). Luôn phải giữ cùng tử số/mẫu số và đối chiếu nhiều lát cắt trước khi kết luận mô hình.
