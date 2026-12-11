# Bài 2 · Pitch kết luận trước và RACI

## Stakeholder chính

- Người / vai trò: **Người giữ ngân sách thử nghiệm** (nhóm giữ hài lòng, thận trọng ở [Bài 1](01-stakeholder.md)). Đây là người duyệt đề xuất do nhóm tạm chọn; thẩm quyền ký còn là giả định, điều phối dự án xác nhận với đơn vị chủ quản trước khi trình.
- Mối lo chính: tiền chi ra vượt trần 18 triệu đồng, hoặc giờ công "tiết kiệm" chỉ có trên giấy mà không thực sự chuyển sang kiểm bộ đề. Khi đó người giữ ngân sách đã ký chi nhưng không thu về lợi ích, và theo kịch bản xấu của mô hình Day 24 mỗi tổ hụt 860.000 đồng/tháng. Chính họ phải giải trình khoản chi này với đơn vị chủ quản.

## Pitch của nhóm · tối đa nửa trang

- **Kết luận / đề xuất:** Đề nghị anh/chị duyệt **thử nghiệm mô phỏng Shuttle AI trong 90 ngày với một tổ vận hành, trần chi 18 triệu đồng**. Đây là duyệt thử có kiểm soát, chưa phải quyết định dùng chính thức.
- **Lý do:** (1) Theo mô hình Day 24, lợi ích ròng cơ sở là 2,17 triệu đồng/tổ/tháng nếu giờ giám sát lặp được chuyển sang kiểm bộ đề. (2) Rủi ro có giới hạn: khoản mất tối đa là 18 triệu đồng vì chạm trần là dừng lượt mới. Ở kịch bản cơ sở, một tổ hoàn vốn sau 8,3 tháng. Ở kịch bản xấu, tổ hụt 860.000 đồng mỗi tháng và không bao giờ hoàn vốn; dấu hiệu này phải lộ ra trước mốc ngày 60 để kịp cắt chi. (3) Thử trên một tổ là cách rẻ nhất để biết con số 2,17 triệu đồng có đúng hay không trước khi đề nghị mở rộng.
- **Bằng chứng:** Ba ước tính (2,17 triệu đồng, 8,3 tháng, 860.000 đồng/tháng) lấy từ slide 1 [mô hình kinh tế Day 24](https://github.com/tuannguyen-cell/K5-Track1-Day24-2A202604121-NguyenVanTuan-AI-Product-Economics/blob/main/ngay-24/slide-trinh-bay.md) (giờ công theo sheet 6) và vẫn là ước tính, chưa đo thực tế. Trong thử nghiệm, tổ vận hành bấm giờ trước và sau, ghi số giờ thực sự chuyển sang kiểm bộ đề. Mỗi tuần, Trưởng vận hành gửi anh/chị báo cáo chi lũy kế và giờ thực chuyển. Ngày 60, nếu chi vượt 12 triệu đồng thì hoãn tuyển và cắt lượt lặp. Ngày 90 chỉ đề nghị xét Mức 1 khi đủ ít nhất 600 ca giữ riêng, 0 lỗi nghiêm trọng, ít nhất 95% hồ sơ đầy đủ và chi dưới trần.
- **Việc cần quyết định:** Người giữ ngân sách duyệt trần 18 triệu đồng cho một tổ và đồng ý ngưỡng cắt giảm ngày 60, **trước khi nhóm khóa bộ đề trong tuần 1**. Nếu đơn vị chủ quản xác nhận người ký là người khác, nhóm chuyển pitch sang đúng người đó và giữ nguyên nội dung.

**Phản biện có khả năng gặp:** "Bấm giờ thì tổ nào cũng báo được là tiết kiệm. Nếu giờ đó không thực sự dùng để kiểm bộ đề, tôi vẫn mất 18 triệu đồng mà không có gì để giải trình."

**Câu trả lời:** Nhóm không xin anh/chị tin vào con số 2,17 triệu đồng mà xin tiền để kiểm nó. (1) Giờ chỉ được tính là "chuyển" khi gắn với mã ca kiểm bộ đề trong hồ sơ, không tính theo tự khai. (2) Báo cáo tuần đặt chi lũy kế cạnh giờ thực chuyển, nên nếu hai đường lệch nhau anh/chị thấy ngay từ tuần đầu. (3) Ngày 60 là điểm cắt: nếu giờ chuyển không có hoặc chi vượt 12 triệu đồng, nhóm hoãn tuyển, cắt lượt lặp và có thể đề nghị dừng. Phần chi khi đó còn dưới trần và vẫn đổi được thành kết luận "không nên mở rộng". (4) Ngày 90, nếu không đạt đủ điều kiện Mức 1, hồ sơ ghi rõ là không đạt chứ không đề nghị mở rộng.

## RACI · 5–6 dòng

R: thực hiện · A: chịu trách nhiệm cuối · C: tham vấn · I: thông báo. Mỗi dòng đúng một A, ít nhất một R; AI không là A. Với việc của dự án, R và A thuộc team; stakeholder chỉ là A ở quyết định thuộc quyền của họ và cần được xác nhận.

| Công việc / quyết định | R | A | C | I |
| --- | --- | --- | --- | --- |
| Khóa nhãn và phiên bản bộ đề trước khi chạy | Kỹ sư mô phỏng | Phụ trách bộ đề | Trưởng an toàn, người trực ca | Trưởng vận hành |
| Chạy ca và ghi mã ca, phiên bản, ngoại lệ vào hồ sơ | Người trực ca | Trưởng vận hành | Kỹ sư mô phỏng | Phụ trách bộ đề |
| Đối chiếu chi lũy kế và giờ thực chuyển sang kiểm bộ đề mỗi tuần | Trưởng vận hành | Điều phối dự án | Người trực ca | Người giữ ngân sách |
| Tạm dừng hệ thống mô phỏng và khóa lượt mới khi có lỗi nghiêm trọng hoặc chi chạm 18 triệu đồng | Người trực ca | Trưởng vận hành | Trưởng an toàn (thống nhất tiêu chí trước đợt thử) | Điều phối dự án, người giữ ngân sách |
| Xin quyết định dùng chính thức trong phạm vi mô phỏng, lập hồ sơ kết quả và chuyển đơn vị chủ quản | Trưởng vận hành | Điều phối dự án | Trưởng an toàn, phụ trách bộ đề | Người trực ca, kỹ sư mô phỏng |

Đây là phân vai đề xuất cho tổ thử nghiệm. Các vai trò ở cột R và A thuộc tổ dự án. Người trực được ngắt ngay khi chạm ngưỡng. Ở dòng cuối, điều phối chịu trách nhiệm gửi hồ sơ và ghi nhận quyết định. Trước khi gửi, điều phối hỏi đơn vị chủ quản ai có quyền ký. Tại ngày 90, hồ sơ chỉ đề nghị xét Mức 1 nếu đạt ít nhất 600 ca giữ riêng, 0 lỗi nghiêm trọng, ít nhất 95% hồ sơ đầy đủ và chi dưới trần.

**Soát thẩm quyền khi ghép (Thắng):** cả 5 dòng đều có đúng một A là người, có ít nhất một R và không dòng nào để AI làm A. Người giữ ngân sách chỉ ở cột I, vì RACI ghi việc của tổ dự án. Quyết định duyệt thử 90 ngày thuộc quyền của người giữ ngân sách và được xin riêng trong pitch. Quyết định dùng chính thức do đơn vị chủ quản ký, nằm ngoài RACI. Chỉ khi đơn vị chủ quản xác nhận người ký, nhóm mới ghi người đó làm A cho bước duyệt. Hai điểm còn là giả định và phải hỏi trước khi trình: (1) thẩm quyền ký trần 18 triệu đồng của người giữ ngân sách; (2) Trưởng vận hành và Người trực ca đồng ý giữ vai R/A như trong bảng. Điều phối dự án hỏi đơn vị chủ quản, Thắng hỏi Trưởng vận hành, cả hai trong tuần 1.

Pitch cá nhân 3 câu cho stakeholder khác được làm trong buổi: [phiếu nháp](../working/02-pitch-ca-nhan.md).
