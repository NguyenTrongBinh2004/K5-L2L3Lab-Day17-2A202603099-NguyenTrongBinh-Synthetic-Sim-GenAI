# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)


- Hiện trạng: Cảnh đường phố ban đêm/chập tối, mặt đường ướt có phản chiếu ánh đèn nhưng hầu như không thấy vệt mưa rơi trong không trung. Xe buýt nằm chắn ngang toàn bộ lòng đường qua vạch vàng đôi, gầm xe và mặt đường bị đèn pha xe ego chiếu quá sáng làm giảm độ chân thực của bóng tiếp xúc dưới lốp trước. Người đi bộ (`person #3`, trang phục kaki) đi song song phía trước thân xe buýt hướng sang trái/phải chứ không bị xe buýt che khuất; không thấy xe con hay người đi bộ phụ nào khác như kịch bản S-01.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.99`, trùm sát cả gương chiếu hậu phải) và `person #3` (`vis=1.00`) đều chính xác, sát vật thể; không có vật thể hiện hữu nào bị bỏ sót nhãn.
- Cần cải thiện kịch bản: Đổi vị trí người đi bộ sang vùng khuất một phần phía sau hoặc ngay trước đầu xe buýt thay vì đi giữa lòng đường trước mặt xe; tăng mật độ hạt mưa (`precipitation` ~60–70) và giảm cường độ đèn pha xe ego để giữ tương phản đêm mưa.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)


- Hiện trạng: Lỗi va chạm nghiêm trọng: thân cây bên vỉa hè trái mọc xuyên thẳng qua phần đuôi xe buýt, tán lá trồi lên trên nóc và bánh sau xe buýt đè lên mép vỉa hè. Mặt đường ướt bóng nhưng chưa thấy rõ mưa rơi; ngoài `bus #1` và `person #3` (vẫn là cùng một mẫu nhân vật kaki, đi ở đầu phải xe buýt, không bị che khuất) thì cảnh hoàn toàn vắng xe con và người đi bộ khác.
- Nhận xét nhãn: `person #3` (`vis=1.00`) có box và mask sát; `bus #1` (`vis=0.94`) bị thân cây và tán lá che mất 6% diện tích nhưng mask tách cây khỏi xe buýt khá tốt, không bị gán nhầm lá cây vào mask xe buýt. Tuy nhiên ảnh lỗi xuyên vật thể này không phù hợp để huấn luyện trực tiếp.
- Cần cải thiện kịch bản: Bổ sung kiểm tra va chạm (collision check) và khoảng trống lòng đường trước khi spawn xe buýt nằm ngang để tránh đâm xuyên cây/vỉa hè; đổi đa dạng mẫu người đi bộ.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)


- Hiện trạng: Cảnh ngã tư rộng, có đèn đường và sương nhẹ ở hậu cảnh nhưng không thấy rõ vệt mưa, ánh đèn pha chiếu trắng lóa phần giữa mặt đường. Xe buýt nằm chắn ngang vạch vàng đôi và làn đường, `person #3` đi ở phía trước giữa thân xe buýt (`vis=1.00`), hoàn toàn lộ rõ chứ không phải tình huống khuất tầm nhìn; thiếu xe con phía trước và người đi bộ phụ.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có bounding box và mask ôm sát đối tượng, không thiếu nhãn vật thể nào nhìn thấy được.
- Cần cải thiện kịch bản: Tăng số lượng xe và người đi bộ thực sự xuất hiện trong tầm nhìn camera (hiện mật độ quá thưa dù cấu hình cho phép tới 40 xe, 20 người); đặt người đi bộ băng ngang từ phía sau hoặc mép đầu xe buýt.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)


- Hiện trạng: Đuôi xe buýt lấn lên vỉa hè trái ngay sát gốc cây và che mất một phần tán lá; `person #3` đi trên vỉa hè sát bánh sau xe buýt (`vis=1.00`) thay vì băng qua đường. Ở làn đường bên phải phía xa có thêm một xe con màu đỏ (`car #16`) đang bật đèn, giúp khung hình sát với bối cảnh có xe khác hơn, nhưng mưa rơi vẫn gần như không thấy rõ.
- Nhận xét nhãn: Nhãn cho `bus #1` (`vis=0.93`, bị tán cây và người che nhẹ), `person #3` (`vis=1.00`) và `car #16` (`vis=1.00`) đều chuẩn, mask tách gọn tán lá cây và thân xe con ở xa; không sót vật thể.
- Cần cải thiện kịch bản: Dịch xe buýt ra hoàn toàn khỏi vỉa hè để bánh xe nằm trên mặt đường; đặt xe con lại gần hơn hoặc phía sau xe buýt để tạo tình huống che khuất tự nhiên hơn.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)


