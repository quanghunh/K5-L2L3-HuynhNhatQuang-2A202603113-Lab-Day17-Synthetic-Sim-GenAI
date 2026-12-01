# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Chập tối, chỉ có đèn đường; mặt đường gần như khô, không thấy hạt mưa hay vũng nước, chỉ hơi mờ sương → chưa đạt "mưa 42". Xe buýt nằm ngang chặn cả hai làn, ước tính chỉ cách ~5,8 m (box rộng 579 px với FOV 90°) – gần hơn yêu cầu 10–12 m. Một người áo kaki đi ngang trước xe buýt, giữa hai bánh, không bị che. Không thấy xe con nào.
- Nhận xét nhãn: Mask bus và person bám sát viền, box bus có tính cả gương chiếu hậu – chấp nhận. Giữ cả 2 nhãn. 14 car còn lại đều bbox null, visibility 0 → loại khỏi tập train.
- Cần cải thiện kịch bản: Tăng precipitation lên ~80, precipitation_deposits/wetness ~70 để thấy mặt đường ướt; lùi xe buýt ra đúng 10–12 m.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đèn đường trên cao; một cây thông mọc xuyên qua thân xe buýt (tán cây nằm trong cửa sổ, gốc cây lòi dưới gầm) – lỗi spawn chồng lên cây, rất không thật. Đuôi xe buýt chồm lên vỉa hè trái. Người đứng sát bánh trước. Không thấy mưa.
- Nhận xét nhãn: Mask bus đã trừ phần lá che (vis 0.94) nhưng viền lởm chởm do hai vật xuyên nhau; box person sát. 39/41 object không thấy (bbox null). Nên loại ảnh này hoặc gắn cờ lỗi hình học, không đưa vào train.
- Cần cải thiện kịch bản: Bật kiểm tra va chạm khi spawn xe buýt (try_spawn_actor + bỏ điểm chồng lên static mesh), chỉ lấy waypoint thuộc lane Driving.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư có đèn tín hiệu và cột đèn; xe buýt nằm giữa giao lộ (~5,9 m), người băng qua phía trước, nổi rõ trên nền thân xe trắng. Mặt đường khô, có sương mờ nhẹ; viền xe buýt bị bloom phát sáng. Không có xe nào khác dù mật độ yêu cầu 40 xe.
- Nhận xét nhãn: Bus và person sát vật, không thấy vật nào thiếu nhãn (lô chỉ 7 object). Giữ cả 2.
- Cần cải thiện kịch bản: Bố cục tốt; cần thêm mưa nhìn thấy được và cho vài xe dừng chờ ở ngã tư để có mật độ thật.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Tối hơn các ảnh khác (độ sáng TB ~72); thân cây che phần đuôi xe buýt; xe buýt chồm lên lề trái. Người đứng ở phía đuôi xe sát vỉa hè chứ không băng giữa đường. Xa bên phải có một xe con đỏ, có vệt đèn phản chiếu trên mặt đường (ướt nhẹ, nhưng vẫn không thấy mưa rơi).
- Nhận xét nhãn: car#16 box 129×39 sát xe đỏ; bus vis 0.93 đã trừ đúng thân cây; person sát. Giữ cả 3, nên bật occluded cho bus.
- Cần cải thiện kịch bản: Giữ làm ca "cây che xe buýt"; nên đặt người chính ra giữa làn đúng kịch bản băng qua.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt rất gần (~4,7 m, box rộng 713 px chiếm gần hết khung); bánh trước leo lên vỉa hè/bồn hoa nên xe bị nghiêng. Sau đầu xe có một vật màu đỏ trông như xe tải nhỏ nhưng không có nhãn – cần kiểm tra. Đường khô, không mưa.
- Nhận xét nhãn: car#4 chỉ 55 px, vis 0.01, box 77×5 (vạch mảnh dưới gầm) → lọc. Bus và person sát. Kiểm tra lại vật đỏ sau đầu xe có phải xe bị thiếu nhãn không.
- Cần cải thiện kịch bản: Lùi xe buýt ra 10–12 m và ép nằm trên mặt đường, không cho bánh leo lề.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Tối (~73), khu nhà thấp; xe buýt ngang đường ~5,4 m, người băng qua ngay trước bánh trước. Đường khô, không vệt phản chiếu, không thấy mưa. Không có xe khác.
- Nhận xét nhãn: Mask bus và person sát; tách người khỏi nền xe buýt tốt. Giữ cả 2.
- Cần cải thiện kịch bản: Thêm wetness để mặt đường phản chiếu đèn; thêm người thứ hai khuất sau xe buýt như kịch bản yêu cầu.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Có một Tesla đỗ bên trái, đèn tín hiệu đỏ phía xa, vệt đèn đỏ hắt trên mặt đường (có cảm giác ướt); người băng qua trước xe buýt. Khớp ý "một xe con phía trước" hơn các ảnh khác.
- Nhận xét nhãn: car#12 (vis 0.94) sát. car#7 vis 0.18, box 82×18 chỉ là dải đèn pha lọt dưới gầm xe buýt → lọc (hoặc giữ kèm occluded nếu muốn dạy ca bị che gần hết). Bus, person sát.
- Cần cải thiện kịch bản: Giữ ảnh; chỉ cần đẩy mưa lên để thấy hạt mưa/vũng nước.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh trong hầm/đường ngầm có mái, đèn huỳnh quang trắng; mặt đường có vũng nước phản chiếu rõ – nhưng mưa trong hầm là vô lý. Đuôi xe buýt cắm vào cột bê tông bên trái (chồng hình). Người đứng trước bánh sau.
- Nhận xét nhãn: car#2 185 px, vis 0.03, box 38×9 → lọc. Bus và person sát.
- Cần cải thiện kịch bản: Loại các spawn point trong hầm/dưới mái khi chạy kịch bản mưa; bắt va chạm với cột.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Phố có nhà trắng nhiều tầng; bánh trước xe buýt lên lề, đầu xe sát nhà; người băng qua phía trước; mặt đường có vệt phản chiếu đèn. Vẫn là cùng mẫu người áo kaki như các ảnh trước.
- Nhận xét nhãn: Bus và person sát; 6/8 object không thấy → bỏ. Giữ 2 nhãn.
- Cần cải thiện kịch bản: Random blueprint người đi bộ (giới tính, tuổi, quần áo) thay vì luôn dùng một mẫu.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Tối (~70), đường cong ngoại ô có cỏ; xe buýt đè lên mép cỏ. Người áo tối đi trước bánh sau, màu áo lẫn với phần đen thân xe → ca khó có ích. Không xe khác (5 object).
- Nhận xét nhãn: Mask person vẫn sát kể cả phần lẫn màu với bánh xe; giữ. Bus sát.
- Cần cải thiện kịch bản: Tăng mật độ xe ở khu này; thêm mưa và mặt đường ướt.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Ban đêm, thời tiết khô, thấy được một người trước đứng trước xe buýt
- Nhận xét nhãn: Mask sát người và xe buýt
- Cần cải thiện kịch bản: cần thiện thông số trời mưa cao hơn

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt rất gần (~4,9 m), đầu xe ra gần mép phải; người đi qua chồng lên bánh sau. Đường khô, sương nhẹ làm cảnh xám. 36 object nhưng chỉ 2 thấy được.
- Nhận xét nhãn: Mask person tách đúng khỏi bánh xe phía sau; box sát. Giữ.
- Cần cải thiện kịch bản: Lùi xe buýt ra 10–12 m; spawn xe khác trong tầm nhìn camera.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đầu xe buýt chạm vào tường đá, đèn pha hắt lên tường thành đốm lóa; đèn đường; quanh nắp cống có vệt ướt. Người băng qua giữa xe.
- Nhận xét nhãn: car#17 (23×29, vis 0.27) khuất sau đuôi xe buýt – sát ngưỡng 20 px, giữ kèm occluded hoặc lọc; car#2 (80×6, vis 0.03) → lọc. Bus, person sát.
- Cần cải thiện kịch bản: Không cho đầu xe buýt đâm vào tường; chừa khoảng trống hai đầu xe.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Một xe đỏ đỗ bên phải, bị cắt ở mép ảnh; người băng qua trước bánh sau; cột đèn sát đuôi xe buýt. Đường khô.
- Nhận xét nhãn: car#14 (vis 0.97) sát nhưng bị cắt mép → nên gắn truncated. Bus, person sát. Giữ cả 3.
- Cần cải thiện kịch bản: Ảnh tốt về bố cục; chỉ thiếu mưa.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Người đứng ngay đầu xe buýt sát bánh trước – đúng vị trí nguy hiểm (sắp bước ra). Đầu xe gần tường đá. Có mảng sẫm trên đường giống vết ướt nhưng không có mưa rơi. 43 object, chỉ 2 thấy.
- Nhận xét nhãn: Bus, person sát. Giữ.
- Cần cải thiện kịch bản: Thêm các frame người ló nửa người ra từ đầu xe (visibility 0.3–0.7) – kịch bản hiện chưa có.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Có 2 người: #3 (áo kaki) trước bánh trước và #7 (nữ, áo xanh lá) đứng trên vỉa hè cạnh ghế đá – là ảnh đa dạng ngoại hình nhất. Lối đi được chiếu sáng. Đường khô.
- Nhận xét nhãn: Cả 2 box/mask sát; #7 không băng qua đường nhưng vẫn là person hợp lệ. Giữ.
- Cần cải thiện kịch bản: Nên có thêm người khác giới/tuổi như #7 ở các ảnh khác.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Xe buýt gần (~5,1 m), người ở phía đuôi xe trước bánh sau; mặt đường khô, có vết loang tối. Nền tường gạch đỏ, không xe khác (3 object).
- Nhận xét nhãn: Bus, person sát. Giữ.
- Cần cải thiện kịch bản: Thêm xe trong cảnh; đổi seed/bản đồ để nền bớt lặp.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt gần nhất lô (~4,6 m, box 726 px); người băng qua giữa thân xe; có vạch mũi tên rẽ, hàng rào, cây. Đường khô, sáng.
- Nhận xét nhãn: Bus, person sát. Giữ.
- Cần cải thiện kịch bản: Lùi khoảng cách xe buýt; thêm mưa.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư, đèn đỏ; người băng qua trước xe buýt; mặt đường có vệt bóng nhưng không thấy mưa. Không xe nào dừng chờ đèn.
- Nhận xét nhãn: Box person hẹp (27×126) do dáng đứng nghiêng, mask vẫn sát; giữ. Bus sát.
- Cần cải thiện kịch bản: Thêm xe dừng chờ đèn ở ngã tư để có mật độ.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới đường sắt trên cao (có mái kết cấu), cột bê tông sau đầu xe buýt; người cạnh bánh trước. Nếu đang mưa thì dưới mái không nên ướt – không hợp lý.
- Nhận xét nhãn: Bus, person sát. Giữ.
- Cần cải thiện kịch bản: Tránh spawn dưới cầu cạn cho kịch bản mưa, hoặc tách thành ca "có mái che" riêng.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Một Tesla khuất sau đuôi xe buýt, đèn pha sáng; người băng qua trước đuôi xe; có đèn đỏ và cầu cạn phía sau. Ca che khuất xe con tốt.
- Nhận xét nhãn: car#4 (vis 0.58) box chỉ phần thấy, nên bật occluded; car#2 chỉ 9 px, vis 0.00, box 6×2 → lọc. Bus, person sát.
- Cần cải thiện kịch bản: Giữ; chỉ thiếu mưa.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm, tối (~71); cột lớn bên trái che đuôi xe buýt; người đứng trước bánh trước. Cảnh trong hầm không thể có mưa → sai bối cảnh S-01.
- Nhận xét nhãn: Mask bus cắt đúng theo mép cột (vis 0.86); person sát. Giữ nhãn nhưng gắn occluded cho bus.
- Cần cải thiện kịch bản: Loại cảnh trong hầm khỏi lô "đêm mưa".

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Sáng nhất lô (~114) do đèn dưới kết cấu cầu cạn; đầu xe buýt sát mặt kính cửa hàng; mặt đường có phản chiếu. Người băng qua giữa thân xe.
- Nhận xét nhãn: Box bus kéo tới gương chiếu hậu bên phải – chấp nhận; person sát. Giữ.
- Cần cải thiện kịch bản: Độ sáng chênh nhiều so với ảnh khác dù cùng mặt trời −8° (do đèn nhân tạo) – được, nhưng tránh dưới mái khi mưa.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Bãi đỗ ngầm, rất tối (~51); cột bê tông lớn che giữa thân xe buýt; người đứng trong bóng cột, mắt thường gần như không thấy.
- Nhận xét nhãn: Bus vis 0.66 cắt đúng theo cột. Person ghi vis=1.00 vì visibility chỉ tính che khuất hình học, không tính độ tương phản → giữ làm ca khó "người trong bóng tối" nhưng nên review tay.
- Cần cải thiện kịch bản: Cảnh trong nhà, không có mưa → tách khỏi S-01.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Tối (~40), có vạch qua đường (zebra) phía trước; người áo tối đi trước bánh trước; xe đỏ khuất phía sau đầu xe buýt. Gần kịch bản nhất (đêm, có vạch qua đường), chỉ thiếu mưa.
- Nhận xét nhãn: car#6 (57×36, vis 0.46) giữ kèm occluded; car#2 3×3, vis 0.00 → lọc. Bus, person sát.
- Cần cải thiện kịch bản: Giữ; thêm mưa và mặt đường ướt là đạt.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới đường sắt trên cao, đèn vàng; người băng qua trước xe buýt; đầu xe sát tường gạch. Đường có vệt bóng.
- Nhận xét nhãn: car#4 ở rất xa, box 9×4 (27 px) dù vis 1.00 → lọc vì nhỏ hơn 20×20. Bus, person sát.
- Cần cải thiện kịch bản: Tránh spawn dưới mái cho kịch bản mưa.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Tối nhất lô (~31); khối nhà lớn che đuôi xe buýt, xe buýt trông như cắm vào khối nhà; người đứng ở mép khối nhà, gần như hòa vào bóng tối; mặt đường ướt phản chiếu đèn.
- Nhận xét nhãn: Bus vis 0.80 hợp lý; person ghi vis=1.00 nhưng thực tế rất khó thấy → giữ làm ca khó, review tay. Bắt lỗi xe buýt chồng vào nhà.
- Cần cải thiện kịch bản: Bật kiểm tra va chạm; cân đối số ảnh quá tối.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Có 2 người: #3 đứng ở đầu xe buýt sát bánh trước, #29 (áo sơ mi caro) đứng xa trên vỉa hè phải; nhà cao tầng. Đường khô.
- Nhận xét nhãn: #29 box 40×92 sát, giữ; #3 và bus sát. 35/38 object không thấy → bỏ.
- Cần cải thiện kịch bản: Cho người như #29 tiến ra đường để có thêm ca băng qua.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư, đèn đỏ; cột đèn sát đầu xe buýt; người băng qua giữa hai bánh. Đường khô.
- Nhận xét nhãn: Bus, person sát. Giữ.
- Cần cải thiện kịch bản: Lùi khoảng cách (~5,6 m hiện tại); thêm mưa.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đầu xe buýt áp vào tường đá, đèn pha lóa trên tường; người gần bánh trước. Bối cảnh tường đá lặp lại (giống ảnh 13, 15).
- Nhận xét nhãn: car#2 dải 81×11, vis 0.09 dưới gầm → lọc. Bus, person sát.
- Cần cải thiện kịch bản: Đổi seed/vị trí để nền bớt lặp; không cho xe buýt đâm vào tường.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. Mưa gần như không thấy: không có vệt mưa, không có giọt nước trên ống kính, đa số mặt đường khô; chỉ vài ảnh (07, 08, 13, 27) có vũng/vệt phản chiếu. Ngoài ra 6 ảnh nằm trong hầm hoặc dưới cầu cạn (08, 20, 22, 23, 24, 26) – nơi không thể mưa.
  2. Bố cục lặp và đặt xe buýt thiếu thực tế: 30/30 ảnh cùng một xe buýt, cùng góc ngang 90°, cùng một mẫu người áo kaki đi trước xe với visibility 1.00. Xe buýt chỉ cách ~4,6–6,8 m (box rộng 490–726 px), không phải 10–12 m. Nhiều ảnh xe buýt leo lề, đâm tường, xuyên cây hoặc cột (02, 05, 08, 09, 13, 27, 30).
  3. Nhãn rác: mỗi ảnh có hàng chục car bbox null, cộng nhiều car chỉ là dải mỏng dưới gầm xe buýt với vis < 0.1 hoặc box < 20×20 (05, 07, 08, 13, 21, 25, 26, 30) → cần lọc tự động.
- Tình huống còn thiếu: người khuất sau xe buýt rồi ló ra một phần (không có frame nào person visibility 0.1–0.9); trẻ em, người cầm ô/mặc áo mưa; xe buýt đang chạy hoặc dừng đón khách ở điểm dừng, đặt chéo; giao thông đông thật (hầu hết ảnh có 0–1 xe con nhìn thấy dù kịch bản 40 xe).
- Đề xuất kịch bản cho lần chạy sau: precipitation 80, precipitation_deposits 70, wetness 80, fog 20, giữ mặt trời −8°; chạy nhiều seed (≥5) và thêm Town05/Town10HD để nền đa dạng; spawn xe buýt trên waypoint lane Driving, cách 10–12 m, yaw ngẫu nhiên ±30°, có kiểm tra va chạm; loại spawn point trong hầm/dưới mái; random blueprint người đi bộ; ép ~30% frame có người chính đứng sau xe buýt (visibility 0.2–0.7); spawn xe trong bán kính ~50 m quanh camera; khi xuất nhãn lọc vật có visibility < 0.1 hoặc box < 20×20 px.
