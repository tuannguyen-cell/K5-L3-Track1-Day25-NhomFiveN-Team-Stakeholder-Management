# Bài 3 · Thiết kế đội ngũ Shuttle AI

[Bản nộp PDF · 1 trang](03-ai-team.pdf)

## Một đội tập trung cho thử nghiệm 90 ngày

Một tổ vận hành thử một tuyến mô phỏng. Đội AI tập trung giúp dùng chung bộ đề, phiên bản và ngân sách 18 triệu đồng. Nhược điểm là kỹ sư dễ bỏ lỡ vướng mắc của người trực. Mỗi tuần, trưởng vận hành cùng kỹ sư rà ca ngoại lệ và chọn lỗi cần tái hiện.

Theo Team Topologies, đây là đội stream-aligned, chịu trách nhiệm trọn quy trình từ khóa bộ đề đến lập hồ sơ xin xét Mức 1. Đầu ra ngày 90 gồm ít nhất 600 ca giữ riêng, 0 lỗi nghiêm trọng, ít nhất 95% hồ sơ đầy đủ, chi dưới trần và số giờ thực chuyển sang kiểm bộ đề. Đơn vị chủ quản quyết định việc dùng chính thức.

## Sơ đồ phối hợp

```mermaid
flowchart LR
    Data["Phụ trách bộ đề"] -->|Bộ đề đã khóa| Sim["Kỹ sư mô phỏng"]
    Sim -->|Phiên bản để chạy| Ops["Tổ vận hành"]
    Ops -->|Mã ca lỗi| Sim
    Safety["Trưởng an toàn"] -->|Tiêu chí dừng| Ops
    Ops -->|Hồ sơ ca| Lead["Điều phối dự án"]
    Lead -->|Trình hồ sơ| Owner["Đơn vị chủ quản"]
    Infra["Kỹ sư hạ tầng"] -.->|Log tự động ở tháng 6| Sim
```

Bộ đề đã khóa đi vào bản mô phỏng. Tổ vận hành nhận phiên bản để chạy, trả mã ca lỗi cho kỹ sư và chuyển hồ sơ cho điều phối. Trưởng an toàn rà tiêu chí dừng cùng tổ vận hành trước lô đầu. Tại mốc sáu tháng, kỹ sư hạ tầng hỗ trợ kỹ sư mô phỏng tự động hóa nhật ký ca.

| Vai trò | Hiện tại · thử một tổ | Nhu cầu sau sáu tháng · nếu xét Mức 2 |
| --- | --- | --- |
| Điều phối dự án | Dự kiến kiêm nhiệm, theo dõi chi và lập hồ sơ. | Duy trì đầu mối, xem lại tải công việc khi mở rộng. |
| Tổ vận hành | Một tổ dự kiến. Người trực chạy và ngắt ca, trưởng vận hành xử lý sau dừng. | Bố trí người trực và thời gian xử lý ngoại lệ theo khối lượng ca. |
| Kỹ sư mô phỏng | Thiếu người chuyên trách để khóa phiên bản và tái hiện lỗi. | Cần người phụ trách ổn định khi số ca tăng. |
| Phụ trách bộ đề | Dự kiến kiêm nhiệm khóa nhãn và giữ riêng tập đánh giá. | Cần người nội bộ phụ trách dữ liệu và quyền sửa nhãn. |
| Trưởng an toàn | Đề nghị hỗ trợ 4 giờ rà bộ đề và tiêu chí dừng. | Tăng thời lượng thẩm định khi xét Mức 2. |
| Kỹ sư hạ tầng | Một tổ có thể ghi hồ sơ theo mẫu. | Cần tự động hóa nhật ký và truy lại phiên bản. |

## Thứ tự bổ sung ba vị trí

| Ưu tiên | Cách bổ sung | Vì sao ở thời điểm này |
| --- | --- | --- |
| 1 · Kỹ sư mô phỏng | Hợp tác bán thời gian trong 60 ngày đầu. | Cần tái hiện lỗi ngay từ lô đầu. Đây cũng là vị trí cần hỗ trợ trong kế hoạch 30 ngày. |
| 2 · Phụ trách bộ đề | Tự tuyển sau khi rà chi và nhu cầu cuối đợt thử. | Nhóm có thể kiêm nhiệm trong đợt đầu. Khi tăng số ca, cần người giữ độc lập tập đánh giá lâu dài. |
| 3 · Kỹ sư hạ tầng | Thuê ngoài theo gói bàn giao ở mốc sáu tháng. | Khi xét Mức 2, số ca tăng mới tạo nhu cầu tự động hóa log trên diện rộng. |

Trong tuần 1, điều phối xác nhận người kiêm nhiệm, lịch trực và 4 giờ rà an toàn. Nếu chi ngày 60 vượt 12 triệu đồng, hoãn tuyển và cắt lượt lặp.