- Hiện trạng: Đầu xe buýt chồm lên mép vỉa hè phải và sát chậu hoa, trong khi đuôi xe buýt hơi nhô/cảm giác hẫng trên làn đường trái; mặt đường ướt nhưng thiếu hạt mưa. `person #3` đi ngay trước giữa thân xe buýt (`vis=1.00`), hoàn toàn không bị che khuất. Dưới gầm xe buýt có ánh đèn và một phần rất nhỏ bánh/gầm xe con bị che gần như hoàn toàn phía sau.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có box và mask chính xác. Tuy nhiên `car #2` có `vis=0.01`, chỉ là một dải pixel cực mảnh dưới gầm xe buýt (gần như không thể nhận diện bằng mắt thường) — nên lọc bỏ khỏi tập nhãn huấn luyện detection để tránh gây nhiễu cho model.
- Cần cải thiện kịch bản: Thiết lập ngưỡng lọc nhãn (ví dụ `visibility >= 0.15` hoặc diện tích tối thiểu) khi xuất dữ liệu; dịch xe buýt sang trái để không trèo lên vỉa hè phải và cho xe con phía sau ló ra rõ hơn.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)


- Hiện trạng: Cảnh đoạn đường cong gần nhà dân bên phải, đầu xe buýt chạm sát mép vỉa hè phải. Ánh sáng đèn pha chiếu phẳng và gắt làm mất cảm giác đêm tối, gần như không thấy mưa rơi. `person #3` vẫn là cùng nhân vật cũ, đi bộ trước thân xe buýt (`vis=1.00`) mà không có xe con hay người đi bộ nào khác trong khung hình.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) được gán box và mask sát biên, không có nhãn thừa hoặc thiếu.
- Cần cải thiện kịch bản: Đa dạng hóa góc quay của xe buýt (không chỉ xoay ngang vuông góc 90° từ trái sang phải), thêm người đi bộ thứ hai ở trạng thái bị xe buýt che một nửa và tăng hiệu ứng mưa/hạt nước.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)


- Hiện trạng: Đuôi xe buýt hơi đè lên dải phân cách/vỉa hè trái. Điểm tốt là khung hình có hai xe khác: một sedan xanh đậm (`car #12`) ở làn bên trái (hơi bị cắt mép trái ảnh) và một xe phía sau xe buýt ló gầm cùng ánh đèn đỏ phản chiếu xuống mặt đường ướt. Tuy nhiên `person #3` vẫn đứng lộ thiên trước thân xe buýt (`vis=1.00`) và chưa thấy hạt mưa rõ rệt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #12` (`vis=0.94`, cắt mép trái) đều có mask và box chuẩn xác. Riêng `car #7` (`vis=0.18`) chỉ lộ phần gầm và lốp mỏng dưới gầm xe buýt; tùy bài toán có thể cân nhắc lọc bỏ hoặc đánh dấu `occluded` rất nặng vì gần như không thấy thân xe.
- Cần cải thiện kịch bản: Đẩy xe con phía sau lệch sang một bên đầu/đuôi xe buýt để lộ phần thân xe hợp lý hơn thay vì chỉ ló gầm; đặt người đi bộ xuất hiện từ phía đầu/đuôi xe buýt.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)


- Hiện trạng: Sai lệch mạnh về bối cảnh kịch bản: cảnh diễn ra **bên trong hầm đường bộ**, hoàn toàn không có trời mưa hay mặt đường ngoài trời như kịch bản S-01. Xe buýt bị đặt chắn ngang lọt thỏm giữa trụ bê tông bên trái và tường gạch men bên phải, sát tới mức gần như kẹt ngang hầm. `person #3` đi trước bánh sau xe buýt (`vis=1.00`), mặt sàn bóng loáng phản chiếu đèn hầm.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có box và mask sát. `car #2` (`vis=0.03`) chỉ là một vệt rất nhỏ dưới gầm sau bên trái và bị chân người che chồng, visibility quá thấp nên cần lọc bỏ.
- Cần cải thiện kịch bản: Loại bỏ các điểm spawn trong hầm ngầm hoặc dưới mái che khi tạo kịch bản thời tiết đêm mưa; giữ lọc `visibility >= 0.10` cho nhãn xe bị che khuất dưới gầm.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)


