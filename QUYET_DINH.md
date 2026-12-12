# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | Mọi frame, xe bán tải | Guideline không nêu xe bán tải (pickup), gán lớp nào? | `Car` | Kiều Quang Trường |
| 2 | Mọi frame, vật gần mốc 40 m | Đo khoảng cách đến điểm nào của vật? | Đo đến tâm khối; tâm xa hơn 40 m thì không gán | Kiều Quang Trường |
| 3 | Mọi frame, vật sát ngưỡng 10 điểm LiDAR | Không đếm chắc được có đủ 10 điểm thì gán hay bỏ? | Gán và đặt `uncertain = có`; nếu đếm được rõ ràng là dưới 10 điểm thì bỏ theo guideline | Kiều Quang Trường |
| 4 | Mọi frame, xe bị che một phần | Lấy kích thước khối ở đâu? | Lấy từ frame thấy xe rõ nhất, dùng cùng kích thước đó cho các frame khác | Kiều Quang Trường |
| 5 | Frame 0, van xanh và xe đen đỗ ở xa | Tâm khối xa hơn 40 m (41,4 m và 40,5 m) thì có gán không? | Không gán ở frame 0; gán từ frame 1, khi tâm đã vào trong 40 m | Kiều Quang Trường |
| 6 | Frame 6–7, Mercedes mui trần; frame 4, người áo trắng phía xa | Còn thấy trong ảnh nhưng chỉ có 8 điểm và 5 điểm LiDAR? | Bỏ ở các frame đó vì dưới 10 điểm | Kiều Quang Trường |
| 7 | Mọi frame, người bị che (ví dụ frame 7, người áo trắng phía xa, 11 điểm) | Người bị che nhưng vẫn có từ 10 điểm và trong 40 m? | Gán, đặt thuộc tính `occlusion` = `1` hoặc `2` theo mức che; không dùng nút Occluded (`Q`) của CVAT cho ca này | Kiều Quang Trường |
| 8 | Frame 8, người áo trắng phía xa (11 điểm) | Ít điểm, không đo được kích thước và vị trí thì làm sao? | Gán; kích thước lấy từ frame thấy rõ, vị trí nội suy theo các frame trước và sau | Kiều Quang Trường |
| 9 | Frame 13, người đi xe đạp; frame 4, người áo nâu ngoài cùng bên phải | Vật bị cắt ở mép ảnh? | Gán khối theo kích thước thật, đặt `truncated = có` | Kiều Quang Trường |
| 10 | Mọi frame, xe buýt | Guideline không nêu xe buýt, có tạo lớp mới không? | Không tạo lớp mới; gán `Truck` và `uncertain = có` | Kiều Quang Trường |
| 11 | Phase 2; `gid` 3 ở frame 6–7, `gid` 16 ở frame 4 và 9 | Vật có dưới 10 điểm LiDAR nhưng nằm giữa một Track thì ngắt hay giữ? | Giữ một Track và một `gid`; khối ở các frame đó là khối nội suy và bật Occluded (`Q`) | Kiều Quang Trường |
