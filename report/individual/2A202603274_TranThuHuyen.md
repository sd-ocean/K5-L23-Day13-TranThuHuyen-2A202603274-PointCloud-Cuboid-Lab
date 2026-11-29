# Báo cáo Day 13 — Trần Thu Huyền, 2A202603274

## 1. Kết luận trước
Mã số `2A202603274`, task `D13-2A202603274`. Mười frame: `s01f34`, `s01f59`, `s02f09`, `s02f55`, `s03f18`, `s03f43`, `s04f22`, `s04f37`, `s05f24`, `s05f46`. Hệ điều hành: Windows; trình duyệt, phiên bản CVAT và MSSV bạn đổi kiểm không được lưu trong hồ sơ hiện có. Bảng A có 71 cuboid, phiếu tự kiểm báo 30 cuboid có cảnh báo. Số theo frame lần lượt là 3, 9, 12, 4, 8, 5, 14, 6, 7, 3. Tổng vượt 53, mặc dù `s01f34` chưa đạt 8; `s02f55` và `s05f46` chưa đạt 5.

## 2. Đọc frame (Bước 2)
Hai frame đọc kỹ. Ảnh: `t1-s01f34-3d.png`, `t1-s01f34-top.png`, `t1-s01f59-3d.png`, `t1-s01f59-top.png` (ảnh nhìn từ trên xuống cần đánh dấu phía trước, +x, +y).

| Frame | Phía trước xe ở cạnh nào của ảnh nhìn từ trên xuống; +x, +y chỉ về đâu | Mặt đường | Cuboid xa nhất trong bảng A | Loại vật thấy | Vật phía sau / hai bên | Cụm chưa đọc được |
|---|---|---|---|---|---|---|
| s01f34 | Trục +x sang phải, +y lên; phía trước −y xuống theo ảnh Top | Gần phẳng; đáy hộp mẫu quanh −1.8 đến −1.9 m | Hộp xa nhất 18.52 m | Xe con | Hộp ở trước và sau LiDAR | Điểm rời rạc ngoài cụm xe khó phân loại |
| s01f59 | Trục +x sang phải, +y lên; phía trước −y xuống theo ảnh Top | Gần phẳng; đa số hộp gần mặt đường, một số cần kiểm độ cao | Hộp xa nhất 26.40 m | Xe con | Có xe ở trước/sau và hai bên | Cụm điểm thưa ở rìa scene |

Đối chiếu ảnh camera với point cloud: camera giúp nhận màu sơn, hình dáng thân xe, kính/đèn và manh mối đầu–đuôi để phân biệt loại xe/hướng chạy; LiDAR giúp đo vị trí, khoảng cách, chiều dài–rộng–cao theo mét, đồng thời cho thấy mật độ điểm và vùng khuất. Một camera đơn lẻ không bao quát phía sau và hai bên xe thu dữ liệu, nên cần đối chiếu các camera hướng bên/sau với Top view. Đây là nhận xét định tính từ các ảnh trong repo.

Tám frame lướt:

| Frame | Phía trước ở cạnh nào của ảnh nhìn từ trên xuống | Điều lạ (nếu có) |
|---|---|---|
| s02f09 | Phía trước là −y; xác nhận cạnh ảnh theo góc Top | Có xe con, xe buýt và xe hai bánh; cụm thưa cần xem lại |
| s02f55 | Phía trước là −y; xác nhận cạnh ảnh theo góc Top | Bảng A hiện có 4 cuboid, dưới mức tối thiểu 5 |
| s03f18 | Phía trước là −y; xác nhận cạnh ảnh theo góc Top | Có xe gần và xa; một hộp có điểm sát ngoài mép |
| s03f43 | Phía trước là −y; xác nhận cạnh ảnh theo góc Top | Có xe và xe hai bánh; một hộp có điểm sát ngoài mép |
| s04f22 | Phía trước là −y; xác nhận cạnh ảnh theo góc Top | Nhiều xe; vài hộp cần xem lại đáy và kích thước |
| s04f37 | Phía trước là −y; xác nhận cạnh ảnh theo góc Top | Có xe tải và xe con |
| s05f24 | Phía trước là −y; xác nhận cạnh ảnh theo góc Top | Có xe ở nhiều khoảng cách |
| s05f46 | Phía trước là −y; xác nhận cạnh ảnh theo góc Top | Bảng A hiện có 3 cuboid, dưới mức tối thiểu 5 |