- Hiện trạng: Đầu xe buýt trèo lên vỉa hè bên phải sát tòa nhà có dàn nóng điều hòa, còn thân xe nằm ngang chiếm hết hai làn đường; không thấy xe con hay người đi bộ nào khác. Mặt đường ướt nhưng hầu như không thấy vệt mưa, đèn pha chiếu vào thân xe trắng hơi chói. `person #3` vẫn đi lộ thiên phía trước xe buýt (`vis=1.00`).
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) được gán nhãn box và mask chính xác, không sót đối tượng.
- Cần cải thiện kịch bản: Kiểm tra ranh giới lòng đường (lane boundary) để không spawn xe buýt trèo lên lề đường; tăng mật độ xe chạy tự do và người đi bộ xung quanh, đồng thời tạo ca người bị xe buýt che một phần.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)


- Hiện trạng: Cảnh đoạn đường cong, đầu xe buýt chồm thẳng lên thảm cỏ/vỉa hè bên phải sát nhà dân. Mặt đường ở tiền cảnh lộ rõ các đường ghép ô vuông (texture seam) trông giả và thiếu tự nhiên; không thấy vệt mưa rơi và vắng bóng xe khác. `person #3` đi hướng sang trái ngay trước bánh sau xe buýt (`vis=1.00`), vẫn lộ rõ hoàn toàn.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có box và mask sát, chính xác; không có đối tượng bị sót.
- Cần cải thiện kịch bản: Tránh spawn xe buýt ở khúc cua hẹp làm đầu xe leo lên cỏ/vỉa hè; điều chỉnh độ nhám/phản chiếu mặt đường (`wetness`, `puddles`) để giảm lộ lỗi ghép ô vuông của texture Town03.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)


- Hiện trạng: Đoạn đường thẳng có tường gạch bên phải, xe buýt chắn ngang đường với đầu xe chạm mép cỏ/vỉa hè phải. Mặt đường phía trước bị đèn pha chiếu sáng mạnh và lộ rất rõ các ô vuông lặp lại trên bề mặt nhựa đường; không thấy hạt mưa rơi. Chỉ có `person #3` đi phía trước thân xe buýt (`vis=1.00`), không có xe con hay người đi bộ khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có box và mask bám sát đối tượng, không sót nhãn.
- Cần cải thiện kịch bản: Tăng mưa thực tế (particle/streaks) và giảm độ bóng đồng đều để che bớt lỗi ô vuông mặt đường; thêm các xe chạy phía sau/xa và người đi bộ bước ra từ đầu hoặc đuôi xe buýt.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)


- Hiện trạng: Cảnh khu chung cư ban đêm, xe buýt chắn ngang giữa đường rộng hơn nên không bị leo lên vỉa hè phải, nhưng vẫn có vệt ô vuông lặp lại trên mặt đường ướt và thiếu vệt mưa rơi. `person #3` đi ngay trước bánh sau xe buýt (`vis=1.00`), không có che khuất; khung hình không có thêm xe con hay người đi bộ nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có mask và box chính xác, sát viền.
- Cần cải thiện kịch bản: Bổ sung người đi bộ bị khuất một nửa ở mép đầu/đuôi xe buýt và thêm xe con đỗ hoặc di chuyển ở làn bên cạnh để khung hình đúng mật độ kịch bản hơn.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)


- Hiện trạng: Đầu xe buýt nằm sát tường chắn bê tông bên phải, chiếu chùm đèn pha tròn thẳng vào tường trông khá gượng và phi thực tế vì xe không thể rẽ hay di chuyển ngang như vậy sát tường. Phía sau đuôi xe buýt bên trái có một góc đầu xe con (`car #17`) ló ra và dưới gầm sau có vệt gầm xe khác; `person #3` đi trước thân xe buýt (`vis=1.00`), mưa vẫn rất mờ nhạt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chuẩn. `car #17` (`vis=0.27`) lộ rõ một góc đầu xe và đèn pha phía sau đuôi xe buýt — nên giữ làm mẫu xe bị che khuất. Ngược lại `car #7` (`vis=0.02`) chỉ là vệt mảnh sát gầm xe buýt — quá nhỏ để giữ làm nhãn train.
- Cần cải thiện kịch bản: Cấm đặt đầu xe buýt hướng vuông góc sát tường chắn; lọc bỏ nhãn `visibility < 0.10` như `car #7`.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)


