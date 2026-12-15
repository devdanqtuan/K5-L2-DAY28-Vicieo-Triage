# Cắt lát — Nhóm VICIEO (Phụ trách chính: Lâm Hoài Kim Ngân · P1)

Mỗi ô recall ghi cả tỉ lệ và tử số / mẫu số (`a/b`), dùng cùng tập hộp nhãn làm mẫu số cho cả v1 và v2 (BEV IoU ≥ 0,3). Một hộp nhãn được tính vào tử số khi `lab_match >= 0`. Dữ liệu LiDAR lấy từ `support.csv` với dòng `src=label`.

## Bảng cắt lát tổng hợp (5 sequence gộp)

| Nhóm lát | Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Chênh lệch (v2 − v1) | Nhận xét |
| --- | --- | --- | --- | --- | ---: | --- |
| Khoảng cách | 0–10 m | `hypot(x, y) < 10 m` | 92,3% (492/533) | 91,2% (486/533) | −1,1 điểm % | Cả hai bản đều cao trên vùng gần |
| Khoảng cách | 10–25 m | `10 ≤ hypot(x, y) < 25 m` | 87,7% (1594/1818) | 79,8% (1451/1818) | **−7,9 điểm %** | **Giảm mạnh nhất theo khoảng cách** (−143 TP), kéo phần lớn mức tụt gộp |
| Khoảng cách | 25–40 m | `25 ≤ hypot(x, y) < 40 m` | 83,7% (1684/2013) | 79,3% (1596/2013) | −4,4 điểm % | Giảm vừa (−88 TP) |
| Khoảng cách | ≥ 40 m | `hypot(x, y) ≥ 40 m` | 78,0% (1913/2452) | 77,7% (1905/2452) | −0,3 điểm % | Gần như không đổi giữa v1 và v2 (−8 TP) |
| Class | Class 1 | `cls == 1` | 82,8% (3808/4597) | 82,4% (3787/4597) | −0,5 điểm % | Ổn định (−21 TP) |
| Class | Class 2 | `cls == 2` | 91,0% (202/222) | 91,0% (202/222) | 0,0 điểm % | Không đổi |
| Class | Class 3 | `cls == 3` | 80,6% (125/155) | 80,6% (125/155) | 0,0 điểm % | Không đổi |
| Class | Class 4 | `cls == 4` | 83,9% (1107/1320) | 82,8% (1093/1320) | −1,1 điểm % | Giảm nhẹ (−14 TP) |
| Class | **Class 5** | `cls == 5` | **84,5% (441/522)** | **44,3% (231/522)** | **−40,2 điểm %** | **Lát kéo chênh lệch chính: mất 210/245 TP toàn bộ v2 (85,7%)** |
| Điểm LiDAR | **< 8 điểm** | `n_points < 8` (`src=label`) | **8,2% (73/888)** | **8,0% (71/888)** | −0,2 điểm % | Cả hai bản đều cực thấp (riêng `0 điểm`: v1 7,1% [46/649], v2 6,9% [45/649]) |
| Điểm LiDAR | 8–20 điểm | `8 ≤ n_points ≤ 20` | 93,5% (1072/1146) | 91,3% (1046/1146) | −2,3 điểm % | Recall rất cao ở v1; v2 giảm nhẹ |
| Điểm LiDAR | 21–50 điểm | `21 ≤ n_points ≤ 50` | 91,6% (1317/1438) | 85,0% (1222/1438) | −6,6 điểm % | Giảm đáng kể dù đủ điểm LiDAR |
| Điểm LiDAR | > 50 điểm | `n_points > 50` | 96,3% (3221/3344) | 92,7% (3099/3344) | −3,6 điểm % | Vẫn mất 122 TP dù mật độ điểm dày |
| Thời gian | Gần khoảng đứt | Trong ±1 frame quanh `gaps` | 89,9% (968/1077) | 85,7% (923/1077) | −4,2 điểm % | Giảm tương đương/nhỉnh hơn vùng không gần đứt |
| Thời gian | Ngoài khoảng đứt | Cách `gaps` > 1 frame | 82,2% (4715/5739) | 78,7% (4515/5739) | −3,5 điểm % | — |
| Thời gian | Đầu (frame 0–19) | `frame < 20` | 88,0% (2427/2758) | 83,8% (2310/2758) | −4,2 điểm % | Mất nhiều TP nhất ở đoạn đầu |
| Thời gian | Giữa (frame 20–39) | `20 ≤ frame < 40` | 83,2% (1808/2174) | 79,2% (1722/2174) | −4,0 điểm % | Chứa các cụm bùng lỗi theo frame |
| Thời gian | Cuối (frame 40–59) | `frame ≥ 40` | 76,9% (1448/1884) | 74,6% (1406/1884) | −2,2 điểm % | Recall thấp nhất ở cả hai bản nhưng chênh lệch hẹp lại |
| Lát chéo | `cls != 5` | Tất cả hộp nhãn trừ class 5 | 83,3% (5242/6294) | 82,7% (5207/6294) | **−0,6 điểm %** | Nếu loại class 5, v2 gần như tương đương v1 |
| Lát chéo | `cls == 5` & `n_points ≥ 8` | Class 5 đủ điểm LiDAR | **94,5% (433/458)** | **49,1% (225/458)** | **−45,4 điểm %** | Rớt gần một nửa dù hộp có đủ ≥ 8 điểm (10–25 m chỉ còn 19,4% [34/175]) |

