# Báo cáo gửi đội mô hình — Nhóm VICIEO

*Một trang. Chỉ ghi số tổng hợp và mã kết quả theo quy định; không dán ảnh hay dữ liệu thô VinFast.*
**Thành viên đóng góp:** Lâm Hoài Kim Ngân (`2A202603305`, P1 · T2–T3 & recall trọng số), Tạ Ngọc Huyền Trang (`2A202603251`, P2 · T4 mẫu 40 & gộp `triage.json`), Đặng Gia Tuấn (`2A202603067`, P3 · T5 `fixes.csv`), Nguyễn Thị Hồng Hạnh (`2A202603272`, P4 · T6 báo cáo, quyết định & slide), Hoàng Minh Hải (`2A202603275`, P5 · Điều phối & Git tag).

## Kết luận ngắn (2 câu)

Báo cáo tái lập **khớp 100%** chỉ số đội mô hình công bố (recall gộp giảm **−3,60 điểm %** từ 83,4% xuống 79,8%, IDSW tăng từ **49 lên 94**), nhưng **không ủng hộ phát hành v2** vì 85,7% mức tụt TP (210/245 hộp) dồn vào **Class 5 (người đi bộ: 84,5% → 44,3%)** và v2 không khôi phục thêm bất kỳ hộp nào so với v1 (0 ca `v1 miss → v2 hit`). Ngoài ra, v2 co chiều dài **Class 3** hệ số `1,61×` trên 5/5 ca `size` đã rà và làm recall có trọng số an toàn VRU giảm **−5,42 điểm %**.

## Suy giảm recall và phân loại nguyên nhân

Recall gộp (BEV IoU ≥ 0,3, tham lam, không xét class): **v1 = 83,4% (5683/6816)**, **v2 = 79,8% (5438/6816)**, chênh lệch **−3,60 điểm % (−245 TP)**. Phân tích cặp hộp trên toàn bộ 6816 hộp nhãn cho thấy `v2` mất 245 TP từng khớp ở `v1` (210 `cls=5`, 21 `cls=1`, 14 `cls=4`) và thêm 0 TP mới.

| Nguyên nhân | Số episode trong mẫu v2 (`VICIEO40`) | Tỉ lệ trong mẫu | Số đã phân loại dùng làm mẫu số |
| --- | ---: | ---: | ---: |
| **MDL** (Mô hình) | 26 | 65,0% | 40 |
| **SNS** (Cảm biến / mất điểm cung góc) | 10 | 25,0% | 40 |
| **LBL** (Nhãn) | 4 | 10,0% | 40 |
| **PRC** (Quy trình / khoảng đứt) | 0 | 0,0% | 40 |

*Giới hạn quy phần chênh lệch:* Mẫu `VICIEO40` ưu tiên tối đa 24 episode cấu trúc (`id/cls/yaw/size`) rồi 16 episode `miss/fp ≥ 3 frame` trên 1009 episode v2, nên tỉ lệ 26/10/4/0 **chỉ mô tả mẫu v2 ưu tiên lỗi** và không dùng để chia tuyến tính mức −3,60 điểm % recall (do `id/size/cls/yaw` đã khớp TP còn `PRC` sau `gap=21` ở `sequence_03` chủ yếu là cụm 1–2 frame). Tuy nhiên, đối chiếu trực tiếp từng hộp v1–v2 xác nhận phần suy giảm recall từ v1 sang v2 do **MDL** áp đảo (riêng `cls=5` chiếm 210/245 hộp mất), còn **SNS** (8,2% → 8,0% ở `< 8` điểm) và **LBL** là nhiễu nền tác động lên cả hai phiên bản.

## Căn cứ sửa nhãn (`ket-qua/fixes.csv` — 29/30 thao tác)