- Hiện trạng: Bối cảnh khúc cua có tường chắn giống `1ec8b76a.png` (gần như lặp lại góc cảnh và vị trí chiếc xe thể thao đỏ ở làn bên phải). Đuôi xe buýt hơi chờm qua mép vỉa hè trái; `person #3` đi trước thân xe buýt (`vis=1.00`), bàn chân sau hơi thiếu bóng tiếp xúc nên trông hơi hẫng. Vệt mưa rơi vẫn rất yếu.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #14` (`vis=0.97`) đều có mask và box ôm sát, rõ ràng; không sót nhãn.
- Cần cải thiện kịch bản: Tăng khoảng cách tối thiểu giữa các frame lấy mẫu (sampling distance/time) để tránh trùng lặp vị trí/góc cảnh trên Town03; tăng hiệu ứng mưa và bóng tiếp xúc cho người đi bộ.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)


- Hiện trạng: Lỗi vật lý rõ rệt: bánh sau bên trái của xe buýt bị lún/cắt thẳng vào dải phân cách nâng cao bên trái, trong khi đầu xe hướng thẳng sát vào bức tường chắn bên phải. `person #3` đi sát phía trước bánh trước xe buýt (`vis=1.00`); không có xe con hay người đi bộ phụ nào khác, thiếu vệt mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có box và mask sát phần hiển thị (riêng phần bánh sau bị lún vào dải phân cách được mask cắt theo mép vỉa hè). Tuy nhiên frame có lỗi lún bánh vào dải phân cách không đạt chất lượng mô phỏng.
- Cần cải thiện kịch bản: Kiểm tra va chạm theo toàn bộ footprint hình chữ nhật của xe buýt với lề đường/dải phân cách trước khi chụp frame; đa dạng hóa vị trí xe buýt (nên nghiêng chéo hoặc rẽ tự nhiên thay vì luôn vuông góc tường).

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)


- Hiện trạng: Cảnh đường phố có nhà dân và ghế đá công viên; bánh trước xe buýt chạm sát mép vỉa hè phải. Điểm tích cực là có thêm người đi bộ thứ hai (`person #7`, nữ áo xanh) đứng trên vỉa hè bên phải, tạo sự đa dạng hơn về nhân vật; tuy nhiên cả `person #3` (đi trước bánh trước xe buýt) và `person #7` đều lộ diện 100% (`vis=1.00`), chưa thể hiện tình huống người khuất sau xe buýt. Thiếu xe con khác và vệt mưa rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #7` (`vis=1.00`) đều có bounding box và mask chính xác, tách bạch hai người cạnh nhau rất tốt.
- Cần cải thiện kịch bản: Di chuyển người đi bộ thứ hai vào vùng khuất một phần sau đuôi hoặc trước đầu xe buýt; tăng mật độ xe lưu thông xung quanh.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)


- Hiện trạng: Cảnh đường rộng gần tường gạch và cầu vượt phía xa, rất giống với `5b7d2bfe.png`. Xe buýt nằm ngang đường với bánh trước sát mép vỉa hè phải; `person #3` đi ngang qua trước bánh sau xe buýt (`vis=1.00`). Mặt đường ướt vẫn lộ các ô vuông texture ở tiền cảnh, không thấy hạt mưa rơi và thiếu hoàn toàn xe con/người đi bộ phụ.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có nhãn box và mask sát, đầy đủ.
- Cần cải thiện kịch bản: Bổ sung xe con và người đi bộ bị che khuất một phần phía sau xe buýt; thay đổi góc đặt xe buýt (ví dụ đỗ sát lề phải hoặc đang rẽ) để đỡ lặp bố cục.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)