*Lưu ý mẫu số:* Không có lát nào trong bảng trên có mẫu số dưới 30 (nhỏ nhất là `cls == 3` với 155 hộp). Nếu cắt lát kết hợp hẹp hơn nữa (ví dụ theo từng sequence × class 3) mới có nguy cơ mẫu < 30.

## Lát nào suy giảm nhiều nhất từ v1 sang v2?

- **Class 5** suy giảm lớn nhất: từ **84,5% (441/522)** xuống **44,3% (231/522)** (**−40,2 điểm %**, mất 210 TP), chiếm **85,7%** tổng số TP bị mất của cả 5 sequence (210/245).
- Khi giữ `cls != 5`, recall gần như không đổi (**83,3% → 82,7%**, chỉ −0,6 điểm %). Đặc biệt ở lát **Class 5 + đủ điểm (`n_points ≥ 8`)**, recall v2 rơi từ **94,5% (433/458)** xuống **49,1% (225/458)**, và ở **Class 5 vùng 10–25 m** rơi từ **92,0% (161/175)** xuống **19,4% (34/175)**. Điều này thay đổi hoàn toàn bức tranh chung: mức tụt −3,6 điểm % không rải đều toàn bộ mô hình mà **tập trung cục bộ rất nặng vào Class 5 ở vùng trung–gần có đủ điểm LiDAR**.

## Lát nào có recall thấp ở cả hai bản (khả năng không phải do mô hình v2)?

- **Hộp nhãn có `< 8 điểm LiDAR`** có recall cực thấp ở cả hai bản: **8,2% (73/888)** ở v1 và **8,0% (71/888)** ở v2. Trong đó riêng nhóm **`0 điểm LiDAR`** có tới 649 hộp nhưng recall chỉ đạt **7,1% (46/649)** ở v1 và **6,9% (45/649)** ở v2. Đây là vấn đề nền tảng của cảm biến (vật quá xa/bị che) hoặc nhãn dư/lệch, không phải lỗi hồi quy của v2.

## Phân tích theo thời gian và khoảng đứt dữ liệu

- Vị trí các khoảng đứt `gaps` (từ `ego.json`): `sequence_01`: không có; `sequence_02`: `[28, 49, 52]`; `sequence_03`: `[5, 21]`; `sequence_04`: `[4, 7]`; `sequence_05`: `[3, 20, 26, 29, 36]`.
- **Dồn lỗi quanh khoảng đứt:** Tại `sequence_03`, ngay sau khoảng đứt frame 21 có cụm bùng phát lỗi đồng loạt trên nhiều track ở các frame 22–25 (đạt **67 sự kiện episode tại frame 22** và **52 tại frame 23**; có tới **95/249 episode** của v2 nằm gần `gaps`). Tại `sequence_05` (5 khoảng đứt), **69/214 episode** nằm gần `gaps` và **9/23 episode đổi ID (`id`)** của v2 xảy ra sát `gaps` (tăng từ 4/12 ở v1).
- **Bùng lỗi ngoài khoảng đứt:** Tại `sequence_04`, frame 21–24 có cụm 28–40 sự kiện lỗi/frame (frame 23 có 31/55 nhãn bị miss ở v2 và 27/55 ở v1) dù các `gaps` nằm ở frame 4, 7 — cho thấy có hiện tượng che khuất diện rộng hoặc cụm lỗi chung dữ liệu/cảm biến ở đoạn giữa sequence này.
