---
name: create-issue
description: >
  Tạo issue luyện tập CI/CD cho học viên: duyệt ISSUE_HISTORY.md để tránh trùng và
  nâng độ khó dần, chọn ngẫu nhiên 1/2/3 repo, gài một lỗi thật, xác nhận pipeline
  đỏ đúng nguyên nhân, rồi chỉ báo đã có issue mới. Tuyệt đối không mô tả đã thay đổi
  gì, ở đâu, cũng không gợi ý cách fix hay vị trí cần fix. Use when asked to create a
  practice issue, inject a CI/CD bug, or "tạo issue cho học viên".
license: MIT
metadata:
  category: ci-cd
  difficulty: instructor
---

# Create Issue — bài luyện CI/CD cho học viên

Gài một lỗi **thật, tái hiện được trên CI** để học viên tự đọc log và sửa. Mục tiêu là
dạy debug, không phải đố mẹo.

## Khi nào dùng

- Người dùng nhờ "tạo issue / gài lỗi / âm thầm tạo issue cho học viên".
- Cần một pipeline đỏ có nguyên nhân rõ ràng để học viên điều tra.

## Đầu vào

- `repo`: tuỳ chọn; mặc định chọn ngẫu nhiên 1/2/3 repo.
- `độ khó`: tuỳ chọn; mặc định theo lộ trình nâng dần.
- `chủ đề`: tuỳ chọn.

## Bước 0 — Duyệt lịch sử (bắt buộc)

Đọc `ISSUE_HISTORY.md` ở gốc thư mục `cicd` **trước khi làm bất cứ thứ gì**.

- Lập danh sách hiện có: ID, repo, loại nguyên nhân gốc, độ khó, trạng thái.
- **Chống trùng:** không tạo issue cùng repo + cùng loại nguyên nhân + cùng triệu chứng.
  Muốn dạy lại chủ đề cũ thì phải đổi biến thể hoặc nâng độ khó.
- **Bảng chống trùng (bắt buộc):** với mỗi issue đã có, ghi ra bộ ba
  `workflow | bước fail | lớp nguyên nhân`. Trước khi gài, viết nguyên nhân dự kiến
  thành **một câu**, rồi đối chiếu:
  - trùng **cùng bước fail** dù khác giá trị (7 vs 8 vs 40 ký tự, đổi tên biến,
    đảo chiều so sánh) → **vẫn là trùng**, phải chọn lớp nguyên nhân khác;
  - trùng **lớp nguyên nhân** (lệch tag, lệch hợp đồng response, thiếu `permissions`,
    thiếu env, cache key, thứ tự bước...), chỉ khác repo → coi như trùng;
  - chỉ được coi là khác khi khác **cả** bước fail **và** lớp nguyên nhân. Ghi bộ ba
    này vào section issue mới ở `ISSUE_HISTORY.md` để lần sau đối chiếu.
- **Issue chưa xong:** nếu còn issue 🟡 Đang mở hoặc 🔧 Đang xử lý, dừng lại, báo người
  dùng và hỏi trước khi tạo issue mới.
- Xác định độ khó kế tiếp theo lộ trình bên dưới.

## Lộ trình độ khó

| Mức | Tên | Đặc điểm | Ví dụ |
|---|---|---|---|
| L1 | Nhận biết | Lỗi lộ rõ trong log, một file | typo tên script, sai version action |
| L2 | Cơ bản | Sai cấu hình một bước | thiếu bước, sai path, thiếu env |
| L3 | Trung bình | Phụ thuộc giữa các bước/file | lock lệch, cache key, artifact path, thứ tự bước |
| L4 | Nâng cao | Liên repo / chuỗi CI → CD | dispatch payload, GitOps tag, kustomize, ArgoCD sync |
| L5 | Chuyên sâu | Khó tái hiện / nhiều điều kiện | concurrency, permission, multi-arch, cache, flaky |

Quy tắc nâng dần:

- Chưa có issue nào đã xong → bắt đầu **L1**.
- Có issue đã xong → `độ khó kế tiếp = max(độ khó đã xong) + 1`, tối đa **L5**.
- Không nhảy cóc quá 1 mức. Người dùng chỉ định khác thì tôn trọng nhưng cảnh báo.
- Nếu người dùng chỉ định độ khó, vẫn phải qua bước chống trùng.

## Chọn phạm vi repo (ngẫu nhiên)

| Độ khó | Phạm vi |
|---|---|
| L1–L2 | 1 repo |
| L3 | random 1 hoặc 2 repo |
| L4–L5 | random 2 hoặc 3 repo |

Chọn repo ngẫu nhiên, ví dụ:

```bash
case "$LEVEL" in
  L1|L2) scope=1 ;;
  L3)    scope=$(( RANDOM % 2 + 1 )) ;;
  *)     scope=$(( RANDOM % 2 + 2 )) ;;
esac
printf '%s\n' githubactions githubactions_java githubactions_gitops | shuf -n "$scope"
```

Sau khi chọn, **đọc workflow hiện tại** của (các) repo đó trước khi thiết kế lỗi.

## Danh mục lỗi gợi ý

Không lặp lại loại lỗi đã dùng ở cùng repo nếu chưa đổi biến thể / nâng độ khó.

| Phạm vi | L1–L2 | L3 | L4–L5 |
|---|---|---|---|
| `githubactions` | typo script, sai version action | lock lệch, cache `npm`, artifact path | docker, dispatch sang Java, concurrency |
| `githubactions_java` | sai `java-version`, typo `mvnw` | Maven cache, profile test, jar path | integration với Node, docker, dispatch |
| `githubactions_gitops` | sai tên app/path | lỗi YAML/kustomize, `newTag` | ArgoCD app, sync policy, manifest lệch |
| 2–3 repo | — | Node ↔ Java (dispatch, ref, port) | CI → GitOps (`newTag`, image), ArgoCD sync |

Lưu ý: workflow hiện tại đã được rút gọn, có thể phải thêm tạm một bước để gài lỗi
mức cao. Vẫn giữ **một nguyên nhân gốc duy nhất**.

## Quy trình gài

1. Chọn đúng **một** nguyên nhân gốc từ danh mục, khớp độ khó và phạm vi đã chọn.
2. Sửa nhỏ nhất có thể, ưu tiên không đụng code ứng dụng.
3. Commit với message trung tính, không gợi ý lỗi (ví dụ `ci: simplify pipeline`,
   `chore: add dependency`). Ngay sau khi commit, ghi lại commit hiện tại của từng repo
   (`git -C <repo> rev-parse --short HEAD`) làm **commit mốc** — đây là điểm bắt đầu
   lịch sử git để member đối chiếu các commit sửa của mình. Chỉ push khi người dùng cho phép.
4. **Xác nhận pipeline đỏ đúng nguyên nhân** trước khi giao:

   ```bash
   gh run list -R kahnpott9r/<repo> -L 3
   gh run view <run-id> -R kahnpott9r/<repo> --json status,conclusion,jobs \
     --jq '{status,conclusion,failed:[.jobs[].steps[]|select(.conclusion=="failure")|.name]}'
   ```

   Nếu pipeline xanh → sửa lại cách gài và chạy lại. Không giao bài chưa tái hiện được.
5. **Ghi vào `ISSUE_HISTORY.md`**: thêm dòng vào bảng theo dõi với đúng `Độ khó`,
   trạng thái 🟡 Đang mở, kèm cột `Commit mốc` dạng `repo@hash` (nhiều repo thì liệt kê
   từng repo). Mục Nguyên nhân gốc / Cách xử lý để trống hoặc ghi
   "ẩn tới khi học viên xong".
6. **Phản hồi đúng mẫu tối giản** (xem bên dưới): chỉ báo đã xuất hiện issue mới.
7. **Khi học viên báo xong**: chạy skill `review-fix-issue` để chấm bài; skill đó sẽ
   xem `git -C <repo> log --oneline <commit mốc>..HEAD`
   để đối chiếu các commit sửa của member, kiểm tra run, xác nhận chẩn đoán, điền
   Nguyên nhân gốc / Cách xử lý / Xác minh (kèm hash commit sửa) rồi đổi sang ✅ Đã xong.