- Hiện trạng: Đường hai làn hẹp hơn có hàng rào gỗ trắng bên phải; đuôi xe buýt lấn lên vỉa hè trái và đầu xe sát mép vỉa hè phải, bít kín toàn bộ mặt đường. `person #3` đi trước thân xe buýt (`vis=1.00`), không có người khuất sau xe buýt hay xe con nào khác; ánh đèn pha chiếu chói phần giữa đường, vệt mưa hầu như không thấy.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có mask và box ôm sát, không bỏ sót vật thể.
- Cần cải thiện kịch bản: Trên đường hẹp không đặt xe buýt xoay ngang bít hết từ vỉa hè trái sang phải (phi thực tế giao thông), nên để xe buýt đỗ dọc hoặc nghiêng theo làn để người đi bộ băng ngang qua trước/sau đầu xe.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)


- Hiện trạng: Cảnh ngã tư rộng có đèn tín hiệu giao thông (đèn đỏ phía trên bên phải và bên trái, đồng thời có ánh đèn xanh nhỏ xuyên qua kính xe buýt). Bố cục hợp lý hơn ở không gian ngã tư, nhưng xe buýt vẫn chắn ngang vạch dừng, `person #3` đi lộ thiên trước xe (`vis=1.00`), vắng bóng hoàn toàn xe cộ xung quanh và gần như không thấy mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có box và mask chính xác, không sót vật thể.
- Cần cải thiện kịch bản: Thêm xe đang dừng chờ đèn đỏ ở làn đối diện/bên cạnh và cho người đi bộ băng ngang trên vạch kẻ sang đường từ phía bị xe buýt che khuất.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)


- Hiện trạng: Cảnh dưới gầm cầu vượt có kết cấu dầm thép bên trên. Lỗi va chạm: đầu xe buýt bên phải đâm/chạm sát vào trụ bê tông cầu vượt (phần góc kính lái bị trụ cầu che/cắt vào, gương chiếu hậu thò qua bên kia mép trụ). Dưới gầm cầu vượt khô/không có hạt mưa rơi trực tiếp, mặt đường tiền cảnh lộ đường ghép ô vuông. `person #3` đi trước bánh trước (`vis=1.00`), không có xe con nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`, phần đầu bị trụ cầu che nhẹ và mask tách sát theo đường viền trụ) và `person #3` (`vis=1.00`) được gán nhãn chuẩn xác về mặt hình học, nhưng lỗi xe buýt đâm sát trụ cầu làm ảnh kém tự nhiên.
- Cần cải thiện kịch bản: Kiểm tra khoảng cách tới trụ cầu/cột đèn trước khi spawn xe buýt; hạn chế lấy cảnh che mái cầu vượt nếu cần thể hiện thời tiết mưa.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)


- Hiện trạng: Cảnh ngã tư có cầu vượt phía sau, ánh sáng và độ ẩm mặt đường khá tốt nhưng vệt mưa vẫn mờ. Có một sedan xanh đậm (`car #4`) bị đuôi xe buýt che mất gần một nửa phần thân sau — đây là tình huống che khuất xe-xe tương đối tự nhiên. Tuy nhiên `person #3` vẫn đi phía trước xe buýt (`vis=1.00`) chứ chưa xuất hiện người bị xe buýt che khuất.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `car #4` (`vis=0.58`) đều có box và mask bám sát rất tốt. Riêng `car #2` (`vis=0.00`) chỉ là một chấm xanh vài pixel ngay trước lốp sau xe buýt — nhãn lỗi/gần như vô hình, bắt buộc phải lọc bỏ.
- Cần cải thiện kịch bản: Lọc bỏ mọi nhãn có `visibility <= 0.05` hoặc diện tích dưới ngưỡng pixel tối thiểu (như `car #2`); giữ kịch bản có xe khuất một phần như `car #4` và áp dụng tương tự cho người đi bộ.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)


- Hiện trạng: Lại là cảnh **bên trong hầm đường bộ**, sai hoàn toàn với kịch bản đêm mưa ngoài trời. Đuôi xe buýt bên trái bị trụ bê tông lớn che khuất/đâm cắt mất khoảng 14% thân xe, tạo cảm giác xe buýt đỗ chắn ngang hầm bất hợp lý. `person #3` đi ở phía trước bánh trước (`vis=1.00`), không có xe con hay người nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.86`, box cắt đúng tại mép trụ hầm che khuất, mask bám sát phần xe nhìn thấy) và `person #3` (`vis=1.00`) được gán nhãn đúng theo phần hiển thị.
- Cần cải thiện kịch bản: Cấm spawn kịch bản trong hầm đường bộ; đảm bảo kiểm tra va chạm với trụ kết cấu.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)


