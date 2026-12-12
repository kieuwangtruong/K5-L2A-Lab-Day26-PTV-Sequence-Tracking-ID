# Team

## Thông tin nhóm

- Tên nhóm: PTV
- Lớp / Level: L2A
- Repo nhóm: `K5-L2A-DAY26-PTV-SequenceTrackingID`

## Thành viên

Số thứ tự (`STT`) trong bảng này khớp với tên tệp cá nhân `1.json`..`5.json` và khúc frame của nhóm 5 người theo [PHOI_HOP.md](PHOI_HOP.md).

| STT | Họ tên | MSSV | Email | Khúc (frame) | Vai trò |
| --: | ------ | ---- | ----- | ------------ | ------- |
| 1 | Nguyễn An Phú | 2A202603037 | không công khai | 0–3 | Giữ guideline |
| 2 | Nguyễn Minh Nam Hải | 2A202603076 | không công khai | 3–7 | Kiểm hướng và kích thước, chạy script ghép |
| 3 | Trần Xuân Bắc | 2A202603132 | không công khai | 7–11 | Giữ sổ ID |
| 4 | Hà Tiến Trịnh | 2A202603154 | không công khai | 11–16 | QC |
| 5 | Kiều Quang Trường | 2A202603205 | không công khai | 16–24 | Trưởng nhóm, viết báo cáo |

## Phân công kiểm chéo

Người `k` kiểm khúc của người `k+1`, người cuối kiểm người 1. Chủ khúc tự sửa lỗi.

| Người kiểm | Chủ khúc | Khúc được kiểm |
| ---------- | -------- | -------------- |
| 1. Nguyễn An Phú | 2. Nguyễn Minh Nam Hải | 3–7 |
| 2. Nguyễn Minh Nam Hải | 3. Trần Xuân Bắc | 7–11 |
| 3. Trần Xuân Bắc | 4. Hà Tiến Trịnh | 11–16 |
| 4. Hà Tiến Trịnh | 5. Kiều Quang Trường | 16–24 |
| 5. Kiều Quang Trường | 1. Nguyễn An Phú | 0–3 |

## Cá nhân

Mỗi thành viên có một báo cáo riêng trong `report/team/`.

### Nguyễn An Phú-2A202603037

- **STT & khúc phụ trách:** 1, frame 0–3
- **Vai trò & phần việc cụ thể:** Giữ guideline. Giữ `QUYET_DINH.md`: ghi ca khó, cách chốt, frame ví dụ; chốt khi nhóm bất đồng. Gán cuboid (Phase 1) và tracking (Phase 2) cho khúc của mình.
- **Bằng chứng:** `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`, `QUYET_DINH.md`.
- **Báo cáo cá nhân:** `report/team/2A202603037_NguyenAnPhu.md`

### Nguyễn Minh Nam Hải-2A202603076

- **STT & khúc phụ trách:** 2, frame 3–7
- **Vai trò & phần việc cụ thể:** Kiểm hướng và kích thước, chạy script ghép. Chạy `tools/ghep.py`, `tools/kiem_tra.py`; rà lệch kích thước và hướng ở các frame gối và trong `khac_biet_p1.csv`, `khac_biet_p2.csv`. Gán cuboid (Phase 1) và tracking (Phase 2) cho khúc của mình.
- **Bằng chứng:** `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`, `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`.
- **Báo cáo cá nhân:** `report/team/2A202603076_NguyenMinhNamHai.md`

### Trần Xuân Bắc-2A202603132

- **STT & khúc phụ trách:** 3, frame 7–11
- **Vai trò & phần việc cụ thể:** Giữ sổ ID. Giữ `SO_ID.csv`: `gid`, lớp, mô tả, frame đầu, frame cuối, người cấp; ghi lại số dòng bất đồng ở từng lần ghép. Gán cuboid (Phase 1) và tracking (Phase 2) cho khúc của mình.
- **Bằng chứng:** `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`, `SO_ID.csv`.
- **Báo cáo cá nhân:** `report/team/2A202603132_TranXuanBac.md`

### Hà Tiến Trịnh-2A202603154

- **STT & khúc phụ trách:** 4, frame 11–16
- **Vai trò & phần việc cụ thể:** QC. Giữ `KIEM_CHEO.md`: tổng hợp lỗi kiểm chéo và theo dõi trạng thái sửa. Gán cuboid (Phase 1) và tracking (Phase 2) cho khúc của mình.
- **Bằng chứng:** `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`, `KIEM_CHEO.md`.
- **Báo cáo cá nhân:** `report/team/2A202603154_HaTienTrinh.md`

### Kiều Quang Trường-2A202603205

- **STT & khúc phụ trách:** 5, frame 16–24
- **Vai trò & phần việc cụ thể:** Trưởng nhóm, viết báo cáo. Giữ `TEAM.md`, quản lý repo nhóm, nhắc giờ, kiểm tên tệp, commit các mốc; tổng hợp `report/team/group_report.md`. Gán cuboid (Phase 1) và tracking (Phase 2) cho khúc của mình.
- **Bằng chứng:** `nop_bai/p1/goc/5.json`, `nop_bai/p2/goc/5.json`, `TEAM.md`, `report/team/group_report.md`.
- **Báo cáo cá nhân:** `report/team/2A202603205_KieuQuangTruong.md`
