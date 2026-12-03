# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Đường phố chập tối gần tòa nhà cao tầng bên trái, mặt đường ướt phản chiếu ánh đèn nhưng không thấy hạt mưa rơi như kịch bản S-01 (mưa 42). Xe buýt `bus#1` đỗ ngang toàn bộ làn đường, người đi bộ `person#3` đi ngang phía trước xe buýt, hoàn toàn không bị che khuất; ngoài ra đường vắng, không có xe con hay người đi bộ khác hiển thị.
- Nhận xét nhãn: `bus#1` (vis=0.99, 579×242) và `person#3` (vis=1.00, 42×128) có box và mask sát vật, đúng lớp. Không có nhãn nhiễu hiển thị dù `objects.json` ghi nhận 16 đối tượng (14 đối tượng còn lại `vis=0.00`).
- Cần cải thiện kịch bản: Thêm hiệu ứng hạt mưa/vệt mưa trên kính lái, cho xe buýt đỗ song song lề đường thay vì chắn vuông góc, và đặt thêm xe chạy ngược chiều để đạt mật độ giao thông.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đường hẹp có tường đá bên phải và cây bên trái; tán cây đâm xuyên trực tiếp vào góc trên bên trái thân xe buýt (lỗi va chạm/clipping mô phỏng). Không thấy mưa rơi; `person#3` đi ngang trước đầu xe buýt, toàn bộ 39 vật thể khác trong cảnh bị che hoặc ngoài khung hình.
- Nhận xét nhãn: `bus#1` (vis=0.94, 659×271) bị tán cây che một phần nên visibility giảm nhưng box và mask vẫn bám sát thân xe; `person#3` (vis=1.00, 48×145) chuẩn xác.
- Cần cải thiện kịch bản: Kiểm tra va chạm (collision check) khi spawn xe buýt để không đâm vào cây/lề đường, đồng thời tăng khoảng cách xe buýt so với camera (12–15 m) để góc nhìn tự nhiên hơn.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Khu vực ngã tư rộng, có đèn đường và tòa nhà phía xa. Mặt đường bóng ẩm nhưng không có mưa rơi; `bus#1` nằm ngang giữa ngã tư khá phi thực tế, `person#3` đi ở chính giữa phía trước xe buýt. Mật độ giao thông cực thấp (chỉ thấy 2 đối tượng).
- Nhận xét nhãn: `bus#1` (vis=0.99, 569×240) và `person#3` (vis=1.00, 40×120) có box và mask rất sát, không bỏ sót vật thể nào trong khung hình.
- Cần cải thiện kịch bản: Cho xe buýt di chuyển hoặc rẽ hợp lý tại ngã tư thay vì đứng chắn ngang, thêm vạch qua đường và thêm 2–3 phương tiện khác trong tầm nhìn.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đường phố tối hơn, có thân cây trên vỉa hè bên trái che một phần đuôi xe buýt `bus#1`; `person#3` đi ngang gần đuôi xe, bên phải xa hơn có một ô tô con `car#16` đang chạy tới (đạt yêu cầu có xe khác). Vẫn không thấy hạt mưa.
- Nhận xét nhãn: Cả 3 vật thể `bus#1` (vis=0.93), `person#3` (vis=1.00), và `car#16` (vis=1.00, 129×39) đều có box và mask khớp tốt, nên giữ cả 3 nhãn.
- Cần cải thiện kịch bản: Dịch vị trí spawn xe buýt ra xa lề trái để không bị dính sát gốc cây, tăng cường hiệu ứng mưa và sương mù nhẹ để khớp tham số S-01.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Camera rất gần xe buýt (`bus#1` chiếm gần hết chiều ngang khung hình, đuôi xe chạm mép trái), `person#3` đi ngay trước thân xe. Bối cảnh vỉa hè gạch và chậu cây bên phải rõ nét, mặt đường ướt nhưng không thấy mưa.
- Nhận xét nhãn: `bus#1` (vis=0.99, 713×316) và `person#3` (vis=1.00, 46×156) chính xác. Tuy nhiên `car#4` (vis=0.01, 77×5 px) chỉ là một vệt rất mỏng ló ra dưới gầm xe buýt, mắt thường không nhận ra là ô tô — **nên lọc bỏ** nhãn này khi huấn luyện.
- Cần cải thiện kịch bản: Lọc bỏ các box có `visibility < 0.1` hoặc chiều cao `< 15 px`, giữ khoảng cách tối thiểu từ camera đến xe buýt ≥ 10 m.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Khúc cua tối có tường chắn bên trái và nhà dân bên phải. `bus#1` chắn ngang đường, `person#3` đi trước phần đầu xe buýt. Ánh sáng khá tối nhưng vẫn thấy rõ vật thể; không có mưa rơi và không có xe cộ nào khác.
- Nhận xét nhãn: `bus#1` (vis=0.98, 628×255) và `person#3` (vis=1.00, 44×138) có box và mask bám sát, không bị thiếu hay thừa nhãn.
- Cần cải thiện kịch bản: Đặt người đi bộ ở trạng thái mới ló một phần từ sau đầu hoặc đuôi xe buýt (che khuất 30–60%) để tạo đúng ca nguy hiểm thay vì luôn đứng trọn vẹn phía trước.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đường rộng gần tòa nhà gạch đỏ bên phải; có xe con `car#12` ở rìa trái khung hình, `bus#1` chắn ngang và `person#3` đi phía trước. Có thêm một xe con `car#7` bị che gần hết phía sau gầm xe buýt. Chưa thấy mưa rơi rõ rệt.
- Nhận xét nhãn: `bus#1` (vis=0.99), `person#3` (vis=1.00) và `car#12` (vis=0.94, 207×71) đều chính xác, sát vật. Riêng `car#7` (vis=0.18, 82×18 px) chỉ lộ một dải hẹp bánh xe/gầm dưới bụng xe buýt, rất khó nhận diện — nên cân nhắc lọc bỏ hoặc đánh dấu `occluded` nặng.
- Cần cải thiện kịch bản: Giữ mật độ nhiều xe như khung hình này nhưng bố trí `car#7` lệch sang bên để lộ rõ hơn, đồng thời thêm hiệu ứng mưa và vũng nước phản chiếu.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Bối cảnh trong hầm chui/đường hầm có tường gạch trắng bên phải và cột bê tông bên trái. Xe buýt `bus#1` đỗ ngang kín cả hai làn hầm (rất phi thực tế), `person#3` đi bộ trong hầm ngay trước đuôi xe buýt. Trong hầm nên không có mưa nhưng mặt đường vẫn ướt bóng.
- Nhận xét nhãn: `bus#1` (vis=0.99, 606×260) và `person#3` (vis=1.00, 49×138) chính xác. `car#2` (vis=0.03, 38×9 px) chỉ là một vệt nhỏ xíu dưới gầm gần chân người đi bộ — **cần lọc bỏ** vì gây nhiễu cho detector.
- Cần cải thiện kịch bản: Loại trừ vị trí spawn kịch bản "người băng qua đường trước xe buýt" bên trong hầm chui, và lọc các nhãn `visibility < 0.1`.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường phố sát tòa nhà trắng nhiều cửa sổ bên phải. `bus#1` nằm ngang hơi chéo, `person#3` đi ngang trước thân xe. Mặt đường ướt nhưng trời không có hạt mưa, không có phương tiện nào khác ngoài xe buýt.
- Nhận xét nhãn: `bus#1` (vis=0.99, 614×275) và `person#3` (vis=1.00, 43×133) có box và mask chuẩn xác, không thiếu nhãn.
- Cần cải thiện kịch bản: Đa dạng hóa trang phục/dáng người đi bộ (thêm trẻ em, người cầm ô, người đi nhóm 2–3 người) thay vì lặp lại cùng một mẫu người.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khúc cua khu dân cư tối, nền nhà và cây hai bên khá tối. `bus#1` chắn ngang khúc cua, `person#3` đi ngang trước trục sau xe buýt. Không thấy mưa rơi, đường vắng hoàn toàn.
- Nhận xét nhãn: `bus#1` (vis=0.98, 604×255) và `person#3` (vis=1.00, 45×129) có box và mask sát vật, đúng lớp.
- Cần cải thiện kịch bản: Bật đèn pha/đèn hậu và đèn nội thất xe buýt rõ hơn trong cảnh đêm, thêm xe đi ngược chiều để tạo hiệu ứng chói đèn trên mặt đường ướt.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường thẳng có tường gạch thấp và hàng cây bên phải. `bus#1` cách camera khoảng 11–12 m, `person#3` đi trước phần giữa-đầu xe buýt. Mặt đường có vệt bóng nhưng không có hạt mưa; tổng cộng cả cảnh chỉ có 3 đối tượng trong `objects.json`.
- Nhận xét nhãn: `bus#1` (vis=0.99, 544×239) và `person#3` (vis=1.00, 38×115) chính xác, sắc nét.
- Cần cải thiện kịch bản: Tăng số lượng xe và người đi bộ spawn trong bán kính gần camera (30–50 m) thay vì rải đều toàn bản đồ Town03 khiến khung hình trống trải.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đường phố gần tòa nhà chung cư bên phải, xe buýt `bus#1` ở cự ly gần (680×302), `person#3` đi ngang phía trước bánh sau xe buýt. Mặt đường ướt phản chiếu đèn đường nhưng không thấy mưa rơi; 34 đối tượng khác đều bị khuất hoàn toàn.
- Nhận xét nhãn: `bus#1` (vis=0.98) và `person#3` (vis=1.00, 52×146) có box và mask bám sát, chính xác.
- Cần cải thiện kịch bản: Thay đổi góc xoay xe buýt (yaw lệch 15–45° thay vì luôn ~90°) và thêm người đi bộ thứ hai xuất hiện từ phía sau xe buýt.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đường sát tường đá bên phải có vệt đèn pha xe buýt chiếu rất chói lên tường. `bus#1` chắn ngang, `person#3` đi phía trước; phía sau đuôi xe buýt bên trái ló ra một góc nhỏ của `car#17` và một vệt gầm của `car#2`.
- Nhận xét nhãn: `bus#1` (vis=0.99) và `person#3` (vis=1.00) chính xác. `car#17` (vis=0.27, 23×29 px) bị che nhiều nhưng vẫn nhận ra được một phần đầu/đèn xe — có thể giữ làm ca che khuất khó. Riêng `car#2` (vis=0.03, 80×6 px) chỉ là vệt mỏng dưới gầm — **nên lọc bỏ**.
- Cần cải thiện kịch bản: Áp dụng ngưỡng lọc `visibility >= 0.15` cho nhãn tự động; tránh spawn xe buýt đâm trực diện sát tường đá bên phải.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Đường phố đêm có đèn đường, `bus#1` chắn ngang, `person#3` đi trước thân xe, bên phải có ô tô con `car#14` lộ rõ ở làn bên cạnh. Bối cảnh tự nhiên hơn các ảnh trống nhưng vẫn thiếu hiệu ứng mưa rơi.
- Nhận xét nhãn: Cả 3 đối tượng `bus#1` (vis=0.99), `person#3` (vis=1.00) và `car#14` (vis=0.97, 181×59) đều có box và mask rất sát, đúng lớp, nên giữ toàn bộ.
- Cần cải thiện kịch bản: Thêm hiệu ứng mưa rơi, giảm độ đồng nhất về vị trí của `bus#1` (thỉnh thoảng đặt xe buýt lệch trái hoặc lệch phải thay vì luôn ở trung tâm).

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đường cong có tường đá cao bên phải, `bus#1` chắn ngang đường, `person#3` đi ngang ngay sát đầu xe buýt bên phải. Mặt đường bóng ẩm nhưng không có hạt mưa; 41 đối tượng khác trong `objects.json` đều bị che khuất (`vis=0.00`).
- Nhận xét nhãn: `bus#1` (vis=0.98, 564×230) và `person#3` (vis=1.00, 38×122) chuẩn xác, sát vật.
- Cần cải thiện kịch bản: Cho `person#3` bắt đầu bước ra từ phía sau đầu xe buýt (bị che một phần) thay vì đi song song phía trước đầu xe.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đường có vỉa hè và ghế đá bên phải; ngoài `bus#1` và `person#3` đi phía trước, còn có người đi bộ thứ hai `person#7` đứng rõ trên vỉa hè bên phải (đa dạng hơn về số người). Vẫn chưa thấy mưa rơi.
- Nhận xét nhãn: Cả 3 đối tượng `bus#1` (vis=0.98), `person#3` (vis=1.00, 48×145) và `person#7` (vis=1.00, 53×187) đều có box và mask rất chính xác, không bỏ sót.
- Cần cải thiện kịch bản: Tăng tỷ lệ các khung hình có từ 2–4 người đi bộ (bao gồm cả người đứng chờ trên vỉa hè và người băng qua đường) và thêm phương tiện lưu thông.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường phố buổi tối gần cầu vượt phía xa bên trái và tường gạch bên phải. `bus#1` ở cự ly gần (656×298), `person#3` đi trước đuôi xe. Không thấy mưa, đường hoàn toàn vắng xe khác (chỉ 3 vật thể trong `objects.json`).
- Nhận xét nhãn: `bus#1` (vis=0.98) và `person#3` (vis=1.00, 53×148) có box và mask bám sát tốt.
- Cần cải thiện kịch bản: Tăng mật độ giao thông xung quanh xe ego, thêm mưa rơi và thay đổi kiểu xe buýt (không dùng mãi một mẫu Mitsubishi Fuso Rosa).

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường phố có hàng rào gỗ bên phải và cây cối. `bus#1` rất gần camera (726×292), chiếm gần trọn khung hình, `person#3` đi trước phần giữa xe. Không có mưa rơi, không có xe khác xuất hiện.
- Nhận xét nhãn: `bus#1` (vis=0.99) và `person#3` (vis=1.00, 52×163) chính xác, mask khớp hoàn toàn.
- Cần cải thiện kịch bản: Mở rộng dải khoảng cách xe buýt (từ 8 m đến 25 m) để model học được cả vật thể ở xa lẫn ở gần thay vì chỉ 10–12 m.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có đèn tín hiệu giao thông và nhà phố hai bên. `bus#1` đứng ngang giữa ngã tư, `person#3` đi nghiêng người phía trước thân xe. Mặt đường phản chiếu ánh sáng đèn nhưng không thấy mưa rơi; không có xe khác.
- Nhận xét nhãn: `bus#1` (vis=0.99, 582×237) và `person#3` (vis=1.00, 27×126) sát vật, đúng lớp.
- Cần cải thiện kịch bản: Thêm các xe đang dừng chờ đèn đỏ ở hai bên ngã tư để cảnh hợp lý và đúng mật độ kịch bản hơn.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới gầm cầu vượt trên cao, ánh sáng đèn đường chiếu xuống mặt đường ướt khá rõ. `bus#1` nằm ngang dưới gầm cầu, `person#3` đi trước bánh trước xe buýt. Không thấy mưa và không có phương tiện khác.
- Nhận xét nhãn: `bus#1` (vis=0.99, 594×258) và `person#3` (vis=1.00, 41×128) chính xác, không có lỗi nhãn.
- Cần cải thiện kịch bản: Bổ sung xe cộ lưu thông hai chiều dưới gầm cầu và thêm người đi bộ bị cột cầu che khuất một phần để tăng độ khó cho tập dữ liệu.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Đường rộng buổi tối, `bus#1` ở cự ly gần, `person#3` đi trước đuôi xe; phía sau đuôi xe buýt bên trái có `car#4` đang tiến tới và lộ hơn một nửa thân xe (tình huống bị che khuất một phần khá tốt). Vẫn không có mưa rơi.
- Nhận xét nhãn: `bus#1` (vis=0.98), `person#3` (vis=1.00) và `car#4` (vis=0.58, 129×77) đều chuẩn xác, nên giữ cả 3. Tuy nhiên `car#2` (vis=0.00, 6×2 px) chỉ là vài pixel lỗi dưới gầm gần bánh sau — **bắt buộc phải lọc bỏ**.
- Cần cải thiện kịch bản: Lọc bỏ mọi nhãn có diện tích `< 20×20 px` hoặc `visibility < 0.1` trong pipeline sinh nhãn tự động.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Bên trong đường hầm, tường nghiêng bên trái che khuất và đâm sát vào phần đuôi xe buýt `bus#1` (lỗi bố trí phi thực tế trong hầm), `person#3` đi trước đầu xe buýt. Không có xe cộ nào khác hiển thị.
- Nhận xét nhãn: `bus#1` (vis=0.86, 552×249) bị tường hầm che một phần đuôi nên visibility giảm, box và mask vẫn bám đúng phần nhìn thấy; `person#3` (vis=1.00, 44×137) chuẩn xác.
- Cần cải thiện kịch bản: Cấm spawn kịch bản xe buýt chắn ngang và người đi bộ băng qua đường bên trong đường hầm.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đường phố dưới cầu vượt sắt, có ghế đá bên trái. `bus#1` nằm ngang rất gần (683×282), `person#3` đi trước thân xe. Không thấy mưa rơi và không có bất kỳ xe nào khác.
- Nhận xét nhãn: `bus#1` (vis=0.98) và `person#3` (vis=1.00, 49×153) có box và mask chính xác, không bỏ sót.
- Cần cải thiện kịch bản: Đa dạng hóa tư thế người đi bộ (đang chạy, đang dừng chờ, dắt trẻ em) và bổ sung phương tiện ở làn đối diện.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Lỗi mô phỏng nghiêm trọng bên trong đường hầm: cột bê tông lớn cắt xuyên thẳng qua giữa thân xe buýt `bus#1` (clipping nặng), `person#3` đi ngay trước cột bê tông đó. Cảnh hoàn toàn phi thực tế và không nên đưa vào tập huấn luyện.
- Nhận xét nhãn: `bus#1` (vis=0.66, 628×274) bị cột chia đôi thân xe nhưng vẫn có một box lớn bao trùm cả hai phần; `person#3` (vis=1.00, 53×150) sát vật. Dù nhãn khớp pixel nhưng **ảnh này cần loại bỏ** vì lỗi hình học nặng.
- Cần cải thiện kịch bản: Bật kiểm tra va chạm tĩnh (static mesh collision) trước khi chụp frame và loại bỏ khu vực hầm chui khỏi danh sách waypoint spawn.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Đường có vạch qua đường (crosswalk) rõ nét, trời tối và có sương nhẹ phía xa. `bus#1` đỗ ngang ngay trên vạch qua đường, `person#3` đi phía trước, bên phải đầu xe buýt có `car#6` ló ra một phần. Bối cảnh hợp lý hơn nhưng vẫn thiếu mưa rơi.
- Nhận xét nhãn: `bus#1` (vis=0.99), `person#3` (vis=1.00) và `car#6` (vis=0.46, 57×36) đều tốt, nên giữ. Riêng `car#2` (vis=0.00, 3×3 px) là chấm nhiễu siêu nhỏ dưới bánh sau — **cần lọc bỏ**.
- Cần cải thiện kịch bản: Giữ các vị trí có vạch qua đường như khung hình này, thêm người đi bộ đang bước từ vỉa hè xuống vạch qua đường, và lọc bỏ box `< 20×20 px`.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Khu vực gần cầu vượt sắt bên trái, ánh sáng đèn đường chiếu rõ. `bus#1` chắn ngang, `person#3` đi trước thân xe; phía xa bên trái dưới gầm cầu có một chấm nhỏ là `car#4`. Không thấy hạt mưa.
- Nhận xét nhãn: `bus#1` (vis=0.99) và `person#3` (vis=1.00) chuẩn xác. `car#4` (vis=1.00, 9×4 px) quá nhỏ (dưới ngưỡng 20×20 px), mắt thường không thể phân biệt là ô tô — **nên lọc bỏ** khi huấn luyện.
- Cần cải thiện kịch bản: Đặt ngưỡng kích thước tối thiểu cho nhãn (ví dụ rộng hoặc cao ≥ 20 px) và thêm xe ở cự ly trung bình (15–35 m).

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Đường hầm/lối xuống hầm rất tối, tường tối bên trái che và cắt vào đuôi xe buýt `bus#1` (lỗi clipping tương tự ảnh 22). `person#3` đứng sát mép đuôi xe buýt trong vùng thiếu sáng. Không có xe khác.
- Nhận xét nhãn: `bus#1` (vis=0.80, 492×243) và `person#3` (vis=1.00, 29×131) có box và mask bám đúng phần nhìn thấy, nhưng do cảnh lỗi hình học (xe đâm tường) nên không nên giữ.
- Cần cải thiện kịch bản: Loại bỏ các waypoint trong hầm hẹp, bổ sung nguồn sáng đèn pha xe ego và đèn đường hợp lý.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Ngã tư đô thị buổi tối, có hai người đi bộ hiển thị: `person#3` đi trước đầu xe buýt `bus#1` và `person#29` đang đi ở mép phải khung hình. Mặt đường ướt nhưng không thấy mưa rơi; không có xe con nào hiển thị dù `objects.json` có 38 đối tượng.
- Nhận xét nhãn: Cả 3 đối tượng `bus#1` (vis=0.98), `person#3` (vis=1.00, 53×152) và `person#29` (vis=1.00, 40×92) đều có box và mask chính xác, không bỏ sót.
- Cần cải thiện kịch bản: Tăng số lượng phương tiện thực sự nằm trong FOV của camera, cho `person#3` xuất hiện ở nhiều vị trí che khuất khác nhau (bị đầu xe buýt che một nửa).

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư rộng buổi tối có cột đèn và cây phía xa. `bus#1` chắn ngang chính giữa đường, `person#3` đi ngang trước trục sau xe buýt. Bố cục lặp lại gần như y hệt các ảnh 01, 03, 11, 19; không thấy mưa và không có xe cộ khác.
- Nhận xét nhãn: `bus#1` (vis=0.98, 598×245) và `person#3` (vis=1.00, 40×131) có box và mask chuẩn xác.
- Cần cải thiện kịch bản: Ngẫu nhiên hóa vị trí, góc quay và khoảng cách của xe buýt cũng như quỹ đạo người đi bộ để tránh overfit vào một bố cục cố định.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đường sát tường đá bên phải có vệt đèn pha chiếu rất sáng lên tường (tương tự ảnh 13). `bus#1` chắn ngang, `person#3` đi trước đầu xe buýt; dưới gầm đuôi xe buýt có một vệt nhỏ của `car#2`. Không thấy mưa rơi.
- Nhận xét nhãn: `bus#1` (vis=0.98) và `person#3` (vis=1.00) chính xác. `car#2` (vis=0.09, 81×11 px) là vệt dẹt dưới gầm xe buýt, mắt thường khó nhận ra — **nên lọc bỏ**.
- Cần cải thiện kịch bản: Áp dụng bộ lọc hậu xử lý loại bỏ các box có `visibility < 0.15` hoặc kích thước quá nhỏ, đồng thời kiểm tra khoảng cách tới tường bên đường khi spawn xe buýt.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Bố cục rập khuôn và sai bản chất che khuất:** Trong cả 30/30 ảnh, cùng một mẫu xe buýt (`Mitsubishi Fuso Rosa`) luôn đỗ chắn vuông góc (~90°) ngay giữa đường ở khoảng cách gần như cố định (~10–12 m), còn người đi bộ chính (`person#3`) luôn đi ở phía trước với `visibility = 1.00` (không hề bị xe buýt che khuất hay bất ngờ bước ra từ sau xe).
  2. **Thiếu hiệu ứng thời tiết và mật độ giao thông quá thấp:** Kịch bản yêu cầu mưa 42 và tối đa 40 xe / 20 người, nhưng thực tế mặt đường chỉ bóng ướt, hoàn toàn không thấy hạt mưa rơi hay sương mù rõ rệt; phần lớn khung hình (20/30 ảnh) chỉ thấy đúng 2 vật thể (`bus#1` và `person#3`), các xe khác bị che khuất hoàn toàn (`vis = 0.00`) hoặc ở ngoài khung hình.
  3. **Lỗi hình học (clipping) và nhãn nhiễu siêu nhỏ:** Một số cảnh spawn trong hầm chui hoặc sát lề khiến xe buýt đâm xuyên cột bê tông (ảnh 24), đâm vào tường hầm (ảnh 22, 27) hoặc bị tán cây xuyên thân (ảnh 02). Ngoài ra, nhãn tự động giữ lại nhiều box `car` siêu nhỏ hoặc bị che gần hết dưới gầm xe buýt (`vis = 0.00–0.09`, kích thước `3×3` đến `81×11 px` ở các ảnh 05, 08, 13, 21, 25, 26, 30) gây nhiễu khi huấn luyện.
