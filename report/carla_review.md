# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Cảnh ngã tư rộng buổi tối có tòa nhà nâu nhiều tầng bên trái và nhà thấp bên phải; mặt đường ướt phản chiếu đèn nhưng không thấy hạt mưa rơi hay sương mù (lệch mức mưa 42, sương 12 của S-01). Xe buýt Fuso Rosa nằm ngang giữa đường hơi có cảm giác lơ lửng nhẹ ở phần thân sau; `person #3` mặc đồ kaki đi bộ hoàn toàn lộ thiên phía trước xe buýt, không có người khuất sau xe buýt và không thấy xe con nào (dù metadata ghi nhận 14 actor bị che).
- Nhận xét nhãn: Mask và box của `bus #1` (`[224, 73, 579, 242]`, `vis=0.986`) và `person #3` (`[528, 208, 42, 128]`, `vis=1.0`) bám rất sát đường viền (kể cả gương chiếu hậu bên phải xe buýt), không thiếu nhãn vật thể nào nhìn thấy. Cả hai đều rõ nét nên giữ lại, nhưng cần lọc bỏ 14 actor ẩn (`bbox_xywh: null`, `vis=0.0`) khi xuất dữ liệu huấn luyện 2D.
- Cần cải thiện kịch bản: Bật hiệu ứng hạt mưa rơi rõ hơn trên không gian ảnh (tăng `precipitation` từ 42 lên 65–75 và thêm hiệu ứng giọt nước/vệt mưa), đặt xe buýt hạ sát mặt đường đúng tiếp xúc lốp và thêm xe con xuất hiện trong tầm nhìn (thay vì ẩn toàn bộ phía sau xe buýt).

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đoạn đường dọc tường chắn bê tông bên phải và vỉa hè có cây xanh bên trái; mặt đường chỉ ẩm bóng nhẹ, hầu như không thấy mưa hay sương mù. Lỗi vật lý nghiêm trọng: xe buýt nằm chắn ngang quá lố khiến bánh sau leo lên vỉa hè và thân xe xuyên thẳng qua gốc/tán cây xanh bên trái, đầu xe ép sát tường chắn bên phải; `person #3` đi bộ sát đầu xe buýt (`vis=1.0`), không thấy bất kỳ ô tô con hay người khuất sau xe buýt nào dù cảnh có tới 41 actor (39 actor bị che).
- Nhận xét nhãn: Nhãn `person #3` (`[620, 207, 48, 145]`, `vis=1.0`) chính xác; nhãn `bus #1` (`[96, 52, 659, 271]`, `vis=0.938`) bám sát thân xe nhưng phần mask bị thân và tán cây "khoét rỗng" không tự nhiên do lỗi va chạm 3D. Không bị sót nhãn đối tượng nhìn thấy; nên loại khung hình này khỏi tập sạch vì lỗi xuyên vật thể (clipping) quá nặng.
- Cần cải thiện kịch bản: Kiểm tra va chạm (collision/clearance check) với lề đường, cây cối và tường chắn trước khi đặt xe buýt (`spawn_offset`), đảm bảo lòng đường đủ rộng cho chiều dài xe buýt thay vì đặt vuông góc 90° cố định trên đường hẹp một chiều.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Cảnh ngã tư rộng có cột đèn giao thông (đèn đỏ) và tòa nhà trắng phía sau; ánh sáng đèn đường chiếu khá sáng và đều, mặt đường phản chiếu nhẹ nhưng không thấy hạt mưa hay sương. Xe buýt nằm chắn ngang vạch liền vàng đôi giữa ngã tư, `person #3` đi ngang trước giữa thân xe (`vis=0.999`); thiếu hẳn xe con chạy tự do và người khuất sau xe buýt như kịch bản S-01 (chỉ có 2 vật thể thấy được).
- Nhận xét nhãn: Mask và box của `bus #1` (`[133, 75, 569, 240]`, `vis=0.987`) và `person #3` (`[394, 210, 40, 120]`, `vis=0.999`) khớp hoàn toàn với hình ảnh RGB, không sót nhãn đối tượng nào. Nên giữ nhãn này làm mẫu cơ sở nhưng cần lọc 5 actor `vis=0.0` trong `objects.json`.
- Cần cải thiện kịch bản: Giảm cường độ đèn đường/đèn pha hoặc giảm `sun_altitude_angle` xuống −12° đến −15° để đúng không khí chập tối/đêm hơn, tăng mật độ xe lưu thông gần giao lộ (thay vì 7 actor mà 5 actor ẩn) và thêm người đi bộ thứ hai bước ra từ đầu/đuôi xe buýt.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đoạn đường cong có tường chắn chiếu đèn rực bên phải và hàng cây vỉa hè bên trái; trời tối khá đúng không khí chập tối nhưng mưa rất mờ, hầu như chỉ thấy đường hơi ướt. Đuôi xe buýt trồi lên sát gốc cây vỉa hè bên trái (bị tán cây che nhẹ một góc trên), `person #3` lại đi bộ trên/mép vỉa hè bên trái thay vì băng ngang lòng đường phía trước xe buýt; điểm tốt so với S-01 là có `car #16` màu đỏ chạy bên phải.
- Nhận xét nhãn: Nhãn `bus #1` (`vis=0.926`, có che khuất bởi tán cây), `person #3` (`vis=1.0`, `[264, 200, 44, 123]`) và `car #16` (`vis=1.0`, `[774, 227, 129, 39]`) đều sát đối tượng, đủ 3 lớp `bus`, `person`, `car` và không sót nhãn. Cả 3 nhãn đều đạt chất lượng tốt để giữ lại huấn luyện; lọc 34 actor ẩn `bbox_xywh: null`.
- Cần cải thiện kịch bản: Ràng buộc vị trí sinh người đi bộ chính sao cho di chuyển dưới lòng đường/vạch qua đường (hoặc từ sau xe buýt bước xuống đường) thay vì đi trên vỉa hè, đồng thời dịch xe buýt vào đúng phần đường xe chạy tránh đè mép vỉa hè trái.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Đường phố có quảng trường lát gạch và chậu hoa bên phải, các tòa nhà cao tầng phía xa; ánh sáng ban đêm tương đối thật nhưng không thấy mưa rơi. Xe buýt ở rất gần camera nên chiếm gần hết chiều ngang ảnh, bánh trước chạm/leo lên mép vỉa hè gạch bên phải sát chậu hoa; `person #3` đi ngang trước xe buýt (`vis=0.999`). Sau gầm xe buýt có một xe con khuất gần như hoàn toàn (`car #4`), nhìn bằng mắt thường chỉ thấy vệt tối dưới gầm.
- Nhận xét nhãn: `bus #1` (`[20, 25, 713, 316]`, `vis=0.987`) và `person #3` (`[409, 205, 46, 156]`, `vis=0.999`) gán sát vật thể, không bị sót nhãn (quầy hàng đỏ nhỏ bên phải là bối cảnh tĩnh, không phải xe). Tuy nhiên `car #4` (`[444, 295, 77, 5]`, chỉ 55 px, `vis=0.012`) chỉ là dải mảnh 5 px dưới gầm xe buýt, bắt buộc phải lọc bỏ để tránh gây nhiễu cho mô hình nhận diện.
- Cần cải thiện kịch bản: Tăng khoảng cách camera tới xe buýt lên đúng 12–15 m ở đoạn đường hẹp để xe buýt không lao lên vỉa hè, và đặt ngưỡng lọc nhãn tự động (`visibility >= 0.15` hoặc `height >= 15 px`) hoặc cho xe con chạy lệch hẳn sang làn bên cạnh để thấy được phần thân xe.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đường hai làn gần khu nhà dân mái đỏ bên phải và tường chắn bên trái; đường ẩm bóng nhẹ nhưng không thấy hạt mưa hay sương mù như S-01. Xe buýt nằm ngang đường với đầu xe chạm sát lề/hàng rào bên phải, `person #3` đi bộ rõ nét ở phía trước đầu xe (`vis=1.0`), không thấy bất kỳ xe con hay người đi bộ phụ nào khác (10 actor còn lại bị che hết).
- Nhận xét nhãn: Nhãn `bus #1` (`[180, 69, 628, 255]`, `vis=0.985`) và `person #3` (`[560, 208, 44, 138]`, `vis=1.0`) bám sát hình khối thực tế, không sót nhãn đối tượng nào. Hai nhãn này sạch và có thể giữ lại, đồng thời loại bỏ 10 bản ghi `bbox_xywh: null`.
- Cần cải thiện kịch bản: Bổ sung ít nhất 1 xe con ở làn đối diện hoặc ló một phần phía sau xe buýt, tăng độ đa dạng ngoại hình và hướng di chuyển của người đi bộ thay vì lặp lại duy nhất `person #3`.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đường có dải vỉa hè rộng màu xám bên trái và tòa nhà nâu bên phải; mặt đường ướt phản chiếu đèn hậu màu đỏ dưới gầm xe buýt, nhưng không thấy hạt mưa. Đuôi xe buýt đè nhẹ lên vỉa hè bên trái; ngoài `person #3` đi phía trước (`vis=1.0`), ảnh có `car #12` màu xanh đậm đang cắt ở rìa trái khung hình và `car #7` nấp phía sau xe buýt chỉ ló phần gầm bánh xe và ánh đèn hậu.
- Nhận xét nhãn: `bus #1` (`vis=0.986`), `person #3` (`vis=1.0`) và `car #12` (`[0, 233, 207, 71]`, `vis=0.935`) đều khớp rất sát, không sót nhãn. Riêng `car #7` (`[428, 283, 82, 18]`, 885 px, `vis=0.183`) chỉ thấy lốp và gầm dưới bụng xe buýt nên rất dễ nhầm thành bóng đổ/gầm xe; khuyến nghị lọc bỏ nếu train detector 2D chuẩn (hoặc chỉ giữ cho bài toán đánh giá heavy occlusion).
- Cần cải thiện kịch bản: Điều chỉnh vị trí `car #7` lùi hoặc lệch ngang khỏi trục thân xe buýt để lộ ít nhất 30–50% thân xe (nửa đầu hoặc đuôi xe), đồng thời giữ xe buýt nằm gọn trong phần lòng đường, không trồi đuôi lên vỉa hè trái.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Toàn bộ cảnh nằm trong hầm chui có cột bê tông bên trái và tường gạch men trắng bên phải, đèn hầm chiếu rất sáng; vì ở trong hầm nên hoàn toàn không có mưa, sương hay ánh sáng chập tối như kịch bản S-01. Xe buýt nằm chắn ngang cả hai làn trong hầm chật hẹp (đầu và đuôi gần chạm cột và tường), tình huống này khá phi thực tế; `person #3` đi bộ gần đuôi xe, còn `car #2` bị che gần hết dưới gầm sau.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.986`) và `person #3` (`vis=1.0`) sát viền, không sót nhãn. Tuy nhiên `car #2` (`[240, 286, 38, 9]`, 185 px, `vis=0.031`) chỉ là vệt ống xả/gầm cao 9 px nên bắt buộc lọc bỏ; hơn nữa bản thân khung cảnh trong hầm không phù hợp mục tiêu "đêm mưa ngoài trời" của S-01.
- Cần cải thiện kịch bản: Loại bỏ các điểm spawn (waypoint) nằm trong hầm chui hoặc dưới gầm kín khỏi kịch bản S-01 để đảm bảo yếu tố thời tiết đêm mưa và bối cảnh giao thông hợp lý.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường phố trước khu nhà cao tầng trắng gắn nhiều cục nóng điều hòa bên phải; không thấy mưa hay sương mù, chỉ có mặt đường hơi bóng. Bánh trước của xe buýt leo hẳn lên vỉa hè bên phải, còn qua cửa kính xe buýt thấy xuyên nền nhà phía sau hơi thô; `person #3` đi ngay sát trước mũi/vạch kẻ đường (`vis=1.0`), không có thêm bất kỳ xe con hay người đi bộ nào khác trong khung hình.
- Nhận xét nhãn: Nhãn `bus #1` (`[107, 52, 614, 275]`, `vis=0.988`) và `person #3` (`[506, 209, 43, 133]`, `vis=1.0`) bám chính xác từng chi tiết tay chân và gương xe, không thiếu nhãn. Cả hai nhãn sạch để giữ lại, chỉ lọc 6 actor bị che hoàn toàn trong JSON.
- Cần cải thiện kịch bản: Giới hạn góc đặt xe buýt (không nhất thiết vuông góc 90° mà có thể chéo 45–70° theo chiều đường) để bánh trước không trèo lên vỉa hè, đồng thời tăng `vehicle_count` thực tế xung quanh khu vực camera.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Ngã ba/vòng xuyến cong có bãi cỏ và hàng rào bên phải; mặt đường góc dưới trái xuất hiện rõ các mảng ô vuông (shading/texture artifacts) trông giả, không thấy hạt mưa rơi. Bánh trước xe buýt lún/cắm nhẹ vào mép cỏ vỉa hè bên phải trong khi phần đuôi hơi hẫng trên khúc cua; `person #3` đi bộ gần bánh sau (`vis=1.0`), toàn cảnh trống trải không có xe con hay người đi bộ nào khác (tổng cộng chỉ có 5 actor trong cảnh).
- Nhận xét nhãn: `bus #1` (`[122, 67, 604, 255]`, `vis=0.98`) và `person #3` (`[318, 210, 45, 129]`, `vis=1.0`) được khoanh mask và box chuẩn xác, không bỏ sót vật thể. Nhãn đạt để giữ lại (lọc 3 actor `vis=0.0`), nhưng chất lượng nền đường ở ảnh này kém tự nhiên.
- Cần cải thiện kịch bản: Khắc phục lỗi đổ bóng/độ nhám mặt đường ướt (roughness/normal map) để bỏ vệt ô vuông, tăng mật độ actor lên sát mức tối đa (40 xe, 20 người) tập trung quanh bán kính camera 50 m thay vì rải đều toàn bản đồ.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đoạn đường rộng có tường gạch thấp hai bên; mặt đường bị lộ rất rõ hoa văn ô vuông phản chiếu giả, không thấy hạt mưa hay sương mù. Xe buýt nằm ngang chiếm trọn lòng đường và bánh trước leo sát mép vỉa hè phải; `person #3` đi bộ trước thân giữa xe buýt (`vis=1.0`), khung cảnh hoàn toàn vắng bóng xe con và người đi bộ khác (toàn cảnh chỉ có 3 actor, 1 actor ẩn).
- Nhận xét nhãn: Mask và box của `bus #1` (`[157, 78, 544, 239]`, `vis=0.989`) và `person #3` (`[479, 212, 38, 115]`, `vis=1.0`) khớp sát, không sót nhãn nào. Có thể giữ lại nhãn `bus` và `person` nhưng giá trị đa dạng của frame này thấp.
- Cần cải thiện kịch bản: Bắt buộc kiểm tra số lượng xe và người đi bộ hiển thị trong FOV camera trước khi lưu frame (ví dụ yêu cầu ít nhất 1 `car` và >= 2 `person` nhìn thấy), đồng thời cải thiện shader mặt đường ướt.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đoạn đường phố có tòa nhà nhiều tầng màu be bên phải; mặt đường vẫn có các ô vuông phản sáng bất thường, ánh sáng đèn đường khá gắt và không thấy giọt mưa. Xe buýt ở cự ly gần chắn ngang hết phần lớn khung hình, `person #3` đi ngay trước bánh sau bên trái (`vis=1.0`), không có người khuất sau xe buýt hay xe con nào lọt vào tầm nhìn dù cảnh có 36 actor (34 actor bị che).
- Nhận xét nhãn: `bus #1` (`[46, 32, 680, 302]`, `vis=0.978`) và `person #3` (`[242, 204, 52, 146]`, `vis=1.0`) được gán nhãn cực kỳ sát, không sót vật thể. Cả 2 nhãn đều giữ được (lọc 34 bản ghi `vis=0.0`), nhưng bối cảnh lặp lại hoàn toàn mô-típ của các ảnh trên.
- Cần cải thiện kịch bản: Thay đổi vị trí/giai đoạn băng qua đường của người đi bộ (ví dụ mới ló nửa người từ đuôi hoặc đầu xe buýt) và đặt thêm xe con chạy ở làn bên cạnh hoặc phía trước để tận dụng các actor đang bị che khuất vô ích sau xe buýt.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đường một chiều hẹp sát bức tường chắn bê tông cao bên phải; đèn pha xe buýt chiếu thành quầng sáng trắng gắt thẳng vào tường vì đầu xe gần như đâm sát tường chắn (rất phi thực tế), đuôi xe thò ra ngoài lề trái. `person #3` đi ngang trước xe buýt (`vis=1.0`); phía sau đuôi xe buýt bên trái ló ra một phần đầu `car #17` ở làn bên kia và một mảnh gầm nhỏ của `car #2`.
- Nhận xét nhãn: `bus #1` (`vis=0.989`) và `person #3` (`vis=1.0`) chuẩn xác. Với hai xe con: `car #17` (`[222, 235, 23, 29]`, 410 px, `vis=0.265`) thấy được khoảng 1/4 phần đầu xe và đèn pha nên có thể giữ làm ca che khuất nặng; ngược lại `car #2` (`[256, 284, 80, 6]`, 144 px, `vis=0.028`) chỉ là dải mảnh 6 px dưới gầm sau xe buýt, cần lọc bỏ.
- Cần cải thiện kịch bản: Cấm đặt xe buýt xoay ngang tại các đoạn đường có tường chắn sát lề như đoạn dốc này của Town03; lọc bỏ các box có `visibility < 0.1` hoặc chiều cao dưới 15 px khi xuất dataset.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Đường cong sát tường chắn sáng đèn bên phải và dải cây xanh bên trái; vẫn thiếu hiệu ứng hạt mưa và sương mù, chỉ có mặt đường ẩm bóng. Đuôi xe buýt trồi lên lề trái, `person #3` bước đi có cảm giác hơi nổi nhẹ trên mặt đường (bóng dưới chân tách rời nhẹ), và ở phía phải khung hình có `car #14` màu đỏ đang rẽ/chạy qua khá rõ nét (`vis=0.968`), gần sát hơn với kỳ vọng có xe con của S-01.
- Nhận xét nhãn: Cả 3 nhãn `bus #1` (`vis=0.987`), `person #3` (`vis=1.0`) và `car #14` (`[779, 227, 181, 59]`, `vis=0.968`) đều bám rất sát hình dạng xe và người, không bị sót hay lệch nhãn. Cả 3 đều chất lượng cao, nên giữ lại (chỉ lọc 30 actor ẩn `vis=0.0`).
- Cần cải thiện kịch bản: Đưa `person #3` xuất hiện ở vị trí khuất một phần phía sau hoặc vừa bước qua mũi xe buýt thay vì luôn ở khoảng giữa lộ thiên; căn chỉnh tiếp xúc mặt đất của chân người đi bộ và bánh sau xe buýt.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Bối cảnh gần như trùng lặp với `097fbf54.png` và `659549ba.png` (đoạn đường sát tường chắn bên phải và dải phân cách xám bên trái); đường hơi bóng nhưng không thấy mưa rơi. Bánh sau xe buýt lún/đè lên mép dải phân cách bên trái, đầu xe hướng sát vào tường chắn; `person #3` đi ngay sát trước bánh trước xe buýt (`vis=0.999`), không thấy xe con nào (dù có tới 43 actor trong cảnh, 41 actor bị che khuất hoàn toàn).
- Nhận xét nhãn: `bus #1` (`[175, 86, 564, 230]`, `vis=0.981`) và `person #3` (`[650, 211, 38, 122]`, `vis=0.999`) có mask và box khớp khít, không sót nhãn đối tượng nào. Nên giữ nhãn này nếu chấp nhận bối cảnh, nhưng cảnh lặp lại quá nhiều và thiếu xe con hiển thị.
- Cần cải thiện kịch bản: Giảm tần suất spawn ở cùng một đoạn đường tường chắn (lấy mẫu đa dạng các khu vực khác của Town03 hoặc thêm Town01/Town05/Town10), tránh đặt xe đè dải phân cách và phân bố lại 40 xe sao cho có xe nằm trong tầm nhìn camera.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Khu dân cư buổi tối có nhà gạch bên trái và hàng rào cây, ghế băng, thùng rác trên vỉa hè bên phải; không thấy mưa hay sương mù. Xe buýt chắn ngang đường với bánh trước sát mép vỉa hè phải; `person #3` đi sát mũi xe (`vis=0.999`), và đây là một trong hai ảnh hiếm hoi có thêm người đi bộ thứ hai là `person #7` (nữ áo xanh đứng trên vỉa hè bên phải). Tuy nhiên `person #7` đứng bất động nhìn hơi cứng, không băng qua đường và không bị xe buýt che khuất, đồng thời không có xe con nào.
- Nhận xét nhãn: Cả `bus #1` (`vis=0.978`), `person #3` (`vis=0.999`) và `person #7` (`[759, 187, 53, 187]`, `vis=1.0`) đều có mask và box chuẩn xác, không bị sót nhãn. Đáng giữ lại toàn bộ (lọc 4 actor ẩn) vì đây là frame hiếm có 2 người đi bộ với ngoại hình khác nhau.
- Cần cải thiện kịch bản: Cho người đi bộ phụ di chuyển băng qua đường hoặc đứng chờ ngay sau đuôi/đầu xe buýt (tạo tình huống che khuất thật sự), bổ sung đa dạng trang phục và hành động cho người đi bộ thay vì đứng yên trên vỉa hè.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đoạn đường rộng bốn làn gần cầu vượt thép phía xa bên trái và tường gạch bên phải; bề mặt đường có các mảng ô vuông phản chiếu rất rõ, không có hạt mưa hay sương. Xe buýt chắn ngang lòng đường, `person #3` đi bộ gần bánh sau bên trái (`vis=1.0`); hoàn toàn không có xe con hay người khác xuất hiện (chỉ có 3 actor trong toàn cảnh, 1 actor ẩn).
- Nhận xét nhãn: `bus #1` (`[139, 39, 656, 298]`, `vis=0.984`) và `person #3` (`[278, 206, 53, 148]`, `vis=1.0`) gán sát đường viền, không bỏ sót vật thể. Nhãn sạch để giữ nhưng dữ liệu quá đơn điệu so với yêu cầu S-01.
- Cần cải thiện kịch bản: Đưa thêm xe con chạy phía trước hoặc song song làn đường, bổ sung người đi bộ băng qua từ sau xe buýt và chỉnh lại vật liệu mặt đường ướt để hết hiện tượng chia ô vuông.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường hai làn buổi tối có hàng rào trắng bên phải và thềm vỉa hè rộng bên trái; ánh sáng tối dịu hợp lý hơn nhưng vẫn thiếu hạt mưa rơi. Xe buýt ở khá gần camera (`bbox` rộng 726 px), đuôi xe nhô qua phần thềm vỉa hè bên trái và đầu xe gần sát hàng rào trắng bên phải; `person #3` bước trước thân xe (`vis=1.0`), không thấy xe con hay người nào khác (26 actor bị che hết).
- Nhận xét nhãn: `bus #1` (`[102, 46, 726, 292]`, `vis=0.986`) và `person #3` (`[530, 205, 52, 163]`, `vis=1.0`) bám sát hình khối (kể cả gương xe buýt sát rìa phải), không sót nhãn. Nhãn chính xác để giữ lại sau khi lọc 26 actor `vis=0.0`.
- Cần cải thiện kịch bản: Điều chỉnh vị trí người đi bộ và xe con để tận dụng góc chắn của xe buýt lớn (ví dụ để 1–2 actor xuất hiện hé một phần từ sau đuôi/đầu xe buýt thay vì bị che 100%).

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư lớn có cột đèn tín hiệu (đèn đỏ bật sáng bên phải) và dãy nhà phố sáng đèn cửa sổ phía sau; mặt đường ẩm bóng, không thấy hạt mưa. Xe buýt dừng chắn ngang ngay giữa vạch dừng giao lộ (sai quy tắc giao thông nhưng phù hợp giả định cản tầm nhìn), `person #3` bước đi theo hướng ngang ngay trước mũi/thân xe (`vis=1.0`), không thấy bất kỳ xe con nào khác dù đang ở ngã tư lớn (tổng chỉ có 6 actor, 4 actor ẩn).
- Nhận xét nhãn: `bus #1` (`[215, 80, 582, 237]`, `vis=0.988`) và `person #3` (`[501, 210, 27, 126]`, `vis=1.0`, dáng đi nghiêng nên box hẹp 27 px) đều bám sát vật thể, không sót nhãn. Nhãn sạch, nên giữ (lọc 4 actor `vis=0.0`).
- Cần cải thiện kịch bản: Tại các ngã tư có đèn đỏ như cảnh này, cần cho các xe con khác dừng chờ hoặc đang rẽ ở các hướng giao nhau để phản ánh đúng mật độ tối đa 40 xe và tránh cảm giác phố "ma".

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đoạn đường ngay dưới gầm cầu vượt/đường sắt trên cao với trụ bê tông lớn bên phải; có cảm giác phần bánh sau xe buýt hơi hẫng trên mặt đường, trong khi đầu xe và gương chiếu hậu ép sát/chồng gần vào trụ cầu bên phải. `person #3` đi bộ phía trước bánh trước (`vis=1.0`), không thấy hạt mưa và không có xe con hay người phụ nào khác (14 actor bị che).
- Nhận xét nhãn: `bus #1` (`[150, 63, 594, 258]`, `vis=0.986`) và `person #3` (`[583, 209, 41, 128]`, `vis=1.0`) gán sát vật thể, gương xe buýt nằm ngay phía trước trụ cầu nên mask vẫn liền mạch và không thiếu nhãn. Hai nhãn này dùng được nhưng bối cảnh đặt xe sát trụ cầu khá gượng gạo.
- Cần cải thiện kịch bản: Tránh đặt xe buýt ngang ngay trước hoặc sát trụ cầu vượt, đảm bảo bánh xe tiếp xúc chặt mặt đường (snap to ground) và thêm xe con di chuyển dưới gầm cầu phía bên trái.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Giao lộ phía dưới cầu vượt thép màu vàng rỉ, mặt đường ẩm ướt không thấy mưa rơi. Xe buýt nằm ngang đường (đầu xe gần chạm lề phải), `person #3` đi ngang trước đuôi xe (`vis=1.0`); phía bên trái ló ra rõ nét nửa đầu `car #4` màu xanh đậm đang bật đèn pha bị đuôi xe buýt che một phần, đồng thời có `car #2` bị che gần như tuyệt đối dưới gầm xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.985`), `person #3` (`vis=1.0`) và `car #4` (`[49, 234, 129, 77]`, `vis=0.58`) đều rất sát và có giá trị cao (đặc biệt `car #4` là mẫu che khuất một phần rất tốt). Ngược lại, `car #2` (`[307, 294, 6, 2]`, chỉ 9 px, `vis=0.001`) là nhãn nhiễu hoàn toàn vô hình cạnh chân người đi bộ, bắt buộc phải lọc bỏ.
- Cần cải thiện kịch bản: Áp dụng bộ lọc hậu xử lý loại bỏ nhãn có `visible_pixels < 100` hoặc `visibility < 0.1` như `car #2`, đồng thời phát triển thêm kịch bản tương tự `car #4` nhưng áp dụng cho người đi bộ ló ra sau đuôi xe buýt.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Lại là cảnh trong hầm chui với tường gạch trắng bên phải và cột trụ bê tông khổng lồ bên trái; đèn trần hầm sáng rõ, hoàn toàn không có mưa, sương hay ánh sáng chập tối như S-01. Cột bê tông bên trái che khuất toàn bộ phần đuôi xe buýt; `person #3` đi ngang gần bánh trước (`vis=1.0`), không thấy bất kỳ xe con nào khác (19 actor đều bị che).
- Nhận xét nhãn: `person #3` (`[574, 208, 44, 137]`, `vis=1.0`) bám sát; `bus #1` (`[230, 74, 552, 249]`, `vis=0.862`) được cắt mask chính xác theo cạnh cột bê tông bên trái và vẫn giữ đủ box phần nhìn thấy, không sót nhãn. Tuy vậy ảnh không đạt yêu cầu thời tiết ngoài trời của S-01.
- Cần cải thiện kịch bản: Lọc bỏ vùng đường hầm khỏi danh sách tọa độ sinh dữ liệu cho kịch bản đêm mưa S-01; nếu muốn giữ tình huống vật cản che xe buýt, hãy thay cột hầm bằng hàng cây, trạm chờ xe buýt hoặc xe tải lớn ngoài trời.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đường dưới gầm cầu vượt thép màu vàng, có ghế băng bên lề trái và mặt tiền cửa hàng kính bên phải; không thấy hạt mưa rơi. Bánh trước xe buýt leo hẳn lên vỉa hè cao bên phải sát cửa hàng, `person #3` đi bộ ở chính giữa phía trước thân xe (`vis=1.0`); hoàn toàn thiếu xe con và người đi bộ thứ hai (chỉ có 3 actor trong cảnh, 1 actor bị che).
- Nhận xét nhãn: `bus #1` (`[159, 51, 683, 282]`, `vis=0.984`) và `person #3` (`[485, 206, 49, 153]`, `vis=1.0`) có box và mask bám khít, không bỏ sót nhãn nào. Nhãn sạch nhưng cảnh thiếu phong phú và lỗi xe leo vỉa hè vẫn lặp lại.
- Cần cải thiện kịch bản: Ràng buộc chiều rộng lòng đường khả dụng so với chiều dài xe buýt (6–7 m) trước khi đặt ngang đường để không leo vỉa hè, và tăng số lượng xe cộ hoạt động quanh khu vực cầu vượt.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Trong đường hầm cong nhiều cột; đây là ảnh lỗi nặng nhất về mặt vật lý vì xe buýt bị đặt đâm/xuyên xuyên qua chính giữa một cột bê tông lớn chia thân xe làm hai nửa! Ngoài ra vì ở trong hầm nên không có mưa/sương; `person #3` đứng sát mặt tối của cột bê tông (`vis=1.0`) khiến toàn thân rất tối, gần như hòa lẫn vào bóng đen của cột, không có xe con nào nhìn thấy.
- Nhận xét nhãn: Về mặt kỹ thuật, mask của `bus #1` (`[109, 59, 628, 274]`, `vis=0.66`) bị cột chia tách làm hai mảnh trái/phải nhưng vẫn gộp chung một box lớn, còn `person #3` (`[304, 207, 53, 150]`, `vis=1.0`) vẫn được vẽ chính xác dù rất tối. Tuy nhiên **nên loại bỏ hoàn toàn ảnh này** khỏi tập huấn luyện vì lỗi xuyên cột phi vật lý nghiêm trọng.
- Cần cải thiện kịch bản: Bắt buộc bật kiểm tra va chạm (bounding-box collision / overlap check) với toàn bộ vật tĩnh (tường, cột, cây) khi spawn xe buýt và loại bỏ hoàn toàn các waypoint trong hầm chui.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ngã tư buổi tối có vạch qua đường (zebra crosswalk) rõ ràng và không gian tối thực sự đúng không khí chập tối/đêm hơn hẳn các ảnh khác, tuy hạt mưa vẫn rất mờ. Xe buýt nằm ngang phía sau vạch qua đường, `person #3` đang băng qua đúng trên vạch người đi bộ phía trước xe buýt (`vis=1.0`), và bên phải ló phần đầu `car #6` màu đỏ phía sau đầu xe buýt — rất sát tinh thần kịch bản S-01 (chỉ thiếu người khuất sau xe buýt và mưa dày hơn).
- Nhận xét nhãn: `bus #1` (`vis=0.987`), `person #3` (`vis=1.0`) và `car #6` (`[664, 235, 57, 36]`, `vis=0.457`) được gán nhãn rất sát và có giá trị cao (nên giữ cả 3). Ngược lại, `car #2` (`[294, 283, 3, 3]`, 7 px, `vis=0.002`) ở gần bánh sau xe buýt chỉ là điểm nhiễu 3×3 px không thể thấy bằng mắt thường, cần lọc bỏ.
- Cần cải thiện kịch bản: Tăng tỷ lệ xuất hiện các cảnh có vạch qua đường và ánh sáng tối tự nhiên như frame này; tăng mật độ hạt mưa để nhìn rõ dưới ánh đèn pha của `car #6` và xe gắn camera; lọc nhãn `vis < 0.1`.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đường dưới cầu vượt thép màu vàng tương tự `b5167bd2.png`; mặt đường ướt lộ rõ các mảng ô vuông phẳng, không thấy hạt mưa. Bánh sau xe buýt trông hơi hẫng/lơ lửng nhẹ trên mặt đường trong khi bánh trước chạm sát lề vỉa hè bên phải; `person #3` đi trước thân xe (`vis=1.0`), còn ở phía xa tít dưới gầm cầu bên trái có một chấm xe con nhỏ (`car #4`).
- Nhận xét nhãn: `bus #1` (`[211, 52, 654, 279]`, `vis=0.987`) và `person #3` (`[482, 209, 48, 146]`, `vis=1.0`) chuẩn xác, không sót nhãn. Riêng `car #4` (`[113, 230, 9, 4]`, 27 px, `vis=1.0`) dù không bị che nhưng quá xa nên chỉ kích thước 9×4 px (nhỏ hơn nhiều ngưỡng 20×20 px), cần lọc bỏ để tránh ép detector học các chấm điểm quá nhỏ.
- Cần cải thiện kịch bản: Cải thiện tiếp xúc bánh xe buýt với mặt đường, sửa shader mặt đường ô vuông, và bổ sung quy tắc lọc bỏ các box quá nhỏ (`w < 15` hoặc `h < 15` px) hoặc đặt xe con ở cự ly gần hơn (15–30 m).

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Đoạn đường kẹp giữa vách tường tối bên trái (cửa hầm/hố dốc) và tường chắn gạch bê tông bên phải; hoàn toàn không thấy mưa. Vách tường tối bên trái che khuất khoảng 20% phần đuôi xe buýt, đầu xe gần chạm tường phải với quầng đèn pha sáng gắt; `person #3` đứng ngay ranh giới vùng tối trước bánh sau xe buýt, bị tối sẫm gần như chìm vào nền bánh xe nếu không bật overlay nhãn; không thấy xe con nào (12 actor bị che).
- Nhận xét nhãn: `bus #1` (`[342, 78, 492, 243]`, `vis=0.797`) cắt mask chính xác theo cạnh tường trái và `person #3` (`[383, 209, 29, 131]`, `vis=1.0`) bám sát người dù vùng ảnh rất tối; không sót nhãn. Có thể giữ lại để rèn mô hình nhận diện người trong vùng thiếu sáng/tương phản thấp, nhưng cần lọc 12 actor ẩn.
- Cần cải thiện kịch bản: Tránh spawn xe buýt chắn ngang ngay cửa dốc/hầm hẹp kẹp hai bên tường vì xe không thể lưu thông thực tế ở đó; nếu giữ tình huống người tối màu, cần cho người đứng lệch tách khỏi lốp xe tối để phân biệt biên rõ hơn.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đường phố buổi tối cạnh tòa nhà văn phòng kính bên phải; không thấy hạt mưa hay sương. Bánh sau xe buýt hơi hẫng nhẹ còn bánh trước sát/chạm mép vỉa hè phải; `person #3` đi ngay sát mũi xe buýt (`vis=1.0`), và có thêm `person #29` (nam mặc áo kẻ caro, quần jeans) đứng quay lưng trên vỉa hè bên phải (`vis=0.999`). Tuy nhiên vẫn thiếu xe con nhìn thấy trong ảnh dù cảnh có 38 actor (35 actor bị che khuất).
- Nhận xét nhãn: Cả 3 nhãn `bus #1` (`vis=0.98`), `person #3` (`vis=1.0`) và `person #29` (`[904, 207, 40, 92]`, `vis=0.999`) đều sát từng đường nét và không sót vật thể nào (ki-ốt nhỏ bên trái vỉa hè là công trình tĩnh). Nên giữ cả 3 nhãn vì có thêm nhân vật `person #29` đa dạng hóa mẫu `person`, và lọc 35 actor `vis=0.0`.
- Cần cải thiện kịch bản: Cho `person #29` tương tác với giao thông (chuẩn bị bước xuống đường hoặc ló từ sau xe buýt) thay vì đứng quay lưng cố định trên vỉa hè, đồng thời bố trí xe con ở làn đường trống bên trái.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư đèn tín hiệu (đèn xanh bên trái, đèn đỏ phía trên xe buýt); mặt đường chỉ hơi bóng mờ, không thấy mưa hay sương. Xe buýt dừng ngang sát vạch dừng với bánh trước đè sát mép vỉa hè và đầu xe chạm gần cột đèn trắng bên phải; `person #3` đi ngang trước bánh sau (`vis=1.0`), hoàn toàn không thấy xe con hay người đi bộ nào khác (10 actor bị che hết).
- Nhận xét nhãn: `bus #1` (`[227, 75, 598, 245]`, `vis=0.982`) và `person #3` (`[404, 209, 40, 131]`, `vis=1.0`) bám sát hình khối, kể cả phần gương xe trước cột đèn trắng, không sót nhãn nào. Nhãn sạch để giữ lại nhưng vẫn lặp lại lỗi thiếu xe con và thiếu tình huống che khuất người.
- Cần cải thiện kịch bản: Thêm xe con dừng chờ hoặc lưu thông tại ngã tư trong tầm nhìn, lùi vị trí xe buýt vào đúng lòng đường để đầu xe không áp sát cột đèn giao thông.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đoạn đường sát tường chắn bê tông cao bên phải giống `097fbf54.png` và `72f550e0.png`; không thấy hạt mưa rơi. Đầu xe buýt ép gần chạm tường bên phải tạo quầng đèn pha chói gắt trên tường; `person #3` đi trước phần đầu xe buýt (`vis=1.0`). Dưới gầm đuôi xe buýt bên trái ló ra phần gầm, bánh xe và ánh đèn hậu đỏ của `car #2` (`vis=0.094`).
- Nhận xét nhãn: `bus #1` (`vis=0.985`) và `person #3` (`vis=1.0`) rất chính xác, không sót nhãn. Riêng `car #2` (`[295, 278, 81, 11]`, 428 px, `vis=0.094`) chỉ lộ khe hẹp 11 px gồm bánh và gầm sau đuôi xe buýt nên rất khó nhận biết nếu không nhìn ánh đèn đỏ phản chiếu; nên lọc bỏ ở ngưỡng `visibility < 0.15` để tránh tăng false positive ở vùng gầm xe.
- Cần cải thiện kịch bản: Tránh sinh cảnh tại đoạn đường hẹp sát tường chắn, dịch `car #2` lùi về bên trái hoặc lên phía trước xe buýt để lộ rõ thân xe, và bổ sung hạt mưa cùng sương mù rõ nét hơn.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Đặt xe buýt thiếu kiểm tra va chạm và phi thực tế (30/30 ảnh đều chắn ngang cứng nhắc):** Xe buýt luôn xoay ngang đường ở cự ly gần, thường xuyên leo bánh lên vỉa hè/dải phân cách (hơn nửa số ảnh như `097fbf54`, `1ec8b76a`, `2b359456`, `4cdef839`, `506e3c94`, `72f550e0`, `b5167bd2`, `e04b23dc`), đâm xuyên thân cây (`097fbf54`), xuyên cột bê tông (`ba18d40f`), áp sát tường chắn (`659549ba`, `72f550e0`, `dc597ecd`, `f49a4e3a`), lơ lửng nhẹ (`0043cbf5`, `d5f2d73a`), hoặc chắn ngang trong hầm chui (`40394169`, `aa16401a`, `ba18d40f`).
  2. **Không đạt thời tiết và mật độ giao thông của kịch bản S-01:** Dù đặt mưa 42 và sương 12, hầu hết ảnh chỉ có mặt đường ẩm phản sáng (nhiều ảnh lộ vệt shader ô vuông như `506e3c94`, `5b7d2bfe`, `6274601d`, `8ebd5b5d`, `d5f2d73a`) mà không thấy hạt mưa rơi hay sương mù; mật độ 40 xe / 20 người bị che khuất gần như hết (18/30 ảnh chỉ thấy đúng `bus #1` và `person #3`, 20/30 ảnh không thấy bất kỳ xe con nào, và trong 10 ảnh có nhãn `car` thì 4 ảnh chỉ thấy mảnh gầm dưới bụng xe buýt hoặc chấm xe quá xa).
  3. **Nhãn "rác" do che khuất cực nặng hoặc vật thể quá nhỏ, cùng sự lặp lại đơn điệu của `person #3`:** Tất cả 30/30 ảnh đều chỉ dùng duy nhất một model `person #3` áo kaki với `visibility ≈ 1.0` đi ngang trước xe buýt; đồng thời ở 6 ảnh (`2b359456`, `40394169`, `659549ba`, `a3cc7d29`, `cac46a37`, `f49a4e3a`) xuất hiện nhãn `car` chỉ còn 7–428 px dưới gầm xe buýt (`vis = 0.001–0.094`) và ở `d5f2d73a` có xe ở quá xa 9×4 px (27 px) cần được lọc bỏ.