## 3. Ba cuboid có hướng dẫn (Bước 3)
Ảnh: `t2-a-car.png`, `t2-b-bus-truck.png`, `t2-c-ped-cyclist.png`.

| Vật | Frame, idx | Class | Mũi tên yaw đúng hướng? | Đáy chạm đường? | Đã kiểm Top/Side/Front + ảnh? | Kích thước trong bảng 4.3? |
|---|---|---|---|---|---|---|
| (a) xe con gần | s01f34, idx 1 | Car | yaw 274.1°; hướng đầu cần đối chiếu ảnh | ground gap −0.13 m, gần đường | Có ảnh T2; xác nhận góc nhìn | 4.676 × 1.985 × 1.700 m; hợp mốc SUV/minivan |
| (b) xe buýt hoặc xe tải | s02f09, idx 5 | Bus | yaw 85.4° | ground gap −0.03 m, gần đường | Có ảnh T2; xác nhận góc nhìn | 12.579 × 3.393 × 3.556 m; rộng hơn mốc Bus, cần xem lại |
| (c) người đi bộ hoặc xe hai bánh | s02f09, idx 2 | Cyclist | yaw 333.4°; cần đối chiếu ảnh | ground gap +0.01 m, gần đường | Có ảnh T2; xác nhận góc nhìn | 1.809 × 0.836 × 1.721 m; hợp mốc xe máy có người |


## 4. Bốn hiện tượng chất lượng (Bước 4)

| Hiện tượng | Frame / tên ảnh / nguồn | Nguyên nhân (giả thuyết) | Thấy gì trên point cloud | Hệ quả khi gán (theo guideline) |
|---|---|---|---|---|
| 1. Bóng che | s01f59 · `t4-1-bong-che.png` · task của mình | Có thể do vật khác chắn tia LiDAR (giả thuyết) | Ảnh hiện là hình chiếu Front của một hộp; không thấy rõ vật chắn và vật bị chắn, nên bằng chứng còn hạn chế | Nếu xác nhận vật bị che một phần, bật Occluded và bao phần suy luận được |
| 2. Thưa ở xa | s01f34 · `t4-2-thua-o-xa.png` · task của mình | Có thể do khoảng cách làm mật độ điểm giảm (giả thuyết) | Xe xa nhất được gán ở 18.52 m có 239 điểm; hai xe gần hơn ở 8.82/9.95 m có 1883/1140 điểm | Chỉ vẽ khi thấy khoảng 15–20% thể tích hoặc có bằng chứng camera rõ; nếu không đủ cơ sở thì bỏ qua/ghi LOW_VISIBILITY |
| 3. Phản xạ thấp / ít điểm bất thường | s01f59 · `t4-3-phan-xa-thap.png` · task của mình | Có thể do khoảng cách, góc tới hoặc phản xạ bề mặt (giả thuyết; chưa tách được nguyên nhân) | Hộp xe xa `s01f59` idx 3 có 133 điểm, trong khi xe gần `idx 1` có 3238 điểm; ảnh chưa cô lập mục tiêu cụ thể | Không kết luận chỉ từ số điểm; gán vật khi point cloud/camera đủ nhận dạng |
| 4. Điểm lạ | s01f34 · `t4-4-diem-la.png` · task của mình | Có thể là nhiễu hoặc phản xạ bất thường; đây chỉ là giả thuyết | Vùng khoanh tím là điểm/cụm rời rạc ở rìa, không có hình dạng vật rõ | Không gán điểm lạ thành vật khi thiếu cụm điểm và hình dạng hỗ trợ |

## 5. Số từ cuboid của tôi (Bước 5)
Lấy từ `submission/D13-<MÃ SỐ>-bangA.csv`; số điểm lấy từ cột `points_in` của `-tukiem.csv`. Mặt đường khoảng −1,7 m: z đáy lệch hơn 0,3 m là lơ lửng hoặc chìm.