## Nhiều repo

- Một lỗi có thể lan qua 2–3 repo nhưng chỉ có **một nguyên nhân gốc**.
- Chỉ cần push (các) repo liên quan để pipeline tương ứng đỏ.
- **Không nêu** repo nào đỏ hay repo nào là nguồn gốc; member tự tìm.
- Không gài hai lỗi độc lập ở hai repo để "cho khó".

## Phản hồi cho member (bắt buộc)

Skill tự gài bug và tự xác minh. Trong suốt quá trình đó **không viết ra bất kỳ chữ nào**
cho tới câu trả lời cuối: chỉ gọi tool, không thông báo kế hoạch, không "mình sẽ...",
không nêu phạm vi / độ khó / repo đã chọn. Sau đó **chỉ trả lời đúng một câu**:

> Đã xuất hiện issue mới: pipeline CI/CD đang fail. Bạn tự điều tra phạm vi, nguyên nhân và cách xử lý.

Câu duy nhất này không được thêm phạm vi, số repo, độ khó hay tên repo. Tuyệt đối không mô tả:

- repo nào, workflow / file / bước nào;
- đã thay đổi gì, thêm/xoá dòng nào, commit nào;
- số repo, số lỗi, tên dependency, thông báo lỗi;
- hướng fix hoặc gợi ý điều tra.

Mọi chi tiết kỹ thuật chỉ ghi vào `ISSUE_HISTORY.md` (tài liệu nội bộ của giảng viên),
không nhắc lại trong chat và không đưa cho member tới khi issue xong.

## Quy tắc cứng

- Chỉ **một** nguyên nhân gốc cho mỗi issue.
- Luôn duyệt lịch sử trước; không tạo trùng, không nhảy cóc độ khó.
- Skill tự gài bug; không mô tả quá trình hay diff.
- Không nêu repo / file / bước / dependency / dòng lỗi / cách fix.
- Không nêu số repo hay phạm vi ảnh hưởng.
- Không thông báo kế hoạch/tiến trình trước khi xong (không "Phạm vi ngẫu nhiên: ...",
  không "Mình sẽ dựng lỗi L5 ở ...", không "đang kiểm tra ..."); text nào trước câu cuối
  cũng là rò rỉ.
- Chỉ phản hồi đúng mẫu "Đã xuất hiện issue mới...".
- Không gợi ý lệnh sửa (kể cả "thử chạy lại", "thử npm install").
- Không đụng production, secret thật hay hạ tầng ngoài repo luyện.
- Không tự sửa hộ khi học viên chưa yêu cầu.
- Học viên bí: chỉ đặt câu hỏi gợi mở, không đưa đáp án.

## Mẫu dòng theo dõi

```md
| ID | Repo | Tiêu đề | Độ khó | Mức độ | Trạng thái | Ngày tạo | Ngày xong | Commit mốc |
|---|---|---|---|---|---|---|---|---|
| ISSUE-00X | `<repo1>, <repo2>` | <tiêu đề ngắn> | L3 | Cao | 🟡 Đang mở | YYYY-MM-DD | — | `<repo1>@<hash>, <repo2>@<hash>` |
```

## Anti-pattern

- Gài nhiều lỗi độc lập cùng lúc để "khó hơn".
- Gài lại cùng bước fail với chỉ một giá trị khác (7/8/40 ký tự, đổi tên biến) rồi coi là issue mới.
- Mở đầu bằng "Phạm vi ngẫu nhiên: ..." hoặc "Mình sẽ dựng lỗi L5 ...".
- Mô tả đã sửa file nào, commit nào, repo nào trong phản hồi.
- Tạo issue trùng chủ đề với issue đã xong mà không đổi biến thể/độ khó.
- Nhảy từ L1 lên L5 khi chưa có nền.
- Viết "kiểm tra bước npm ci" hoặc "xem package.json" trong phản hồi.
- Giao bài khi chưa chạy thử pipeline.
- Tiết lộ root cause trong lúc học viên đang debug.