- Tình huống còn thiếu:
  - **Người đi bộ bị che khuất một phần / bất ngờ bước ra từ sau xe buýt:** Trong toàn lô 30 ảnh, chưa có bất kỳ frame nào thể hiện đúng ca nguy hiểm cốt lõi là người đi bộ ló ra một phần từ đầu hoặc đuôi xe buýt (`visibility` 0.3–0.7); hai người phụ hiếm hoi (`person #7` ở `8a6f0943` và `person #29` ở `e04b23dc`) chỉ đứng yên trên vỉa hè.
  - **Đa dạng đối tượng và bối cảnh Việt Nam:** Thiếu người đi bộ nhiều lứa tuổi/trang phục (đặc biệt là trẻ em), thiếu xe máy/người đi xe hai bánh, thiếu mưa lớn kèm vệt nước/lóa đèn ban đêm, thiếu sương mù dày hoặc ngược sáng, và thiếu mật độ giao thông đông đúc giờ cao điểm hay ngõ hẹp.
  - **Xe con chạy cùng luồng hoặc cắt mặt phía trước:** Hầu hết xe con nếu có đều bị kẹt phía sau xe buýt thay vì xuất hiện tự nhiên ở làn bên cạnh hoặc phía trước.
- Đề xuất kịch bản cho lần chạy sau:
  - **Sửa vị trí và động học xe buýt:** Thay vì đặt cứng vuông góc 90°, cho xe buýt dừng/di chuyển chéo 15–60° hoặc dừng sát lề đúng chiều giao thông; thêm bước kiểm tra collision/footprint với vỉa hè, tường, cây, cột và loại bỏ các waypoint trong hầm chui (`tunnel`).
  - **Tạo đúng ca che khuất người đi bộ:** Sinh chuỗi frame liên tiếp (sequence) cho 1–2 người đi bộ bước từ vỉa hè/sau đuôi xe buýt ra lòng đường để thu được các mức `visibility` từ 0.2 đến 0.9, đồng thời ngẫu nhiên hóa ngoại hình nhân vật (không lặp lại một mình `person #3`).
  - **Tăng thông số thời tiết và phân bố mật độ quanh camera:** Tăng mưa lên 70–85, sương 25–40, hạ `sun_altitude_angle` xuống −10° đến −14° hoặc thêm hạt mưa trên không gian ảnh; kiểm soát spawn 40 xe và 20 người trong bán kính 40–60 m quanh ego-vehicle (tránh tập trung vào góc khuất sau xe buýt).
  - **Lọc nhãn tự động sau sinh dữ liệu:** Loại các đối tượng `bbox_xywh: null`, loại nhãn có `visibility < 0.15` (các mảnh gầm xe dưới bụng xe buýt) hoặc kích thước box nhỏ hơn `16×16 px`, và loại các frame bị lỗi xuyên vật thể (`clipping`).
