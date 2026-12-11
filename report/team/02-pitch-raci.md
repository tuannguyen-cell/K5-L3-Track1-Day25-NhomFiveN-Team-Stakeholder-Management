# Bài 2 · Đề xuất thử nghiệm và bảng RACI

[Bản nộp PDF · 1 trang](02-pitch-raci.pdf)

**Người nghe:** Người giữ ngân sách thử nghiệm phải giải trình khoản chi nếu giờ tiết kiệm không chuyển sang kiểm bộ đề. Tuấn xác minh thẩm quyền ký với đơn vị chủ quản trước khi trình.

## Pitch gửi người giữ ngân sách

Đề nghị anh/chị duyệt thử Shuttle AI trong mô phỏng 90 ngày với một tổ vận hành, trần chi 18 triệu đồng. Theo mô hình Day 24, nếu tổ chuyển được giờ giám sát sang kiểm bộ đề, lợi ích ròng ước tính là 2,17 triệu đồng/tháng và hoàn vốn sau 8,3 tháng. Ở kịch bản xấu, tổ hụt 860.000 đồng/tháng.

Để kiểm tra giả định, tổ bấm giờ trước và sau, ghi mã ca kiểm bộ đề tương ứng và báo chi lũy kế mỗi tuần. Nếu ngày 60 chi vượt 12 triệu đồng, nhóm hoãn tuyển và cắt lượt lặp. Xin anh/chị xác nhận trần chi cùng mốc rà soát trước khi khóa bộ đề trong tuần đầu.

## Phản biện và phản hồi

**Người giữ ngân sách:** “Làm sao tôi biết giờ tiết kiệm đã được dùng vào việc có ích?”

**Nhóm:** Trưởng vận hành chỉ ghi nhận giờ chuyển khi đối chiếu được với mã ca kiểm bộ đề. Báo cáo tuần đặt giờ thực chuyển cạnh chi lũy kế để người duyệt xem cả lợi ích lẫn chi phí. Khi có lỗi nghiêm trọng hoặc chi chạm 18 triệu đồng, tổ dừng lượt mới.

## Ai thực hiện và ai chịu trách nhiệm?

| Công việc / quyết định | R · thực hiện | A · chịu trách nhiệm cuối | C · hỏi trước | I · báo sau |
| --- | --- | --- | --- | --- |
| Khóa nhãn và phiên bản bộ đề | Kỹ sư mô phỏng | Phụ trách bộ đề | Trưởng an toàn, người trực | Trưởng vận hành |
| Chạy ca, ghi mã ca, phiên bản và ngoại lệ | Người trực ca | Trưởng vận hành | Kỹ sư mô phỏng | Phụ trách bộ đề |
| Rà chi và giờ thực chuyển hằng tuần | Trưởng vận hành | Điều phối dự án | Người trực ca | Người giữ ngân sách |
| Tạm dừng hệ thống mô phỏng và khóa lượt mới khi chạm ngưỡng | Người trực ca | Trưởng vận hành | Trưởng an toàn chốt ngưỡng trước lô đầu | Điều phối, người giữ ngân sách |
| Xin quyết định dùng chính thức trong phạm vi mô phỏng, gửi hồ sơ cho đơn vị chủ quản | Trưởng vận hành | Điều phối dự án | Trưởng an toàn, phụ trách bộ đề | Người trực ca, kỹ sư mô phỏng |

Người trực ngắt ngay khi chạm ngưỡng. Dòng cuối giao điều phối trách nhiệm trình hồ sơ. Đơn vị chủ quản xác nhận người có quyền ký. Trong tuần 1, Tuấn xác minh người ký và Thắng xác nhận phân vai với trưởng vận hành. Ngày 90 chỉ trình xét Mức 1 nếu có ít nhất 600 ca giữ riêng, 0 lỗi nghiêm trọng, ít nhất 95% hồ sơ đầy đủ và chi dưới trần.

Nguồn ước tính: [Mô hình kinh tế Day 24, slide 1 và sheet 6](https://github.com/tuannguyen-cell/K5-Track1-Day24-2A202604121-NguyenVanTuan-AI-Product-Economics/blob/main/ngay-24/slide-trinh-bay.md).
