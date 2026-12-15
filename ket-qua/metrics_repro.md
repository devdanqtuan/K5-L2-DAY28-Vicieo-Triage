# Tái lập số liệu — Nhóm VICIEO (Phụ trách chính: Lâm Hoài Kim Ngân · P1)

Lệnh đã chạy (dán nguyên văn):

```
py -3 -m evalkit --metrics all --v1
py -3 -m evalkit --metrics all
py -3 -m evalkit --metrics all --v1 --iou 0.5
py -3 -m evalkit --metrics all --iou 0.5
py -3 -m evalkit --metrics all --v1 --consecutive-idsw
py -3 -m evalkit --metrics all --consecutive-idsw
```

## Gộp 5 sequence (giao thức chuẩn: BEV IoU ≥ 0,3)

| Chỉ số | Bản | Đội mô hình công bố | Nhóm đo | Chênh lệch | Tử số / mẫu số | Giải thích chênh lệch |
| --- | --- | --- | --- | --- | --- | --- |
| Recall | v1 | 83,4% | 83,4% (83,38%) | 0,0 điểm % | 5683 / 6816 | Khớp hoàn toàn khi cộng tử số và mẫu số 5 sequence rồi chia |
| Recall | v2 | 79,8% | 79,8% (79,78%) | 0,0 điểm % | 5438 / 6816 | Khớp hoàn toàn; v2 giảm **−3,6 điểm %** (−245 TP trên cùng 6816 hộp nhãn) |
| Precision | v1 | 96,8% | 96,8% (96,83%) | 0,0 điểm % | 5683 / 5869 | Khớp hoàn toàn |
| Precision | v2 | 95,9% | 95,9% (95,86%) | 0,0 điểm % | 5438 / 5673 | Khớp hoàn toàn; v2 giảm −1,0 điểm % (−0,97 điểm %) |
| IDSW | v1 | 49 | 49 | 0 | Đếm sự kiện (49 lần) | Đếm lần `pred_id` của lần khớp khác `pred_id` lần khớp gần nhất trước đó trên cùng track nhãn |
| IDSW | v2 | 94 | 94 | 0 | Đếm sự kiện (94 lần) | Tăng **+45 lần (+91,8%)** so với v1 |
| Frag | v1 | 207 | 207 | 0 | Đếm sự kiện (207 đoạn ngắt) | Tổng `(số đoạn khớp liên tiếp − 1)` trên các track nhãn có ít nhất 1 lần khớp |
| Frag | v2 | 225 | 225 | 0 | Đếm sự kiện (225 đoạn ngắt) | Tăng **+18 đoạn (+8,7%)** so với v1 |

Recall = TP / số hộp nhãn. Precision = TP / số hộp dự đoán. IDSW và Frag là số đếm sự kiện trên 5 sequence.

## Theo sequence (v1)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sequence_01 | 1662 | 1450 | 1431 | 86,1% | 98,7% | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91,5% | 100,0% | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75,2% | 86,4% | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78,1% | 98,7% | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85,8% | 98,8% | 9 | 41 |
| **Gộp** | **6816** | **5869** | **5683** | **83,4%** | **96,8%** | **49** | **207** |

## Theo sequence (v2)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sequence_01 | 1662 | 1378 | 1350 | 81,2% | 98,0% | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86,3% | 98,9% | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71,4% | 85,1% | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75,3% | 97,5% | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84,2% | 98,1% | 16 | 43 |
| **Gộp** | **6816** | **5673** | **5438** | **79,8%** | **95,9%** | **94** | **225** |

## Thử nghiệm độ nhạy giao thức (đổi từng yếu tố)

| Phép thử | Bản | Recall (TP/GT) | Precision (TP/Pred) | IDSW | Frag | Nhận xét |
| --- | --- | --- | --- | ---: | ---: | --- |
| `--iou 0.5` | v1 | 82,1% (5598/6816) | 95,4% (5598/5869) | 48 | 221 | Khi tăng ngưỡng IoU lên 0,5, cả hai bản giảm ~1,2–1,3 điểm % |
| `--iou 0.5` | v2 | 78,6% (5359/6816) | 94,5% (5359/5673) | 92 | 233 | Chênh lệch recall v1→v2 vẫn là **−3,5 điểm %** (kết luận không nhạy với ngưỡng IoU) |
| `--consecutive-idsw` | v1 | 83,4% (5683/6816) | 96,8% (5683/5869) | 27 | 207 | Chỉ đếm IDSW khi khớp ở frame liền kề: giảm từ 49 xuống 27 |
| `--consecutive-idsw` | v2 | 79,8% (5438/6816) | 95,9% (5438/5673) | 51 | 225 | Giảm từ 94 xuống 51 → **43/94 (45,7%)** ca IDSW của v2 xảy ra sau khi bị mất dấu ≥ 1 frame |

## Giao thức đã kiểm

- Ngưỡng IoU: **BEV IoU ≥ 0,3** (bỏ qua `z` và `h`).
- Cách khớp: **Tham lam theo IoU giảm dần** trên từng frame (cặp IoU cao nhận trước).
- Có xét class không: **Không xét class** khi khớp (`class_agnostic: true`).
- Cách gộp sequence: **Cộng tổng tử số và mẫu số** trên 5 sequence rồi chia (nếu tính trung bình cộng 5 sequence không trọng số sẽ ra 83,3% và 79,7%, hơi lệch so với cách gộp chuẩn).
- So với số công bố: **Khớp 100%** ở mọi chỉ số gộp và từng sequence trong `model_report.json`. Đáng chú ý nhất: mức tụt recall mạnh nhất xảy ra ở `sequence_02` (−5,2 điểm %) và `sequence_01` (−4,9 điểm %), đồng thời IDSW tăng gần gấp đôi (49 → 94).
