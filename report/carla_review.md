# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trời tối, đường hơi ướt, gần như không thấy mưa. Xe buýt chắn ngang đường, một người đi ngang giữa thân xe, thấy rõ toàn thân. Bên trái là tòa nhà cao tầng màu đỏ. So với S-01: đúng xe buýt và người băng qua, thiếu xe con.
- Nhận xét nhãn: Người và xe buýt đều có box, mask sát, giữ cả hai.
- Cần cải thiện kịch bản: Phía sau trống trơn, nên thêm một xe con ở làn bên để đúng S-01. Tăng mưa từ 42 lên 70.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Trời tối, đường ướt nhưng gần như không thấy hạt mưa. Xe buýt chắn ngang gần hết đường, một người mặc đồ vàng nâu đi ngang trước đầu xe, thấy rõ toàn thân. Nhìn không thật ở chỗ cái cây mọc xuyên qua đuôi xe buýt, bánh sau còn đè lên dải phân cách. So với S-01: đúng cảnh tối, xe buýt nằm ngang và có người băng qua; mưa khó thấy và không thấy xe con phía trước.
- Nhận xét nhãn: Box và mask của người sát, giữ. Box xe buýt cũng ổn, hơi dư bên phải vì ôm cả gương. Mask xe buýt chừa được cành lá phía trước, còn phần cây nhìn qua kính thì tính vào xe buýt. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Dời xe buýt ra khỏi dải phân cách và cái cây. Cho mưa rõ hơn. Thêm vài frame người mới ló ra nửa người từ sau xe buýt, vì ảnh này người lộ hết nên dễ nhận ra.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Cảnh ngã tư buổi tối, có nhiều cột đèn. Xe buýt nằm ngang, một người đi qua giữa thân xe, chân hơi nhòe vào mặt đường. So với S-01: đúng người và xe buýt, nhưng không có xe nào khác và mưa khó thấy.
- Nhận xét nhãn: Box người và xe buýt sát. Chân người hơi nhạt, lẫn với mặt đường, nhưng mask vẫn theo đúng dáng. Giữ.
- Cần cải thiện kịch bản: Đưa xe con ra chỗ ngã tư phía sau cho có xe qua lại, hiện không thấy xe nào.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Trời tối, có cây to bên trái che một góc xe buýt. Một người đi trên dải phân cách, sát đuôi xe, khá tối. Bánh sau xe buýt leo lên dải phân cách. Bên phải có xe con đỏ ở xa. So với S-01: có đủ người, xe buýt và xe con, nhưng xe buýt đặt sai chỗ.
- Nhận xét nhãn: Người đi sát bánh sau, box vẫn ôm đúng. Cây che một góc xe buýt nhưng mask chừa ra được. Xe đỏ bên phải cũng có nhãn, giữ hết.
- Cần cải thiện kịch bản: Xe buýt leo lên dải phân cách, bánh sau bị lún. Nên dời xe xuống lòng đường, tránh cái cây.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Trời tối, nhìn kỹ bên phải thấy vài vệt mưa mảnh. Xe buýt rất gần, chiếm hơn nửa ảnh, một người đi ngang giữa thân xe. Bánh sau trông như không chạm đất. So với S-01: đúng xe buýt và người, xe con gần như bị che hết.
- Nhận xét nhãn: Người và xe buýt ổn. `car` dưới gầm chỉ lộ một vạch mỏng (vis 0.01), nhìn không ra xe, nên lọc.
- Cần cải thiện kịch bản: Bánh sau xe buýt trông như lơ lửng, cần hạ xe sát mặt đường. Dịch xe con sang bên để nhìn thấy.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Trời tối, mặt đường gần camera nhìn gần như khô, chỉ phía xa bên trái có chỗ ướt. Xe buýt chắn ngang, một người đi ngang gần đầu xe. So với S-01: đúng cảnh tối và người băng qua, nhưng không ra cảnh mưa và không có xe con.
- Nhận xét nhãn: Box người và xe buýt sát, giữ. Không có vật nào khác để gán.
- Cần cải thiện kịch bản: Mặt đường nhìn gần như khô, nên tăng độ ướt và vũng nước cho ra đêm mưa.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Trời tối, đường ướt có vệt đỏ hắt xuống mặt đường, phải nhìn kỹ mới thấy vài vệt mưa mờ. Xe buýt nằm ngang che gần hết phía sau, một người đi ngang ngay giữa thân xe, thấy rõ toàn thân. Bên trái có một xe con màu xanh đậm bên kia dải phân cách. So với S-01: đúng cảnh tối, xe buýt, người băng qua và có xe con; mưa quá mờ. Người và xe buýt giống hệt ảnh 02.
- Nhận xét nhãn: Người, xe buýt và xe con bên trái đều có box sát, giữ. Riêng `car #7` nằm sau xe buýt, chỉ hở một chút dưới gầm (vis 0.18). Nếu không nhìn ảnh nhãn thì tôi không nhận ra đó là xe, nên lọc. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Đổi người đi bộ khác (quần áo khác, trẻ em, người cầm ô) để đỡ lặp. Xoay hoặc dịch xe buýt một chút để lộ xe con phía sau. Cho mưa rõ hơn.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh nằm trong hầm, có trần và đèn trắng nên khá sáng, không ra cảnh đêm ngoài trời. Xe buýt chắn ngang gần hết lòng đường. Một người mặc đồ vàng nâu đi ngang gần đuôi xe buýt, thấy rõ toàn thân. Nhìn không thật ở chỗ trong hầm có mái che mà mặt đường vẫn ướt, đọng nước và phản chiếu. Trên cột bên trái có vệt sáng đỏ, có vẻ từ đèn hậu của xe bị khuất. So với S-01: đúng xe buýt nằm ngang và người băng qua trước xe; không thấy mưa, không thấy trời chập tối, xe con phía trước gần như bị che hết.
- Nhận xét nhãn: Người và xe buýt có box, mask sát, giữ cả hai; box xe buýt dư bên phải vì ôm cả gương. `car #2` chỉ hở một mẩu rất nhỏ dưới gầm đuôi xe buýt (vis 0.03), nhìn ảnh gốc không nhận ra là xe nên lọc bỏ. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Không đặt cảnh trong hầm khi kịch bản là đêm mưa, chuyển sang đoạn đường ngoài trời ở Town03. Nếu vẫn muốn giữ cảnh hầm thì tách thành kịch bản riêng và giảm độ ướt mặt đường về 0. Dịch xe con sang làn bên cạnh để lộ ít nhất nửa xe.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Trời tối, bên trái đường ướt loang, bên phải là dãy nhà trắng. Xe buýt nằm ngang, một người bước qua gần đầu xe, thấy rõ cả người. So với S-01: đúng người và xe buýt, thiếu xe con, mưa khó thấy.
- Nhận xét nhãn: Hai nhãn người và xe buýt đều ổn, giữ.
- Cần cải thiện kịch bản: Người đi lộ hết nên hơi dễ. Nên cho người bắt đầu đi từ sau đầu xe buýt để bị che một phần.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khúc cua trong khu nhà dân, trời tối, nhìn kỹ có vài vệt mưa mờ. Một người đi ngang trước bánh sau xe buýt. Bánh trước lún vào lề cỏ. So với S-01: đúng người và xe buýt, không có xe con.
- Nhận xét nhãn: Người đứng ngay trước bánh sau, mask tách được người với bánh xe. Giữ cả hai nhãn.
- Cần cải thiện kịch bản: Bánh trước lún vào lề cỏ, nên dời xe buýt lùi lại vào lòng đường. Đoạn cua này hợp để thêm xe đi ngược chiều.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường vắng buổi tối, bên phải có hàng cây và tường gạch, mặt đường loang ướt. Xe buýt nằm ngang, một người đi giữa thân xe. So với S-01: đúng người và xe buýt, nhưng quá vắng, không thấy xe khác.
- Nhận xét nhãn: Box người và xe buýt sát, giữ.
- Cần cải thiện kịch bản: Cảnh vắng, nên thêm 2–3 người trên vỉa hè bên phải và một xe con phía sau.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt ở rất gần nên chiếm gần hết ảnh. Một người đi ngang trước bánh sau, thấy rõ. Đường ướt nhẹ, gần như không thấy mưa. So với S-01: đúng xe buýt và người, nhưng không còn chỗ thấy xe khác.
- Nhận xét nhãn: Người che một phần bánh sau, mask vẫn tách rõ. Giữ. Box xe buýt rộng hơn thân xe vì tính cả gương.
- Cần cải thiện kịch bản: Xe buýt quá gần, chiếm gần hết ảnh. Nên lùi ra khoảng 12 m để thấy thêm đường và xe khác.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Trời tối, đường ướt, bên phải là tường đá bị đèn chiếu chói một mảng. Một người đi ngang giữa thân xe buýt, bên trái có xe con ló ra sau đuôi xe. So với S-01: có đủ người, xe buýt, xe con; mưa khó thấy.
- Nhận xét nhãn: Người và xe buýt ổn. Xe con bên trái chỉ ló một phần sau đuôi xe buýt (vis 0.27), nên giữ làm ca bị che. Vạch nhỏ dưới gầm (vis 0.03) thì lọc.
- Cần cải thiện kịch bản: Vệt đèn trên tường bên phải quá chói, nên xoay hoặc dịch xe buýt để bớt. Cho xe con ló ra nhiều hơn.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Trời tối, một người đi ngang trước giữa thân xe buýt, chân như hơi hở khỏi mặt đường. Bên phải có xe con đỏ chạy ra khỏi ảnh. So với S-01: có đủ người, xe buýt và xe con; mưa khó thấy.
- Nhận xét nhãn: Người, xe buýt và xe đỏ bên phải đều có box đúng, giữ. Xe đỏ bị cắt ở mép ảnh nhưng vẫn dễ nhận ra.
- Cần cải thiện kịch bản: Chân người trông hơi hở khỏi mặt đường, bóng nằm tách ra bên dưới. Nên chỉnh lại độ cao của người.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Trời tối, bên phải là tường đá lớn. Xe buýt nằm ngang, một người đi ngay trước đầu xe, thấy rõ. Đuôi xe buýt nằm trên dải phân cách. So với S-01: đúng người băng qua, nhưng xe buýt đặt lệch và không có xe con.
- Nhận xét nhãn: Người đi sát đầu xe buýt, box và mask vẫn sát. Giữ.
- Cần cải thiện kịch bản: Xe buýt đè lên dải phân cách, bánh sau bị lún. Dời xe sang phải vào lòng đường.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Trời tối, có hai người: một người băng qua gần đầu xe buýt, một cô áo xanh đứng trên vỉa hè bên phải. Đây là một trong ít ảnh có thêm người. So với S-01: đúng người và xe buýt, người thứ hai đứng yên, không có xe con.
- Nhận xét nhãn: Có hai người: người băng đường và người đứng trên vỉa hè. Cả hai đều có nhãn, giữ.
- Cần cải thiện kịch bản: Đây là ảnh hiếm có thêm người, nên sinh thêm kiểu này và cho người thứ hai cũng bước xuống đường.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Trời tối, đường ướt loang bên trái. Xe buýt rất gần, một người đi ngang chỗ đuôi xe, che một chút thân xe. So với S-01: đúng người và xe buýt, không có xe con, mưa khó thấy.
- Nhận xét nhãn: Người đi gần đuôi xe, che một chút xe buýt, nhãn vẫn rõ. Giữ.
- Cần cải thiện kịch bản: Hợp để làm ca bị che: cho người lùi ra sau đuôi xe rồi mới bước ra, lấy vài frame lộ nửa người.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Trời tối nhưng đèn hắt xuống đường khá sáng, mặt đường phản chiếu rõ. Một người đi ngang giữa thân xe buýt, bên phải có hàng rào và cây. So với S-01: đúng người và xe buýt, thiếu xe con.
- Nhận xét nhãn: Box người và xe buýt sát, giữ.
- Cần cải thiện kịch bản: Đèn hắt xuống đường hơi gắt nên ảnh sáng hơn đêm mưa thật. Nên giảm đèn đường và tăng mưa lên 70.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có đèn đỏ, hai bên là nhà gạch đỏ. Xe buýt chắn ngang, một người đi ngang giữa thân xe. Đường ướt nhưng mưa khó thấy. So với S-01: đúng người và xe buýt, không có xe nào dừng hay chạy.
- Nhận xét nhãn: Người bé và gầy do đi ngang, box vẫn ôm vừa. Giữ. Xe buýt ổn.
- Cần cải thiện kịch bản: Ngã tư có đèn đỏ mà không có xe nào dừng. Nên thêm 2–3 xe con chờ đèn.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Cảnh dưới gầm cầu, bên phải là tường gạch. Một người đi ngang gần đầu xe buýt, thấy rõ. Đường ướt nhưng không thấy mưa. So với S-01: đúng người và xe buýt, thiếu xe con.
- Nhận xét nhãn: Người đi trước bánh trước, mask tách tốt. Giữ cả hai nhãn.
- Cần cải thiện kịch bản: Cảnh nằm dưới cầu nên mưa khó rơi xuống chỗ này. Nên chuyển ra đoạn đường trống để thấy mưa.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Trời tối, phía sau có cầu thép. Một người đi ngang gần đuôi xe buýt, bên trái có xe con bật đèn bị xe buýt che gần nửa. So với S-01: khá đủ người, xe buýt và xe con; mưa khó thấy.
- Nhận xét nhãn: Người và xe buýt ổn. Xe con bên trái bị xe buýt che gần nửa (vis 0.58), giữ vì vẫn rõ. `car #2` gần như không thấy (vis 0.00), lọc.
- Cần cải thiện kịch bản: Ảnh này có người, xe buýt, xe con khá đủ. Nên lấy thêm vài frame như vậy và cho người ló từ đuôi xe.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cảnh nằm trong hầm, bên phải sáng nhờ đèn trắng, bên trái tối hẳn vì khối bê tông. Một người đi ngang gần đầu xe buýt, bê tông che mất đuôi xe. Đường trong hầm vẫn ướt. So với S-01: không ra cảnh đêm mưa ngoài trời, không có xe con.
- Nhận xét nhãn: Cột che mất đuôi xe buýt (vis 0.86) nhưng box và mask vẫn đúng phần lộ ra. Người ổn. Giữ.
- Cần cải thiện kịch bản: Đang trong hầm, phần trái tối hẳn. Nên dời ra ngoài trời, hoặc để hầm thành kịch bản riêng.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Trời tối, phía trên có cầu sắt. Xe buýt nằm ngang, một người đi ngang giữa thân xe. Bánh trước xe buýt lún vào vỉa hè. So với S-01: đúng người và xe buýt, không có xe con, mưa khó thấy.
- Nhận xét nhãn: Box người và xe buýt sát, giữ.
- Cần cải thiện kịch bản: Bánh trước lún vào vỉa hè, nên dời xe buýt vào lòng đường. Cầu sắt che phía trên nên mưa không hợp lý.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Trong hầm, ánh sáng không đều, ảnh khá tối. Một cột to chắn giữa xe buýt, người đi ngay trước cột nên lẫn vào bóng tối, khó nhìn. So với S-01: không ra đêm mưa ngoài trời, không có xe con.
- Nhận xét nhãn: Xe buýt bị cột cắt làm đôi nên chỉ còn vis 0.66, box bao cả cột ở giữa nên hơi rộng. Người tối lẫn vào cột, mask vẫn đúng. Giữ nhưng coi là ca khó.
- Cần cải thiện kịch bản: Dời xe buýt khỏi cột và đổi sang chỗ có ánh sáng, vì người gần như chìm vào bóng tối.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ảnh tối, có vạch kẻ đường và đường ướt đen. Xe buýt chắn ngang, một người đi ngang gần đầu xe chỉ thấy như bóng đen. Bên phải có xe con bị che một nửa. So với S-01: đủ người, xe buýt và xe con nhưng hơi tối.
- Nhận xét nhãn: Người, xe buýt và xe con bên phải đều có nhãn đúng. Xe con bị che một nửa (vis 0.46), giữ. `car #2` (vis 0.00) lọc.
- Cần cải thiện kịch bản: Ảnh đi qua vạch kẻ đường rất hợp, nhưng quá tối. Nên bật thêm đèn đường và cho mưa hiện rõ.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Cảnh dưới cầu sắt, mặt đường phản chiếu ánh đèn vàng. Một người đi ngang giữa thân xe buýt, thấy rõ. So với S-01: đúng người và xe buýt, xe con ở rất xa nên gần như không thấy.
- Nhận xét nhãn: Người và xe buýt ổn. Xe con xa bên trái có nhãn nhưng nhỏ xíu, nhìn không ra, nên lọc.
- Cần cải thiện kịch bản: Cảnh dưới cầu sắt nên khó có mưa. Nên đưa xe con lại gần hơn để dùng được.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Ảnh gần như đen, tường lớn bên trái che đuôi xe buýt. Người đứng sát tường gần đuôi xe, chìm vào bóng tối nên khó thấy. So với S-01: đúng xe buýt nằm ngang và người, nhưng quá tối và không có xe con.
- Nhận xét nhãn: Tường bên trái che phần đuôi xe buýt (vis 0.80), người đứng sát tường và rất tối. Nhãn đúng, giữ làm ca khó.
- Cần cải thiện kịch bản: Ảnh gần như đen, nên tăng đèn đường để thấy người, và lùi camera ra khỏi bức tường.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Trời tối, bên phải là tòa nhà cao. Một người đi ngang sát đầu xe buýt, phía xa bên phải có thêm một người đứng. So với S-01: đúng người và xe buýt, có thêm người ở xa, không có xe con.
- Nhận xét nhãn: Người băng đường và người đứng xa bên phải đều có nhãn, giữ. Người xa hơi nhỏ nhưng còn nhận ra.
- Cần cải thiện kịch bản: Người đi sát đầu xe buýt, gần giống ca nguy hiểm. Nên thêm frame người ló ra từ phía sau đầu xe.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư buổi tối, có cột đèn bên phải. Xe buýt nằm ngang, một người đi ngang trước bánh sau. Đường ướt nhẹ. So với S-01: đúng người và xe buýt, không có xe con, mưa khó thấy.
- Nhận xét nhãn: Người đứng trước bánh sau, mask tách rõ. Xe buýt ổn. Giữ.
- Cần cải thiện kịch bản: Ngã tư trống, nên thêm xe con và vài người chờ bên đường.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Trời tối, bên phải là tường đá có mảng đèn rất chói. Một người đi ngang gần đầu xe buýt, dưới gầm có lộ một chút xe con. So với S-01: đúng người và xe buýt, xe con gần như bị che hết, mưa khó thấy.
- Nhận xét nhãn: Người và xe buýt ổn. Xe con chỉ hở một dải dưới gầm (vis 0.09), khó thấy nên lọc.
- Cần cải thiện kịch bản: Đèn chiếu lên tường bên phải quá sáng. Nên dịch xe con sang làn bên để lộ ít nhất nửa xe.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: (1) Mưa quá mờ: chỉ thấy mặt đường ướt, phải nhìn rất kỹ mới thấy vài vệt mưa, dù S-01 yêu cầu mưa 42. (2) Cảnh lặp: cùng một xe buýt, gần như cùng góc, người đi bộ chính cùng một bộ đồ và luôn lộ toàn thân. (3) Đặt xe buýt chưa hợp lý: đè lên dải phân cách hoặc lề, bánh lún hoặc lơ lửng (ảnh 04, 05, 10, 15, 23), xuyên cây (02), có ảnh rơi vào hầm (08, 22, 24). Ngoài ra đa số ảnh không thấy xe con nào.
- Tình huống còn thiếu: Người bị xe buýt che một phần (mới ló nửa người), trẻ em, người cầm ô hay mặc áo mưa, nhiều người cùng băng qua, xe máy và xe con đi gần, mưa to thấy rõ hạt.
- Đề xuất kịch bản cho lần chạy sau: Tăng mưa từ 42 lên khoảng 70, đến khi nhìn bằng mắt thường thấy được hạt mưa. Chỉ đặt xe buýt ở lòng đường ngoài trời, tránh hầm, cây và lề. Đổi góc xe buýt và đổi 3–4 kiểu người. Cho khoảng một phần ba số ảnh có người ló ra từ sau xe buýt và luôn có ít nhất một xe con nhìn thấy được.
