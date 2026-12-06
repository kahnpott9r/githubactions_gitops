---
name: review-fix-issue
description: >
  Review bài sửa issue CI/CD của học viên: yêu cầu học viên mô tả triệu chứng và cách
  sửa, đối chiếu với các commit fix tính từ commit mốc trong ISSUE_HISTORY.md, đánh giá
  chẩn đoán và diff, bổ sung kiến thức liên quan, cập nhật ISSUE_HISTORY.md rồi gợi ý
  issue tiếp theo. Use when the learner says they fixed the issue, asks for a review,
  or "review fix", "tôi sửa xong rồi".
license: MIT
metadata:
  category: ci-cd
  difficulty: instructor
---

# Review Fix Issue — chấm bài sửa CI/CD

Chạy sau khi học viên báo đã sửa xong một issue. Mục tiêu: xác nhận họ hiểu đúng
nguyên nhân, kiểm tra fix thật sự ổn, bổ sung kiến thức, và dọn đường cho issue kế tiếp.

## Đầu vào

- Học viên đã báo sửa xong (issue 🟡 Đang mở hoặc 🔧 Đang xử lý).
- Mô tả của học viên; nếu chưa có thì yêu cầu theo mẫu ở Bước 1.

## Bước 1 — Lấy mô tả của học viên (trước khi xem diff)

Ưu tiên nghe học viên trước để biết họ thực sự hiểu gì. Nếu họ chỉ nói "xong rồi",
gửi đúng khối hint này và chờ trả lời:

```text
Mô tả giúp mình:
- Triệu chứng bạn thấy trên CI:
- Bạn tìm ra vấn đề ở đâu (workflow / file / bước):
- Nguyên nhân gốc bạn kết luận:
- Cách bạn sửa:
- Run CI xanh sau khi sửa (link hoặc run id):
- Điều bạn còn chưa chắc hoặc muốn hiểu thêm:
```

Không xem commit trước khi có mô tả, trừ khi học viên yêu cầu rõ.

## Bước 2 — Xác định issue và commit mốc

Đọc `ISSUE_HISTORY.md`, tìm issue đang mở (🟡/🔧) khớp với học viên.

- Lấy cột `Commit mốc` (`repo@hash`) và danh sách repo của issue.
- Không có commit mốc? Dùng commit gài lỗi ghi trong Timeline/Thông tin. Vẫn không có
  thì hỏi lại người tạo issue, không đoán.

## Bước 3 — Tìm các commit fix

Với mỗi repo thuộc issue:

```bash
git -C <repo> log --oneline <commit mốc>..HEAD
git -C <repo> show --stat <hash> [<hash> ...]
git -C <repo> diff <commit mốc>..HEAD
```

- Chỉ xét repo thuộc issue; commit ngoài phạm vi thì ghi chú, không tính là fix.
- Xác định commit nào là fix thật; bỏ qua commit cập nhật token/version của giảng viên.
- Repo nhiều người đóng góp thì lọc thêm theo tác giả của học viên.

## Bước 4 — Kiểm tra CI

```bash
gh run list -R kahnpott9r/<repo> -L 5
gh run view <run-id> -R kahnpott9r/<repo> --json status,conclusion,headSha,jobs \
  --jq '{status,conclusion,headSha,failed:[.jobs[].steps[]|select(.conclusion=="failure")|.name]}'
```

Yêu cầu: run tại (hoặc sau) commit fix phải **success**. Nếu run đỏ, chưa chạy, hoặc
xanh nhờ một commit khác thì nói rõ và yêu cầu chạy lại.

## Bước 5 — Nhận xét

Đối chiếu mô tả ở Bước 1 với diff:

| Mục | Câu hỏi |
|---|---|
| Chẩn đoán | Đúng nguyên nhân gốc chưa? Có dừng ở triệu chứng không? |
| Fix | Sửa đúng chỗ, tối thiểu, không xoá dependency/test để né lỗi? |
| Phạm vi | Có sửa lan sang file không liên quan, làm mất hành vi cũ? |
| Bền vững | Có xử lý trường hợp tương tự lần sau? Có thêm kiểm tra phòng ngừa? |
| Bằng chứng | Run xanh có đúng commit fix không? |

Phản hồi theo thứ tự: **Xác nhận** (đúng/sai, ngắn) → **Điểm tốt** → **Cần cải thiện**
→ **Kiến thức bổ sung**. Giải thích *vì sao* lỗi xảy ra, cách CI xử lý, cách phòng ngừa,
và 1–2 khái niệm liên quan (lock file, cache, artifact, dispatch, GitOps...) tuỳ issue.