- Hiện trạng: Cảnh đường phố dưới gầm đường sắt/cầu vượt dầm vàng, đầu xe buýt lấn bánh trước lên vỉa hè bên phải. `person #3` đi bộ ngang qua giữa thân xe buýt (`vis=1.00`), không bị che khuất; hoàn toàn không có xe con hay người đi bộ phụ, thiếu vệt mưa rơi rõ rệt dưới ánh đèn đường.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có box và mask sát, không bỏ sót vật thể.
- Cần cải thiện kịch bản: Chỉnh tọa độ đặt xe buýt để bánh trước không leo vỉa hè; bổ sung thêm xe và người đi bộ (có ca bị che khuất) ở khoảng giữa/sau xe buýt.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)


- Hiện trạng: Lỗi nghiêm trọng nhất trong lô: **bên trong hầm**, một trụ bê tông khổng lồ đâm xuyên cắt đôi thân xe buýt thành hai mảnh tách rời, hoàn toàn phi vật lý; đồng thời `person #3` đứng ngay sát cột trụ trong vùng tối om gần như chìm hẳn vào nền tối (rất khó nhìn bằng mắt thường trong ảnh RGB). Bối cảnh hầm cũng sai lệch với kịch bản đêm mưa.
- Nhận xét nhãn: Do xe buýt bị trụ cắt làm đôi, nhãn `bus #1` (`vis=0.66`) gom cả hai nửa rời rạc thành một bounding box lớn trùm qua cả trụ bê tông ở giữa (gây nhiễu nặng cho detector nếu dùng để train). `person #3` (`vis=1.00`) có mask đúng nhưng quá tối.
- Cần cải thiện kịch bản: Loại bỏ các đoạn đường hầm khỏi danh sách vị trí spawn và thêm kiểm tra va chạm 3D trước khi ghi dữ liệu; loại bỏ frame này khỏi tập huấn luyện.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)


- Hiện trạng: Ảnh có ánh sáng đêm tối tự nhiên và hợp lý nhất trong lô (không bị đèn pha xe ego chiếu lóa mặt đường), bối cảnh ngay tại vạch kẻ sang đường ở ngã tư rất sát chủ đề. Phía trước mũi xe buýt có một xe con màu đỏ (`car #6`) đang bật đèn pha ló ra từ phía sau. Tuy nhiên `person #3` vẫn đi phía trước thân xe buýt (`vis=1.00`) thay vì bị xe buýt che khuất, và mưa rơi vẫn hơi nhẹ.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #6` (`vis=0.46`, lộ nửa đầu xe phía trước mũi xe buýt) đều có box và mask rất tốt. Tuy nhiên `car #2` (`vis=0.00`) là một chấm xanh 1–2 pixel sát lốp sau xe buýt — cần lọc bỏ.
- Cần cải thiện kịch bản: Giữ cấu hình ánh sáng và bối cảnh vạch sang đường như frame này làm chuẩn; đặt thêm người đi bộ đang ló nửa người từ phía sau/trước đầu xe buýt và lọc bỏ nhãn `vis < 0.05`.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)


- Hiện trạng: Bối cảnh dưới gầm cầu vượt dầm vàng gần giống `b5167bd2.png` (góc hơi lùi lại). Bánh trước xe buýt chạm sát mép vỉa hè phải; mặt đường tiền cảnh vẫn lộ rõ đường ghép ô vuông và không thấy mưa rơi. `person #3` đi phía trước thân xe buýt (`vis=1.00`). Ở tít phía xa dọc con đường dưới cầu vượt có một xe con rất nhỏ (`car #4`).
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chuẩn. `car #4` (`vis=1.00`) tuy không bị che khuất nhưng nằm quá xa nên kích thước chỉ khoảng vài pixel — cần cân nhắc lọc theo kích thước bounding box tối thiểu (ví dụ `< 15×15 px` hoặc `< 20×20 px`) tùy mục tiêu model.
- Cần cải thiện kịch bản: Giảm trùng lặp vị trí dưới cầu vượt; đặt xe con lại gần hơn hoặc tạo tình huống người đi bộ khuất sau xe buýt.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)


