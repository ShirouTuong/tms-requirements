# TMS - Hệ thống Quản lý Đào tạo (ICTU)

## Thông tin dự án

- **Môn học:** Phân tích và Quản lý Yêu cầu (AMS331)
- **Thời gian:** 12 tháng
- **Team:** 12 người (3 BA, 5 Dev, 2 QA, 1 PO, 1 RE Lead)
- **Mô hình:** Hybrid (upfront planning + Agile/Scrum)

## Cấu trúc quản lý yêu cầu

### Phân cấp yêu cầu

- **NEED:** Issue đại diện cho nhu cầu nghiệp vụ; dùng mã NEED trong tiêu đề và label tương ứng, ví dụ `NEED-01`.
- **FEAT:** Issue tổng hợp tính năng, có label `feature` và liên kết tới NEED.
- **UC:** Issue mô tả ca sử dụng, có label `use-case` và liên kết tới FEAT cha.
- **SUPL:** Issue mô tả yêu cầu bổ sung, có label `non-functional`, label FURPS+ và liên kết tới FEAT/UC liên quan.
- **Change Request:** Issue đề xuất thay đổi yêu cầu đã được phê duyệt, có label `change-request`.

### Milestones

Milestones biểu diễn giai đoạn thực hiện dự án:

| Milestone | Thời gian dự kiến | Phạm vi định hướng |
|---|---|---|
| Phase 1 — MVP | Tháng 1–4 | Các chức năng cốt lõi thuộc NEED-01 |
| Phase 2 — Enhanced | Tháng 5–8 | Minh bạch thông tin đào tạo thuộc NEED-02 |
| Phase 3 — Advanced | Tháng 9–12 | Cảnh báo học vụ sớm thuộc NEED-03 |

### Trạng thái yêu cầu

Vòng đời yêu cầu được quy ước theo trường Status trong Project:

| Trạng thái | Ý nghĩa |
|---|---|
| Backlog | Đã ghi nhận, chưa bắt đầu phân tích |
| In Analysis | BA đang phân tích và làm rõ yêu cầu |
| Specified | Đặc tả và acceptance criteria đã đầy đủ, sẵn sàng phát triển |
| In Development | Developer đang lập trình |
| In Review | Đang review hoặc kiểm thử |
| Done | Đã hoàn thành và xác nhận đáp ứng acceptance criteria |

### Traceability

- Mỗi FEAT liên kết tới issue NEED và chứa task list liên kết các UC con.
- Mỗi UC ghi mã NEED, FEAT và liên kết tới các issue tương ứng bằng `#<số issue thực tế>`.
- Mỗi SUPL liên kết tới các FEAT và UC chịu ảnh hưởng.
- Mỗi pull request phải tham chiếu ít nhất một issue liên quan.
- Khi đề xuất thay đổi yêu cầu đã được phê duyệt, dùng mẫu Change Request và ghi rõ tác động.

### Issue Templates

Các mẫu nằm trong `.github/ISSUE_TEMPLATE/`:

- `feature-request.md`: Feature Request (FEAT); có thể dùng cho NEED sau khi chỉnh loại và labels.
- `user-story.md`: User Story (UC).
- `bug-report.md`: Bug Report.
- `change-request.md`: Change Request.
- `config.yml`: Cấu hình trang chọn mẫu và liên kết tới Projects.

## Liên kết nhanh

- [Kanban Board — TMS Requirement Tracker](https://github.com/users/ShirouTuong/projects/5/views/1)
- [Tạo issue từ template](https://github.com/ShirouTuong/tms-requirements/issues/new/choose)
- [Danh sách issues](https://github.com/ShirouTuong/tms-requirements/issues)
- [Labels](https://github.com/ShirouTuong/tms-requirements/labels)
- [Milestones](https://github.com/ShirouTuong/tms-requirements/milestones)