### Khi fix chạy được nhưng chưa phải cách chuẩn nhất

Không im lặng cho qua chỉ vì CI đã xanh. Nêu rõ:

1. **Chỉ ra điểm chưa chuẩn:** fix triệu chứng thay vì nguyên nhân, hardcode giá trị,
   xoá/bỏ qua test, tắt bước CI, sửa quá rộng, đặt sai chỗ (sửa workflow thay vì lock,
   sửa app thay vì config...).
2. **Nêu rủi ro cụ thể:** lỗi sẽ tái diễn khi nào, che mất lỗi khác, gây lệch môi trường,
   khó bảo trì ra sao. Dẫn chứng bằng diff hoặc log, không nói chung chung.
3. **Đưa cách sửa chính xác nhất:** đúng file/bước, đoạn trước → sau tối thiểu, kèm lệnh
   kiểm tra. Giải thích vì sao cách này đúng bản chất và nên xử lý ở tầng nào.
4. **Nêu trade-off:** nếu cách của member chấp nhận được trong bối cảnh luyện tập (nhanh,
   ít rủi ro), nói rõ; nếu không, khuyến nghị sửa lại và chạy CI lại.
5. **Để member tự áp dụng:** không commit hộ, không dán cả file; chỉ đưa diff đủ để họ sửa.

Chỉ tập trung vào issue vừa rồi, không mở rộng sang refactor không liên quan.

Quy tắc giao tiếp:

- Khen cụ thể, chỉ lỗi cụ thể, không dài dòng.
- Học viên chẩn đoán sai: chỉ ra bằng chứng trong log/diff, không chỉ nói "sai".
- Không tự sửa hộ; nhưng luôn nêu cách sửa chuẩn nhất nếu fix của họ chưa tối ưu.
- Không tiết lộ nội dung issue tiếp theo.

## Bước 6 — Cập nhật `ISSUE_HISTORY.md`

- Điền `Nguyên nhân gốc`, `Cách xử lý` (kèm hash commit fix), `Xác minh`
  (run id + kết quả), `Bài học / phòng ngừa`.
- Đổi trạng thái sang ✅ Đã xong, điền `Ngày xong`, cập nhật phần Tổng quan
  (số đã xong, độ khó gần nhất, issue kế tiếp).
- Giữ nguyên `Commit mốc` gốc; hash commit fix ghi trong phần Xác minh / Cách xử lý.

## Bước 7 — Gợi ý issue tiếp theo

Theo lộ trình của `create-issue`: `độ khó kế tiếp = max(độ khó đã xong) + 1`, tối đa
**L5**. Nếu học viên muốn giữ mức cũ thì tôn trọng nhưng cảnh báo.

Kết thúc bằng một câu hỏi, ví dụ:

> Bạn muốn tạo issue tiếp theo ở mức L5 không?

Chỉ khi học viên đồng ý mới chạy skill `create-issue` (vẫn duyệt lịch sử, chống trùng).
Không tự tạo issue mới khi chưa được đồng ý.

## Quy tắc cứng

- Phải có mô tả của học viên trước khi chấm diff.
- Xác định commit fix từ `Commit mốc`, không đoán mò.
- Chỉ chấm repo thuộc issue; không lấy commit ngoài phạm vi làm bằng chứng.
- Không chấp nhận fix né lỗi (xoá dependency, bỏ test, tắt bước CI) mà không nêu rõ.
- Fix xanh nhưng chưa chuẩn vẫn phải chỉ ra cách sửa đúng nhất kèm lý do và trade-off.
- Cập nhật `ISSUE_HISTORY.md` trước khi gợi ý issue tiếp theo.
- Không tự sửa code hộ, không đụng production/secret/hạ tầng ngoài repo luyện.

## Anti-pattern

- Chấm xong mới hỏi học viên đã làm gì.
- Khen chung chung "fix tốt" mà không đối chiếu diff.
- Đọc nhầm commit của giảng viên thành commit fix của học viên.
- Bỏ qua việc CI xanh có đúng commit hay không.
- Cho qua fix né lỗi hoặc chưa tối ưu chỉ vì pipeline đã xanh.
- Tự tạo issue tiếp theo khi học viên chưa đồng ý.
- Giải thích lan man, dài dòng, không gắn với lỗi vừa rồi.