- Hiện trạng: Lỗi va chạm và ánh sáng nặng: bên trái là vách tường nghiêng/cửa hầm cắt phăng khoảng 20% phần đuôi xe buýt, bên phải đầu xe buýt sát vách tường chắn sáng rực ánh đèn pha. `person #3` đứng sát mép tường tối ở bánh sau, gần như tối đen khó phân biệt với lốp và nền tường ngoài đôi giày được đèn hắt sáng; không có xe khác, không thấy mưa.
- Nhận xét nhãn: `bus #1` (`vis=0.80`) có mask và box cắt đúng phần còn lại bên ngoài vách tường; `person #3` (`vis=1.00`) có mask chính xác dù trong ảnh RGB cực tối. Dù vậy ảnh bị lỗi xe buýt đâm xuyên tường nên không đạt yêu cầu mô phỏng.
- Cần cải thiện kịch bản: Cấm spawn tại khu vực cửa hầm/tường hẹp; kiểm tra collision và bổ sung nguồn sáng môi trường/đèn đường hợp lý để người đi bộ không mất hoàn toàn chi tiết (trừ khi cố ý tạo ca low-light hợp lệ ngoài trời).

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)


- Hiện trạng: Cảnh khu nhà cao tầng gần giống `6274601d.png`, xe buýt nằm chắn ngang lòng đường (đuôi hơi vươn nhẹ, mặt đường ướt thiếu hạt mưa rơi). Điểm tốt là có thêm người đi bộ thứ hai (`person #29`, nam mặc áo caro đứng quay lưng trên vỉa hè phải), giúp tăng đa dạng nhân vật; tuy nhiên `person #3` vẫn đi lộ thiên trước mũi xe buýt (`vis=1.00`) và `person #29` chỉ đứng yên trên lề chứ không băng qua đường hay bị che khuất. Không có xe con nào trong khung hình.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #29` (`vis=1.00`) đều có bounding box và mask rất sát, không bỏ sót nhãn.
- Cần cải thiện kịch bản: Cho người đi bộ phụ di chuyển xuống lòng đường ở phía bị xe buýt che một phần; thêm xe chạy ở làn bên cạnh và tăng cường hiệu ứng mưa.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)


- Hiện trạng: Cảnh ngã tư có đèn giao thông (đèn xanh bên trái, đèn đỏ phía trên) và dải phân cách nâng cao bên trái. Đầu xe buýt chạm sát cột đèn và mép vỉa hè phải, phần sau sát dải phân cách. Có ánh đèn hậu đỏ phản chiếu dưới gầm sau xe buýt nhưng chiếc xe con phía sau đã bị che kín hoàn toàn. `person #3` đi trước bánh sau (`vis=1.00`), mặt đường ướt nhưng chưa thấy hạt mưa rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có box và mask sát; chiếc xe con phát ra ánh đèn đỏ phía sau bị che 100% (`visibility = 0.0`) nên không có box trên ảnh là hợp lý.
- Cần cải thiện kịch bản: Dịch xe buýt lệch một chút khỏi cột đèn và để người đi bộ ló ra từ phía trước/sau đầu xe buýt; cho xe con phía sau lệch góc nhẹ để tạo tình huống bị che một phần (`vis ~ 0.3–0.6`).

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)