- Tình huống còn thiếu:
  - Người đi bộ (đặc biệt là trẻ em) **thực sự bị che khuất một phần** (30–70%) khi bước ra từ sau đầu/đuôi xe buýt đang đỗ song song lề đường.
  - Bối cảnh giao thông Việt Nam thực tế: ngõ hẹp ban ngày có nhiều xe đỗ và người đi bộ, giờ tan tầm đông đúc nhiều lớp phương tiện (xe buýt, ô tô, người đi xe máy/đi bộ xen kẽ).
  - Điều kiện thời tiết khắc nghiệt thấy rõ trên ảnh: mưa lớn có vệt mưa và phản chiếu đèn chói trên đường ướt, sương mù dày làm giảm tầm nhìn xa, hoặc ngược sáng mạnh.
- Đề xuất kịch bản cho lần chạy sau:
  - **Sửa bố trí xe buýt và người đi bộ:** Cho xe buýt đỗ song song lề phải (góc lệch ±15°), đa dạng hóa khoảng cách (8–25 m) và mẫu xe buýt; đặt người đi bộ xuất phát từ sau xe buýt và chụp chuỗi nhiều frame (từ lúc mới ló 30% thân người đến khi bước hẳn ra đường), đa dạng hóa ngoại hình/chiều cao (thêm trẻ em, người mang ô).
  - **Kiểm tra va chạm & lọc bản đồ:** Bật collision check khi spawn để loại bỏ lỗi xuyên cột/tường/cây; loại trừ các đoạn hầm chui khỏi danh sách điểm spawn cho kịch bản người băng qua đường.
  - **Tăng mật độ trong FOV & hiệu ứng thời tiết:** Spawn thêm 3–6 xe và 3–5 người đi bộ ngay trong phạm vi 15–50 m trước camera; tăng `precipitation` (60–80), thêm hiệu ứng giọt mưa/sương mù (`fog_density` 25–40) và thay đổi góc mặt trời (ngày, chập tối, đêm có đèn pha ngược chiều).
  - **Hậu xử lý nhãn:** Tự động lọc bỏ các box có `visibility < 0.15` hoặc `min(width, height) < 15 px` (hoặc diện tích `< 20×20 px`) trước khi xuất tập huấn luyện.
