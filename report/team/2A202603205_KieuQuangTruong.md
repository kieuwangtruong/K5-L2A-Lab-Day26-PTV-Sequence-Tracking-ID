# Báo cáo cá nhân — Kiều Quang Trường, 2A202603205

## 1. Thông tin thành viên

- Họ tên: Kiều Quang Trường
- MSSV: 2A202603205
- Email: không công khai
- STT trong nhóm (khớp `<số>.json`): 5
- Khúc phụ trách (frame): 16–24
- Vai trò trong nhóm: Trưởng nhóm, viết báo cáo

## 2. Phần việc phụ trách

Tôi phụ trách khúc frame 16–24, giữ `TEAM.md`, quản lý repo nhóm, theo dõi các mốc nộp và tổng hợp báo cáo nhóm.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** tham gia so kết quả hai frame này cùng nhóm. Nhóm không lưu lại số điểm bất đồng.
- **Phase 1 (cuboid):** rà 92 khối của frame 16–24. Các khối này do agent (Claude Code) tạo prelabel. Tôi chốt cách xử lý vật xa hơn 40 m, vật dưới 10 điểm LiDAR, người bị che và vật bị cắt ở mép ảnh (`QUYET_DINH.md`, dòng 5–9).
- **Kiểm chéo & sửa lỗi:** kiểm frame 0–3 của Nguyễn An Phú. Không thấy lỗi.
- **Phase 2 (tracking & `gid`):** khúc của tôi có 14 Track, do agent tạo prelabel. Tôi chốt cách giữ Track khi vật có dưới 10 điểm ở giữa chuỗi (`QUYET_DINH.md`, dòng 11).

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/5.json`, `nop_bai/p2/goc/5.json`
- Bản sau sửa: `nop_bai/p1/5.json`, `nop_bai/p2/5.json`
- Ghi nhận khác: `TEAM.md`, `QUYET_DINH.md`, `report/team/group_report.md`

## 5. Tự đánh giá và bài học rút ra

- **Chốt quy ước sớm.** Xe buýt có mặt ở cả 25 frame nhưng guideline không nói thuộc lớp nào. Ca như vậy cần chốt trước khi chia khúc, vì đổi ý về sau thì cả năm người phải sửa.
- **Không tin hẳn prelabel.** Bước ghép báo 0 lỗi nhưng khối Mercedes mui trần ở frame 16 vẫn lệch 0,51 m. Cần kiểm cả chuyển động giữa các frame, không chỉ dựa vào kết quả ghép.