Tất cả thao tác chỉ dựa trên cụm điểm LiDAR, quỹ đạo chuyển động và kiểm tra trùng/tách nhãn (tuyệt đối không sửa theo dự đoán v2):
- **Xóa nhãn trùng (5 thao tác — dòng 1, 4, 6, 13, 17, 18 = 6 dòng `delete_label`):** `sequence_03` `L1144` f=7 (trùng `L1112`, lệch 0,03 m, 1040 điểm); `sequence_01` `L1385` f=48–55 và `L1434` f=56–59 (trùng `L1404`, 152–162 điểm); `sequence_05` `L1490` f=39–40 (trùng đoạn tách của `L1471`, 439 điểm) và `L1459` f=33 (trùng `L1447`, 62 điểm); `sequence_03` `L1198` f=19 (trùng `L1221`, lệch 0,00 m, 256 điểm).
- **Tách/gộp track & sửa class theo hình học (8 thao tác — dòng 2, 3, 5, 11, 12, 14–16, 19 = 9 dòng `split/merge/set_class`):** `merge` `L1225+L1233` (`sequence_01`, xe chạy ~30 m/frame, 96–615 điểm); `split` `L1385` f=56 và `merge` vào `L1404`; `split` `L1471` f=39 (ID mới `30011`) + `set_class=2` (xe van cao 2,3 m, 387–9085 điểm); `merge` xe đỗ `L1391+1412+1432+1454` (`sequence_01`); `merge` `L1221+1198` (`sequence_03`).
- **Sửa hướng lật 180° (`+π` rad) theo hướng chuyển động (14 thao tác — dòng 7–10, 20–29 `set_yaw`):** `sequence_04` `L1378` f=45–48 (chạy 14,1 m/s hướng +86..+99°, 45–1177 điểm, f=49 đúng +97,9°); `sequence_01` `L1244` f=23–27 (chạy +91..+93°, hai đầu f=22/28 đúng +91°, 90–817 điểm) và `L1121` f=0–4 (chạy 3,3–6,6 m/s hướng +88..+91°, 109–643 điểm).
- *Khuyến nghị ngoài 30 thao tác:* Rà lại các track lật hướng 1 frame và chuỗi nhãn lệch tâm ~0,35 m (`L1449`) trong CVAT; kết quả khôi phục cụ thể sẽ cập nhật khi coach trả điểm chấm `fixes-d28`.

## Phát hiện và ưu tiên xử lý

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | **MDL · Bỏ sót Class 5** | Recall `cls=5` tụt **84,5% → 44,3%** (−210/522 hộp; vùng 10–25 m tụt 92,0% → 19,4% dù có 25–171 điểm) | Kiểm tra lại đầu ra/ngưỡng tin cậy và hàm mất mát của `cls=5` trên v2 trước khi huấn luyện lại | **P0** |
| 2 | **MDL · Co kích thước Class 3 & tăng IDSW** | 5/5 ca `size` (`cls=3`) bị co chiều dài **1,61×** so với cụm LiDAR 11,3–12,3 m; IDSW tăng **49 → 94** (27→51 nếu liền kề) | Sửa hồi quy kích thước `cls=3` và tham số liên kết track khi bị mất dấu 1–2 frame | **P0** |
| 3 | **SNS / PRC · Mất điểm cung góc & bùng lỗi sau đứt** | `< 8` điểm recall chỉ **8,2% / 8,0%** (888 hộp); mất điểm cung góc ở `seq_01/03/04`; `seq_03` bùng **67 sự kiện** ngay sau `gap=21` | Kiểm tra che khuất/đồng bộ cảm biến theo cung góc và xử lý bù ego qua `gaps` | **P1** |
| 4 | **LBL · Trùng nhãn, tách track, lật yaw 180°** | 4/40 mẫu triage là LBL; 29 thao tác sửa trong `fixes.csv` và nhiều ca lật 1 frame toàn tập | Thêm kiểm tra tự động (trùng IoU > 0,7, nhảy yaw > 135° khi chạy > 2,5 m/s) trước khi đóng job CVAT | **P1** |

## Recall có trọng số theo class

Chọn trọng số **2 cho Class 4 (xe máy) và Class 5 (người đi bộ)** nhằm phản ánh rủi ro an toàn cao hơn đối với nhóm tham gia giao thông dễ tổn thương (VRU), và **1 cho Class 1–3** (ô tô, van, xe tải/buýt), áp dụng cùng giao thức BEV IoU ≥ 0,3 cho cả hai bản:

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số | Recall thường |
| --- | ---: | ---: | ---: | ---: |
| **v1** | 7231 | 8658 | **83,52%** | 83,38% |
| **v2** | 6762 | 8658 | **78,10%** | 79,78% |
| **Chênh lệch (v2 − v1)** | **−469** | — | **−5,42 điểm %** | **−3,60 điểm %** |

Khi gắn trọng số an toàn cho VRU, mức suy giảm của v2 nghiêm trọng hơn gấp **1,5 lần** (−5,42 điểm % so với −3,60 điểm %). Báo cáo tách riêng **IDSW**: v1 = **49 lần** (27 liền kề), v2 = **94 lần** (51 liền kề), tức tăng **+91,8%**.

## Quyết định: **Rework** (v2 không đạt phát hành) — điều kiện: xem `ket-qua/decision.md`