| Cuboid (frame, idx, class) | z | h | z đáy = z − h/2 | dist_m | r = √(x²+y²+z²) | yaw_deg | Nhận xét (lơ lửng / chìm / chạm đường) |
|---|---|---|---|---|---|---|---|
| s01f59, 1, Car | −0.977 m | 1.575 m | −1.765 m | 2.88 m | 3.04 m | 270.0° | ground gap +0.04 m, gần đường |
| s02f09, 5, Bus | −0.140 m | 3.556 m | −1.918 m | 10.99 m | 10.99 m | 85.4° | ground gap −0.03 m, gần đường |
| s04f22, 7, Car | −0.135 m | 1.591 m | −0.931 m | 23.33 m | 23.33 m | 155.3° | selfcheck báo đáy cao hơn mặt đường 0.85 m |

Cuboid gần nhất là `s01f59`, idx 1: `dist_m = 2.88 m`, `r = 3.04 m`. Xa nhất là `s02f09`, idx 10: `dist_m = 41.51 m`, `r = 41.53 m`. Cuboid `Cyclist` `s02f09`, idx 2 có kích thước `1.809 × 0.836 × 1.721 m`, nằm trong mốc xe máy có người. Xe `Car` `s01f34`, idx 1 có kích thước `4.676 × 1.985 × 1.700 m`: chiều dài nằm trong mốc sedan/hatchback, rộng và cao hơi vượt mốc sedan, nhưng cả ba chiều nằm trong mốc SUV/minivan. Xe cùng chiều `s01f59`, idx 1 có `yaw_deg = 270.0°`; xe ngược chiều `s04f22`, idx 1 có `yaw_deg = 90.1°`.

Mật độ theo khoảng cách (4 cuboid ở các `dist_m` khác nhau):

| Cuboid (frame, idx, class) | dist_m | Số điểm (`points_in`) |
|---|---|---|
| s01f59, 1, Car | 2.88 m | 3238 |
| s03f18, 2, Car | 15.95 m | 703 |
| s02f09, 12, Car | 27.79 m | 119 |
| s02f09, 10, Car | 41.51 m | 60 |

Trong mẫu này, khoảng cách tăng từ 2.88 m lên 41.51 m (khoảng 14.4 lần), số điểm trong hộp giảm từ 3238 xuống 60 (còn khoảng 1.9%). Xu hướng giảm giống đường cong tham chiếu; từng cuboid còn khác kích thước, góc nhìn và mức che khuất. Phiếu tự kiểm hiện có 30/71 cuboid bị cảnh báo, gồm cảnh báo kích thước, đáy lệch mặt đường và điểm nằm sát ngoài mép. Ví dụ: `s04f22` idx 7 đáy cao hơn mặt đường 0.85 m; `s03f18` idx 4 thấp hơn 0.49 m; `s03f43` idx 5 có 20 điểm sát ngoài mép. Các cờ là gợi ý kiểm tra, không khẳng định cuboid sai. 

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc
Nhãn 3D dùng mét để model học vị trí và kích thước trong không gian thật; pixel thay đổi theo góc nhìn và khoảng cách camera. Vật thưa điểm cần quy tắc riêng vì che khuất và khoảng cách làm hình dạng thiếu, nên hộp suy đoán quá mức dễ dạy model sai. 

AI đã dùng: ChatGPT để làm rõ yêu cầu ảnh và trục tọa độ, rà tên/nhóm ảnh và tổng hợp số liệu CSV; các phép tính được đối chiếu với file nguồn. 

Điểm còn chưa chắc là cuboid bị cảnh báo về kích thước/đáy, nguyên nhân điểm thưa, lịch sử sửa nhãn và kết quả đổi kiểm: selfcheck chỉ gợi ý chứ không xác nhận nhãn sai, còn repo không lưu lịch sử hoặc thông tin đổi kiểm. Theo Bảng A hiện tại, tổng 71 vượt mức tổng 53 nhưng ba frame chưa đạt mức tối thiểu riêng: cần thêm ít nhất 5 cuboid ở `s01f34`, 1 ở `s02f55` và 2 ở `s05f46` nếu áp dụng rubric từng frame.