- Hiện trạng: Bối cảnh sát tường chắn bên phải lặp lại rất giống `659549ba.png`, đầu xe buýt gần như đâm thẳng vào tường chắn làm đèn pha rọi thành đốm trắng gắt trên tường, bánh trước chạm lề. `person #3` đi trước bánh trước (`vis=1.00`), dưới gầm đuôi xe buýt ló ra một phần gầm và lốp xe con bị che khuất, lộ ít ánh đèn đỏ; không thấy vệt mưa rơi rõ và mặt đường vẫn hơi lộ ô vuông texture.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) chính xác. `car #2` (`vis=0.09`) chỉ lộ phần gầm và lốp mỏng dưới đuôi xe buýt, visibility dưới 10% nên rất dễ gây nhiễu nếu giữ nguyên làm nhãn huấn luyện mà không lọc.
- Cần cải thiện kịch bản: Không đặt xe buýt đối diện sát tường chắn; lọc các nhãn `visibility < 0.15` và thay đổi góc xe buýt/vị trí người đi bộ để có ca che khuất thật sự.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: 
- Tình huống còn thiếu: 
- Đề xuất kịch bản cho lần chạy sau: 
- 3 vấn đề lặp lại nhiều nhất:
  1. **Sai bản chất tình huống che khuất & lặp lại nhân vật/bố cục:** Cả 30/30 ảnh đều dùng đúng một mẫu người đi bộ (`person #3`, đồ kaki) đi bộ lộ thiên **phía trước** thân xe buýt (`vis=1.00`), trong khi xe buýt luôn quay ngang 90° từ trái sang phải ở khoảng cách gần như cố định — hoàn toàn không có frame nào thể hiện người đi bộ bị xe buýt che khuất một phần rồi bất ngờ bước ra.
  2. **Lỗi va chạm hình học khi spawn xe buýt (clipping/leo vỉa hè):** Nhiều ảnh đặt xe buýt cắt xuyên qua cây (`097fbf54`), đâm xuyên trụ hầm (`ba18d40f`), cắt qua cửa hầm/tường (`aa16401a`, `dc597ecd`), kẹt sát trụ cầu/tường chắn (`a126bc19`, `659549ba`, `f49a4e3a`), hoặc lún/leo bánh lên vỉa hè và dải phân cách (`2b359456`, `506e3c94`, `72f550e0`, `e2d4c819`).
  3. **Sai lệch thời tiết/bối cảnh & nhiễu nhãn visibility cực thấp:** Mưa mức 42 hầu như không nhìn thấy hạt mưa rơi trong ảnh (chỉ thấy mặt đường ướt lộ ô vuông texture), thậm chí có 4 ảnh sinh nhầm vào trong hầm (`40394169`, `aa16401a`, `ba18d40f`, `dc597ecd`); về nhãn, nhiều xe con bị che gần như hoàn toàn dưới gầm xe buýt vẫn được xuất box với `vis = 0.00–0.09` (`2b359456`, `40394169`, `659549ba`, `a3cc7d29`, `cac46a37`, `f49a4e3a`).
- Tình huống còn thiếu:
  - Người đi bộ thực sự **bị xe buýt che khuất một phần** (`visibility` 0.2–0.7) đang bước ra từ phía trước mũi hoặc sau đuôi xe buýt (nhất là trẻ em, người đi xe đạp/xe máy, người mặc áo mưa tối màu).
  - Sự đa dạng về góc nhìn xe buýt (đỗ chéo, đỗ dọc sát lề đường cùng chiều/ngược chiều) và đa dạng loại hình giao thông đông đúc hơn (40 xe / 20 người theo kịch bản nhưng thực tế đa số ảnh chỉ có 1 xe buýt + 1 người, không có xe hai bánh hay nhiều người qua đường cùng lúc).
  - Hiệu ứng mưa nặng thực tế (vệt mưa rơi trước ánh đèn pha, vũng nước, màn sương/mờ kính lái) và bối cảnh đường phố châu Á/Việt Nam (ngõ hẹp, xe đỗ dày, giờ tan tầm).
- Đề xuất kịch bản cho lần chạy sau:
  - **Vị trí & va chạm:** Loại bỏ các waypoint trong hầm và dưới mái che; bắt buộc kiểm tra collision 3D và khoảng trống lề đường cho xe buýt, cho phép xe buýt đỗ dọc hoặc nghiêng 20°–60° theo làn đường thay vì chỉ xoay ngang 90° bít hết đường.
  - **Người đi bộ & che khuất:** Tăng đa dạng ngoại hình/chiều cao/trang phục (kể cả trẻ em) cho người đi bộ; đặt người đi bộ chính xuất phát từ phía khuất (mũi hoặc đuôi xe buýt) băng qua đường ở các pha `visibility` 0.2, 0.5, 0.8 để tạo chuỗi frame che khuất đúng mục tiêu S-01.
  - **Thời tiết, ánh sáng & hậu xử lý nhãn:** Tăng `precipitation` lên 65–80 và `fog_density` ~20–30, giảm độ chói đèn pha xe ego để giữ chi tiết đêm mưa và giảm lộ ô vuông mặt đường; khi xuất `objects.json` cần lọc bỏ các box mảnh vụn có `visibility < 0.10` (hoặc `< 0.15`) và kích thước quá nhỏ (`< 15×15 px`).
