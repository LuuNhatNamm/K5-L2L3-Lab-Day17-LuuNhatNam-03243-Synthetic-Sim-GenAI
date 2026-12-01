# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Ảnh thứ hai của mỗi cặp là [nhãn mô phỏng](../labels_carla/README.md).

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Xe buýt chắn ngang giữa hai dãy nhà. Người ở giữa lệch phải, thấy toàn thân. Mặt đường có phản sáng nhẹ, chưa thấy mưa rõ.
- Nhận xét nhãn: Box và mask bus #1, person #3 bám hình nhìn thấy. Không thấy xe con đủ rõ để yêu cầu box ở frame này.
- Cần cải thiện kịch bản: Thêm một xe con dừng lệch trái và thử tăng độ ướt mặt đường để tách ca đêm mưa khỏi ca chỉ có đèn đường.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Tán cây che góc trên trái xe buýt. Người ở gần đầu xe bên phải, đèn phản chiếu rõ trên nền sát tường.
- Nhận xét nhãn: Mask bus bỏ phần tán cây che, visibility 93,8%. Box person bao toàn thân. Giữ cả hai nhãn.
- Cần cải thiện kịch bản: Giữ một biến thể có cây che xe. Dời điểm đỗ để bánh sau nằm đúng phần đường và thêm frame lúc người vừa ló ở đầu xe.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Cột đèn và các làn trống làm bố cục thoáng. Người đi trên vạch vàng, xe buýt ngang đường. Dấu hiệu mưa còn nhẹ.
- Nhận xét nhãn: Mask người tách được khỏi thân bus dù hai box chồng nhau. Box của cả hai đối tượng phù hợp phần nhìn thấy.
- Cần cải thiện kịch bản: Chạy thêm tại cùng vị trí với xe con dừng ở làn cạnh và lấy một frame trước khi người đến vạch giữa đường.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Cây tiền cảnh che đuôi bus, người còn sát mép vỉa hè trái. Xe con đỏ thấy rõ bên phải ở khúc cua.
- Nhận xét nhãn: Giữ bus #1, person #3 và car #16. Mask bus có phần khuyết ở cây. Xe đỏ có box riêng, phù hợp ảnh.
- Cần cải thiện kịch bản: Lấy chuỗi người bước từ vỉa hè xuống làn. Giữ xe đỏ ở làn cua để kiểm cảnh có cả xe con và người bắt đầu cắt ngang.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Bus rất lớn, sát mép trái và gần dãy chậu cây phía phải. Người gần giữa khung, mặt đường có vùng bóng loang.
- Nhận xét nhãn: Giữ bus và person. Car #4 chỉ còn một dải 77 × 5 px, visibility 1,2%. Đề xuất đưa vào diện lọc vì khó nhận ra từ RGB.
- Cần cải thiện kịch bản: Lùi xe quan sát để giảm tỷ lệ bus trong khung và đổi điểm dừng để một phần xe con lộ rõ ngoài gầm.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Người bước sang phải sau khi qua giữa làn, bên cạnh hàng rào và nhà thấp. Đường tối, ít phản chiếu.
- Nhận xét nhãn: Giữ hai nhãn. Mask người tách khỏi bus ở vùng chân, không cần gộp hai box.
- Cần cải thiện kịch bản: Cho người xuất phát từ phía đối diện ở một lần chạy khác. Tăng độ ướt để rõ khác biệt với mặt đường khô.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Bus chắn ngang gần dãy nhà gạch. Có xe xanh ở rìa trái và một mảng xe lộ ở dưới thân bus.
- Nhận xét nhãn: Car #12 bị cắt mép nhưng còn rõ. Car #7 chỉ thấy 18,3%, nên gắn cờ rà tay. Bus và người chính có mask tách riêng.
- Cần cải thiện kịch bản: Giữ xe ở mép ảnh làm ca cắt khung. Dịch xe sau bus để thu các mức lộ dần thay vì chỉ thấy khe dưới gầm.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Trong hầm, cột lớn phía trái và đèn tường bên phải. Mặt đường phản chiếu mạnh. Người nằm trong vùng tối sát cột.
- Nhận xét nhãn: Bus và person nhận ra được. Car #2 chỉ 38 × 9 px và thấy 3,1%, nên lọc khỏi tập box thông thường.
- Cần cải thiện kịch bản: Tách ca trong hầm thành nhóm riêng, đồng thời lấy khung ở cửa hầm nơi ánh sáng chuyển dần và người vẫn nhìn được.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Bus ở đoạn phố cạnh tòa nhà mặt trắng. Người gần vạch làn bên phải, thân xe sáng và nền ít xe khác.
- Nhận xét nhãn: Box người và bus phủ đúng đối tượng. Phần nền sáng sau xe nằm ngoài mask, nên giữ hai nhãn.
- Cần cải thiện kịch bản: Thử giảm độ chói của nền trắng hoặc đổi hướng xe quan sát, rồi thêm một xe con ở khúc cua phía trái.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong khu dân cư, người gần bánh sau bus ở nửa trái. Vệt phản sáng yếu, khó xác nhận đang mưa.
- Nhận xét nhãn: Giữ person #3 và bus #1. Mask người theo dáng bước chân, tách khỏi bánh xe ngay phía sau.
- Cần cải thiện kịch bản: Đặt bus theo hai góc khác nhau trên đường cong và ghi thêm khung lúc người chưa vượt khỏi đầu hoặc đuôi xe.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường có tường gạch và cột đèn phía phải, mặt đường sáng loang. Người nhỏ hơn các cảnh bus ở gần nhưng vẫn rõ dáng.
- Nhận xét nhãn: Person #3 có box 38 × 115 px, thấy toàn thân. Giữ box này để có mẫu ở kích thước nhỏ hơn. Bus mask hợp lý.
- Cần cải thiện kịch bản: Tăng khoảng cách camera theo các mức 12, 16 và 20 m để có thêm mẫu người nhỏ theo khoảng cách.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt chiếm phần lớn khung, người ở phía trái vạch giữa, phía sau là dãy cửa cuốn. Không có xe con thấy rõ.
- Nhận xét nhãn: Người và bus đều nên giữ. Box người bao đủ đầu và chân dù chồng lên vùng bánh sau của bus.
- Cần cải thiện kịch bản: Dịch bus xa hơn trong một biến thể và cho xe con xuất hiện ở phần đường bên phải để tăng độ đa dạng khoảng cách.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đèn đường tạo quầng, có đốm sáng mạnh trên tường phải. Người ở nửa phải, xe khác chỉ ló một phần phía trái bus.
- Nhận xét nhãn: Car #2 rất mỏng, visibility 2,8%, đề xuất lọc. Car #17 thấy 26,5%, nên kiểm tay. Giữ bus và người chính.
- Cần cải thiện kịch bản: Giảm chói tường trong một lần chạy, dịch xe sau bus sang trái đủ để lộ thêm thân và bánh.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Người băng qua bên trái tâm ảnh. Xe đỏ ở mép phải và có đèn chiếu trên đường. Bus nằm ngang gần giữa.
- Nhận xét nhãn: Giữ car #14 vì phần xe còn lại dễ nhận biết, dù box chạm mép phải. Giữ bus và person.
- Cần cải thiện kịch bản: Thêm một chuỗi xe đỏ chạy từ ngoài khung vào trong khung để so nhãn ở sát mép và khi đã nhìn đủ thân.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Bus gần tường đá phải. Người đứng gần bánh trước, mặt đường phản sáng ở giữa làn và ít giao thông khác.
- Nhận xét nhãn: Box người ở rìa tiện đối chiếu đầu bus nhưng vẫn nằm trọn khung. Mask bus và người tách rõ.
- Cần cải thiện kịch bản: Lấy thêm frame sớm hơn 0,5 và 1 giây để phân biệt lúc người còn sát lề và lúc đã xuống làn.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Có hai người rõ ở nửa phải. Một người đi sát đầu bus, người áo xanh đứng trên vỉa hè cạnh ghế.
- Nhận xét nhãn: Hai box person #3 và #7 là hai cá thể riêng, đều gần 100% visibility. Giữ cả hai và nhãn bus.
- Cần cải thiện kịch bản: Cho người trên vỉa hè đi ngược hướng hoặc đứng yên theo hai lần chạy riêng, giữ một người chính băng qua.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Bus đặt chếch nhẹ bên tường gạch. Người đi gần vạch vàng phía trái và nằm trước phần bánh sau.
- Nhận xét nhãn: Mask người tách khỏi bánh sau và box ôm dáng người. Bus #1 thấy gần trọn, không có box xe con nhìn thấy.
- Cần cải thiện kịch bản: Cho bus dừng với hai góc lệch ±15° quanh vị trí hiện tại và thêm một người ló từng phần từ đuôi xe.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt lớn ở đoạn có hàng rào sáng và mũi tên trên đường. Người mặc đồ sẫm vẫn rõ trên mặt đường sáng.
- Nhận xét nhãn: Person #3 có box 52 × 163 px, thuộc nhóm người lớn trong khung. Mask bus tách được khỏi thân người.
- Cần cải thiện kịch bản: Lấy thêm ảnh người ở xa hơn và đổi màu trang phục để tránh lặp một kiểu người gần camera.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có đèn đỏ. Người nhìn nghiêng rất hẹp ở giữa phải, nền đường tương đối trống.
- Nhận xét nhãn: Box person rộng 27 px nhưng cao 126 px và thấy toàn thân. Giữ, vì dáng nhìn nghiêng hẹp không phải nhãn vụn.
- Cần cải thiện kịch bản: Cho xe con dừng đèn đỏ ở làn cắt ngang. Thu cả dáng nhìn nghiêng và dáng quay chéo người về phía camera.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới cầu, dầm và đèn sáng phản lên xe. Người ở bên phải gần cột, không thấy tín hiệu mưa rõ trong khung.
- Nhận xét nhãn: Mask bus không tô lên cột bên phải. Person còn trọn dáng và có box riêng. Giữ hai nhãn.
- Cần cải thiện kịch bản: Bổ sung frame ở vùng sáng và vùng tối của cùng nhịp cầu, giữ vị trí người để kiểm ảnh hưởng của tương phản.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Xe xanh bật đèn ló ra ở bên trái bus, người gần vạch vàng trái. Phản sáng mạnh trên nền gần đầu xe xanh.
- Nhận xét nhãn: Giữ car #4 vì thấy được phần đầu xe dù visibility 58%. Car #2 chỉ 6 × 2 px và thấy 0,1%, đề xuất loại.
- Cần cải thiện kịch bản: Giữ biến thể có đèn pha nhưng dịch xe xanh ra thêm một phần thân. Lấy thêm mẫu khi xe chỉ ló từng mức.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cột trong hầm che một phần đuôi bus. Người ở vùng đèn sáng bên phải, mặt đường có ranh giới sáng tối rõ.
- Nhận xét nhãn: Bus thấy 86,2%, mask bỏ vùng bị cột chắn. Giữ box người và phần bus còn thấy được.
- Cần cải thiện kịch bản: Dịch người về sát ranh vùng tối và lấy một khung lúc người vừa ra khỏi cột, giữ cùng góc camera để đối chiếu.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Khung dưới cầu khá sáng, thấy rõ cửa xanh và dãy nhà gạch. Người ở giữa làn, bối cảnh giống đêm có đèn hơn mưa rõ.
- Nhận xét nhãn: Mask người ôm dáng và không lẫn thân xe tại vùng hai box giao nhau. Giữ hai nhãn.
- Cần cải thiện kịch bản: Giảm ánh sáng dưới cầu hoặc thu tiếp một góc ngoài trời cùng mức mưa để tránh cả lô dựa vào ánh sáng mái che.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cột giữa ảnh chia bus thành hai phần. Người là bóng tối gần chân cột, khó nhận ra khi chỉ xem RGB.
- Nhận xét nhãn: Bus visibility 66%, mask ngắt ở cột dù rectangle bao cả hai phần. Person báo 100% theo hình học nhưng tương phản thấp, nên đánh dấu ca khó.
- Cần cải thiện kịch bản: Giữ mẫu tương phản thấp, lấy thêm frame người lệch cột một bước và thêm bản có đèn chiếu nhẹ để đối chiếu.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Cảnh tối có vạch sang đường và nền xa hơi mờ. Người gần đầu bus, có xe đỏ ló phía sau bên phải.
- Nhận xét nhãn: Giữ car #6 vì phần thân 57 × 36 px còn nhận ra được. Car #2 chỉ 3 × 3 px và thấy 0,2%, đề xuất loại.
- Cần cải thiện kịch bản: Thu thêm khung người đi theo đúng vạch và khung xe đỏ lộ dần. Giữ điều kiện trời tối để so với lô sáng hơn.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới cầu nhiều đèn, mặt đường có mảng phản chiếu. Người ở giữa khung, có xe rất xa phía trái.
- Nhận xét nhãn: Car #4 báo visibility 100% nhưng box chỉ 9 × 4 px, nên lọc theo kích thước. Giữ bus và person.
- Cần cải thiện kịch bản: Thu cặp ảnh có xe con ở gần hơn trong cùng làn trái. Giảm bớt đèn trần ở một biến thể để đa dạng mức sáng.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Mảng tường trái che đuôi bus. Người sát vùng tối cạnh tường, nền đường sẫm và có một vệt phản sáng.
- Nhận xét nhãn: Giữ bus vì mask tách khỏi tường, visibility 79,7%. Person có box 29 × 131 px nhưng khó nhìn bằng mắt, nên gắn cờ tương phản thấp.
- Cần cải thiện kịch bản: Lấy một chuỗi người bước từ bóng tường ra vùng đèn và giữ các khung trước, trong, sau lúc xuất hiện.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Người chính ở gần đầu bus bên phải. Có thêm người trên vỉa hè sát rìa phải, bối cảnh nhà cao tầng.
- Nhận xét nhãn: Giữ hai person riêng. Person #29 còn đủ dáng, box 40 × 92 px dù ở rìa. Mask không gộp với người gần camera.
- Cần cải thiện kịch bản: Cho người ở vỉa hè tiến vào khung thêm vài bước và đổi thời điểm người chính băng qua để có thêm bố cục hai người.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Bus gần ngã tư, người trước bánh sau bên trái. Đèn đường hắt sáng trên mái bus và mặt đường, không thấy nhiều xe.
- Nhận xét nhãn: Box person bám bóng người hẹp trước bánh, mask bus tách riêng. Giữ cả hai nhãn.
- Cần cải thiện kịch bản: Giữ ngã tư nhưng thêm xe chờ ở đường cắt và thu thêm lúc người mới ló khỏi đuôi bus.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Tường phải có vùng đèn pha chói, người gần bánh trước bus. Nửa trái còn đường trống, không thấy xe con rõ.
- Nhận xét nhãn: Car #2 chỉ là dải 81 × 11 px dưới đuôi bus, thấy 9,4%, nên đưa vào diện lọc. Giữ bus và person.
- Cần cải thiện kịch bản: Giảm chói đèn trên tường hoặc đổi góc chiếu. Dời xe con lệch đuôi bus để thân lộ hơn ở lần chạy sau.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: 1. Bố cục lặp: 30/30 ảnh có bus #1 nằm ngang đường chiếm phần lớn khung và person #3 có visibility từ 99,9% trở lên. 2. Ánh sáng đêm và đường phản chiếu thể hiện khá rõ ở nhiều ảnh, nhưng mưa khó xác nhận bằng mắt ở nhiều khung. Các ảnh trong hầm có điều kiện chiếu sáng khác đường ngoài trời. 3. Chỉ 10/30 ảnh có ít nhất một box car. Một số box là vệt rất mỏng hoặc rất nhỏ, như ảnh 21 (6 × 2 px) và ảnh 26 (9 × 4 px).
- Tình huống còn thiếu: Thiếu chuỗi người vừa ló từ sau đầu hoặc đuôi bus đến lúc thấy toàn thân, ca nhiều người có mức che khác nhau, và xe con thấy rõ trong nhiều vị trí. Cần thêm cảnh đường ngoài trời có mưa nhìn thấy rõ, luồng xe đông hơn và nhiều góc đặt bus.
- Đề xuất kịch bản cho lần chạy sau: Giữ Town03 và cấu hình camera của S-01 làm mốc. Chạy thêm ít nhất ba seed và chia mẫu theo ánh sáng, mật độ xe trong khung và mức che người. Lấy chuỗi khung trước, trong và sau khi người băng qua. Chạy thử mưa 42 và 65 với độ ướt khác nhau, rồi xem RGB trước khi sinh lô. Đề xuất thử lọc box car có cạnh ngắn dưới 10 px hoặc visibility dưới 10%, rà tay vùng 10–30% và ghi số box bị loại. Đây là ngưỡng thử nghiệm cho lô này.
