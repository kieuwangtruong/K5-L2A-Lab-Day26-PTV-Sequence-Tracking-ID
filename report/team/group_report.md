# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: PTV
- Số thành viên: 5
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Nhóm đã so kết quả của các thành viên ở frame 0 và frame 12 trước khi chia khúc, nhưng không lưu lại số điểm bất đồng. Vì vậy báo cáo không nêu con số này.

Các quy ước đã chốt nằm trong [QUYET_DINH.md](../../QUYET_DINH.md), gồm 11 dòng. Những quy ước ảnh hưởng nhiều nhất:

- Khoảng cách 40 m đo đến tâm khối.
- Vật đếm được dưới 10 điểm LiDAR thì không gán ở Phase 1.
- Vật bị che một phần giữ kích thước đo ở frame thấy rõ nhất.
- Xe buýt gán `Truck` và `uncertain = có`.

**Công cụ AI:** nhóm dùng agent (Claude Code) hỗ trợ đọc hướng dẫn, chạy lab và viết báo cáo. Phần chạy lab gồm cả việc tạo prelabel cho cuboid ở Phase 1 và cho Track, `gid` ở Phase 2.

## 3. Số liệu bất đồng trước và sau xử lý

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 0 | 0 | Không có |
| Phase 2 (`khac_biet_p2.csv`, ghép thử) | 2 | 0 | Chỉ một người gán (`gid` 17, frame 11 và 16) |

Phase 1 không có bất đồng vì năm tệp dùng chung nguồn prelabel. Con số 0 này không đo mức đồng thuận giữa năm người gán độc lập.

Hai dòng ở Phase 2 do xe `gid` 17 bị van che suốt frame 11–16, nên tệp của người 4 ban đầu không có Track này. Nhóm bổ sung Track ở trạng thái Occluded rồi ghép lại.

## 4. Ba ca khó nhất

1. **Xe buýt (`gid` 4, frame 0–24).** Guideline không xếp xe buýt vào lớp nào trong 5 lớp. Nhóm gán `Truck` và `uncertain = có`, vì đây là lớp gần nhất với xe cỡ lớn. Nhóm không tạo lớp mới, vì danh sách lớp của đề là cố định.
2. **Hai người đứng sau hatchback đen (`gid` 19 và 20).** Van che `gid` 19 ở frame 13–18 và `gid` 20 ở frame 14–19. So ảnh trước và sau khi bị che, người đeo balô xanh luôn đứng bên phải và người áo trắng luôn đứng bên trái. Nhóm giữ nguyên hai `gid`, các frame bị che bật Occluded.
3. **Mercedes mui trần (`gid` 3).** Van che xe ở frame 17–20, sau đó xe hiện lại; nhóm giữ một Track vì xe đỗ yên tại chỗ. Khi kiểm bước di chuyển giữa các frame, khối ở frame 16 lệch 0,51 m so với vị trí thật dù bước ghép báo 0 lỗi. Khối này đã được sửa trước khi nộp Phase 1.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

- **Lớp cho xe buýt:** nêu rõ xe buýt thuộc lớp nào hoặc không cần gán.
- **Vật có 1–9 điểm nằm giữa một Track:** nêu rõ giữ khối nội suy với Occluded hay đặt Outside. Guideline hiện chỉ nói đến trường hợp 0 điểm.
- **Kiểm tra xe đỗ:** thêm bước kiểm vị trí xe đỗ giữa hai frame liền nhau. `tools/ghep.py` chỉ so hai người ở frame gối, nên không phát hiện lỗi mà cả hai tệp cùng mắc.
