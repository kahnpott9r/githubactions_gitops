# Lịch sử Issue — CI/CD

Tài liệu theo dõi các issue của 3 repo luyện CI/CD:

- [githubactions](https://github.com/kahnpott9r/githubactions) — app Node.js
- [githubactions_java](https://github.com/kahnpott9r/githubactions_java) — app Spring Boot
- [githubactions_gitops](https://github.com/kahnpott9r/githubactions_gitops) — manifest + ArgoCD

## Tổng quan

| Chỉ số | Giá trị |
|---|---|
| Tổng issue | 5 |
| Đã xong | 5 |
| Đang mở | 0 |
| Tiến độ | **5/5 (100%)** |
| Độ khó gần nhất | L5 |
| Issue kế tiếp | — (đã đạt L5) |

## Bảng theo dõi

| ID | Repo | Tiêu đề | Độ khó | Mức độ | Trạng thái | Ngày tạo | Ngày xong | Commit mốc |
|---|---|---|---|---|---|---|---|---|
| ISSUE-001 | `githubactions` | CI fail vì `package.json` và `package-lock.json` lệch nhau | L3 | Cao | ✅ Đã xong | 2026-12-06 | 2026-12-06 | `githubactions@6a808ed` |
| ISSUE-002 | `githubactions_java`, `githubactions` | Pipeline đỏ ở job tích hợp liên repo | L4 | Cao | ✅ Đã xong | 2026-12-06 | 2026-12-06 | `githubactions_java@e2acbaf, githubactions@d7222ab` |
| ISSUE-003 | `githubactions_gitops`, `githubactions` | Pipeline GitOps đỏ sau khi CI cập nhật image tag | L5 | Cao | ✅ Đã xong | 2026-12-06 | 2026-12-06 | `githubactions_gitops@7f7cd98, githubactions@16a98a5` |
| ISSUE-004 | `githubactions` | CI đỏ khi bot cập nhật repo GitOps | L5 | Cao | ✅ Đã xong | 2026-12-06 | 2026-12-06 | `githubactions@b4ad99e` |
| ISSUE-005 | `githubactions_java`, `githubactions` | Integration job đỏ khi chờ app Node sẵn sàng | L5 | Cao | 🟡 Đang mở | 2026-12-06 | — | `githubactions_java@7a44537, githubactions@9402b97` |

---

## ISSUE-001 — CI fail vì `package.json` và `package-lock.json` lệch nhau

### Thông tin

| Trường | Giá trị |
|---|---|
| ID | ISSUE-001 |
| Repo | `githubactions` |
| Commit mốc | `githubactions@6a808ed` |
| Workflow | `.github/workflows/ci.yml` |
| Độ khó | L3 — phụ thuộc giữa `package.json` và lock |
| Mức độ | Cao — chặn toàn bộ pipeline |
| Trạng thái | ✅ Đã xong |
| Người xử lý | kahnpott9r |
| Ngày tạo | 2026-12-06 |
| Ngày hoàn thành | 2026-12-06 |
| Run lỗi | [47602529891](https://github.com/kahnpott9r/githubactions/actions/runs/47602529891) |
| Run xác minh | [47605251889](https://github.com/kahnpott9r/githubactions/actions/runs/47605251889) |

### Triệu chứng

- Pipeline CI trên nhánh `main` chuyển đỏ sau khi push.
- Pipeline trước đó vẫn xanh; chạy test/build ở máy local vẫn bình thường.
- Job dừng ngay ở bước `npm ci`, các bước `npm test` và `npm run build` bị skip.

### Nguyên nhân gốc

`package.json` và `package-lock.json` không còn đồng bộ:

- Commit [6a808ed](https://github.com/kahnpott9r/githubactions/commit/6a808ed) thêm `eslint` vào `devDependencies` trong `package.json`.
- Không có thay đổi tương ứng trong `package-lock.json`.
- `npm ci` cài đúng theo lock và từ chối chạy khi phát hiện dependency trong `package.json` không có trong lock:

  ```
  npm error `npm ci` can only install packages when your package.json and
  package-lock.json ... are in sync.
  npm error Missing: eslint@9.39.5 from lock file
  ```

Trong khi đó local dùng `node_modules` có sẵn hoặc `npm install` (tự cập nhật lock) nên không thấy lỗi → kiểu lỗi "works on my machine, fails in CI".

### Cách xử lý

- Giữ `eslint` trong `devDependencies` (không xoá dependency để né lỗi).
- Chạy `npm install` để đồng bộ lock, commit phần `package-lock.json` thay đổi.
- Commit [d7222ab](https://github.com/kahnpott9r/githubactions/commit/d7222ab) "fix package lock for build": `package-lock.json` +1179 / -5, bổ sung toàn bộ cây `eslint` và `@eslint-community/*`.

### Xác minh

Run [47605251889](https://github.com/kahnpott9r/githubactions/actions/runs/47605251889): **success** trong 12s.

| Bước | Kết quả |
|---|---|
| `actions/checkout@v4` | ✅ |
| `actions/setup-node@v4` | ✅ |
| `npm ci` | ✅ |
| `npm test` | ✅ |
| `npm run build` | ✅ |

### Bài học / phòng ngừa

- Mỗi lần sửa dependency trong `package.json` phải commit kèm `package-lock.json`.
- Dùng thống nhất `npm ci` ở CI (cài theo lock, tất định) thay vì `npm install`.
- Có thể thêm bước kiểm tra `npm ci --dry-run` hoặc lint lock trong CI để bắt lệch sớm.

### Timeline

| Thời điểm | Sự kiện |
|---|---|
| 2026-12-06 | Thêm `eslint` vào `package.json` không kèm lock (commit `6a808ed`) |
| 2026-12-06 | CI run `47602529891` đỏ tại `npm ci` |
| 2026-12-06 | Điều tra log, xác định lệch lock |
| 2026-12-06 | Đồng bộ lock, commit `d7222ab` |
| 2026-12-06 | CI run `47605251889` xanh, đóng issue |

---

## ISSUE-002 — Pipeline đỏ ở job tích hợp liên repo

### Thông tin

| Trường | Giá trị |
|---|---|
| ID | ISSUE-002 |
| Repo | `githubactions_java`, `githubactions` |
| Commit mốc | `githubactions_java@e2acbaf` |
| Workflow | `.github/workflows/ci.yml` (repo Java) |
| Độ khó | L4 — liên repo / chuỗi CI |
| Mức độ | Cao — job `integration` đỏ, chặn pipeline |
| Trạng thái | ✅ Đã xong |
| Người xử lý | kahnpott9r |
| Ngày tạo | 2026-12-06 |
| Ngày hoàn thành | 2026-12-06 |
| Run lỗi | [47608751915](https://github.com/kahnpott9r/githubactions_java/actions/runs/47608751915) |
| Run xác minh | [47611713049](https://github.com/kahnpott9r/githubactions_java/actions/runs/47611713049) |

### Triệu chứng

- Pipeline CI của repo Java đỏ trên nhánh `main`.
- Job `build` xanh; job `integration` dừng ở bước checkout thứ hai, các bước sau bị skip.

### Nguyên nhân gốc

Job `integration` checkout repo Node (`kahnpott9r/githubactions`) nhưng dùng `ref: ${{ github.sha }}`. `github.sha` là SHA của repo **đang chạy workflow** (repo Java), không tồn tại trong repo Node. `actions/checkout` chạy `git fetch origin <sha>` trên repo Node nên GitHub trả `upload-pack: not our ref` và job dừng ngay ở bước checkout thứ hai.

### Cách xử lý

- Commit [4ec6810](https://github.com/kahnpott9r/githubactions_java/commit/4ec6810) đổi `ref: ${{ github.sha }}` → `ref: main` (nhánh deploy của repo Node), đồng thời comment dòng `token: ${{ secrets.GITOPS_REPO_TOKEN }}` không cần thiết.
- Chỉ sửa workflow repo Java; không đụng code ứng dụng hay repo Node.

### Xác minh

- Run [47611713049](https://github.com/kahnpott9r/githubactions_java/actions/runs/47611713049): **success** tại commit `4ec6810` (headSha khớp), 46s.
- Job `build` và `integration` đều xanh; các bước `Run integration tests` và `Wait for Node app` chạy thật, không bị skip.

### Bài học / phòng ngừa

- `github.sha`/`github.ref` thuộc repo đang chạy workflow; khi checkout repo khác phải dùng ref/SHA **của repo đích**.
- `ref: main` là floating ref: CI Java luôn test với Node mới nhất, nên Node đổi có thể làm Java đỏ dù Java không đổi. Nếu cần tái lập, pin tag/SHA hoặc truyền SHA qua `workflow_dispatch`/`repository_dispatch`.
- Checkout repo public không cần PAT; `GITHUB_TOKEN` mặc định đủ quyền đọc. Hạn chế thêm secret không cần thiết.

### Timeline

| Thời điểm | Sự kiện |
|---|---|
| 2026-12-06 | Thêm job integration dùng sai ref (commit `e2acbaf`) |
| 2026-12-06 | CI run `47608751915` đỏ tại checkout repo Node |
| 2026-12-06 | Thử thêm token (commit `de95836`), CI vẫn đỏ |
| 2026-12-06 | Đổi `ref: main` (commit `4ec6810`) |
| 2026-12-06 | CI run `47611713049` xanh, đóng issue |

---

## ISSUE-003 — Pipeline GitOps đỏ sau khi CI cập nhật image tag

### Thông tin

| Trường | Giá trị |
|---|---|
| ID | ISSUE-003 |
| Repo | `githubactions_gitops`, `githubactions` |
| Commit mốc | `githubactions_gitops@7f7cd98, githubactions@16a98a5` |
| Workflow | `.github/workflows/validate.yml` (repo GitOps) |
| Độ khó | L5 — chuỗi CI → CD, nhiều điều kiện |
| Mức độ | Cao — GitOps pipeline đỏ, chặn deploy |
| Trạng thái | ✅ Đã xong |
| Người xử lý | kahnpott9r |
| Ngày tạo | 2026-12-06 |
| Ngày hoàn thành | 2026-12-06 |
| Run lỗi | [47620015076](https://github.com/kahnpott9r/githubactions_gitops/actions/runs/47620015076) |
| Run xác minh | Node [47632272592](https://github.com/kahnpott9r/githubactions/actions/runs/47632272592) + GitOps [47632348148](https://github.com/kahnpott9r/githubactions_gitops/actions/runs/47632348148) |

### Triệu chứng

- Push vào repo Node: pipeline CI của Node **xanh**.
- Sau đó pipeline validate của repo GitOps **đỏ** tại bước kiểm tra image tag.

### Nguyên nhân gốc

`update-gitops` của repo Node tính `TAG="sha-${GITHUB_SHA}"` — full 40 ký tự — trong khi `docker/metadata-action` với `type=sha,prefix=sha-` push image với tag 7 ký tự. GitOps validate từ chối tag không khớp `sha-<7>`; Node CI vẫn xanh vì bước push GitOps thành công.

### Cách xử lý

- Commit [f514cd1](https://github.com/kahnpott9r/githubactions/commit/f514cd1) đổi `TAG="sha-${GITHUB_SHA}"` → `TAG="sha-${GITHUB_SHA::7}"`, khớp tag image do metadata-action tạo.
- Bot commit [ed89bbc](https://github.com/kahnpott9r/githubactions_gitops/commit/ed89bbc) cập nhật `apps/node-app/kustomization.yaml` sang `newTag: sha-f514cd1`.
- Không sửa/nới guard ở GitOps để né lỗi.

### Xác minh

- Run GitOps [47620015076](https://github.com/kahnpott9r/githubactions_gitops/actions/runs/47620015076): failure đúng bước `Kiểm tra image tag`, lỗi `newTag 'sha-16a98a5841e29bb2a0e34d929c4cdc147ff50715' không đúng định dạng sha-<7 ký tự>`.
- Node run [47619917596](https://github.com/kahnpott9r/githubactions/actions/runs/47619917596): success toàn bộ, gồm `Build & push image` và `Update image tag in GitOps repo` → xác nhận lỗi nằm ở chuỗi CI → GitOps, không phải Node build.
- Sau fix: Node run [47632272592](https://github.com/kahnpott9r/githubactions/actions/runs/47632272592) success tại `f514cd1`; Docker push tag `sha-f514cd1`; GitOps run [47632348148](https://github.com/kahnpott9r/githubactions_gitops/actions/runs/47632348148) success tại `ed89bbc`, bước `Kiểm tra image tag` xanh.

### Bài học / phòng ngừa

- Tag trong GitOps phải trùng **đúng tag image đã push**, không chỉ cùng format; nên truyền tag thật từ job Docker (output) thay vì tính lại ở job sau.
- CI xanh chưa chắc CD xanh: bot push bằng PAT trigger GitOps workflow, còn `GITHUB_TOKEN` thì không.
- Guard ở GitOps giúp fail-fast nhưng root cause vẫn ở producer; sửa producer, không nới guard.

### Timeline

| Thời điểm | Sự kiện |
|---|---|
| 2026-12-06 | Thêm kiểm tra image tag ở GitOps (commit `9ae6b99`) |
| 2026-12-06 | Node CI push image và cập nhật GitOps (commit `16a98a5`) |
| 2026-12-06 | GitOps commit `7f7cd98`, run `47620015076` đỏ tại kiểm tra tag |
| 2026-12-06 | Đổi sang short SHA (commit `f514cd1`) |
| 2026-12-06 | Node run `47632272592` xanh, bot commit `ed89bbc` cập nhật `sha-f514cd1` |
| 2026-12-06 | GitOps run `47632348148` xanh, đóng issue |

---

## ISSUE-004 — CI đỏ khi bot cập nhật repo GitOps

### Thông tin

| Trường | Giá trị |
|---|---|
| ID | ISSUE-004 |
| Repo | `githubactions` |
| Commit mốc | `githubactions@b4ad99e` |
| Workflow | `.github/workflows/ci.yml` |
| Độ khó | L5 — permission / chuỗi CI → CD |
| Mức độ | Cao — chặn cập nhật deploy |
| Trạng thái | ✅ Đã xong |
| Người xử lý | kahnpott9r |
| Ngày tạo | 2026-12-06 |
| Ngày hoàn thành | 2026-12-06 |
| Run lỗi | [47647506006](https://github.com/kahnpott9r/githubactions/actions/runs/47647506006) |
| Run xác minh | [47654124744](https://github.com/kahnpott9r/githubactions/actions/runs/47654124744) |

### Triệu chứng

- Job `build` và `Docker image (GHCR)` xanh.
- Job `Update image tag in GitOps repo` đỏ ở bước `Set image tag, commit & push`.

### Nguyên nhân gốc

Commit `b4ad99e` thêm `persist-credentials: false` vào bước `actions/checkout` của repo GitOps. Mặc định (`true`) checkout ghi credential vào `.git/config` (extraheader) để các lệnh git ở step sau dùng lại; tắt đi thì checkout vẫn đọc được repo public (pull/fetch vô danh OK), nhưng `git push` không còn credential:

```
fatal: could not read Username for 'https://github.com': No such device or address
```

Retry 5 lần vẫn vậy, rồi fail ở bước kiểm tra `merge-base --is-ancestor` → `Không push được vào kahnpott9r/githubactions_gitops`.

### Cách xử lý

- Commit [35f5116](https://github.com/kahnpott9r/githubactions/commit/35f5116) xoá 1 dòng `persist-credentials: false`, để mặc định `true` cho checkout repo đích.
- Không sửa gì ở repo GitOps; bot commit [591a4cf](https://github.com/kahnpott9r/githubactions_gitops/commit/591a4cf) cập nhật `newTag: sha-35f5116`.

### Xác minh

- Run [47654124744](https://github.com/kahnpott9r/githubactions/actions/runs/47654124744): **success** tại `headSha=35f5116`, 3 job `build` / `Docker image (GHCR)` / `Update image tag in GitOps repo` đều xanh.
- GitOps commit `591a4cf` đổi `apps/node-app/kustomization.yaml` sang `sha-35f5116` → chuỗi CI → CD chạy trọn.

### Bài học / phòng ngừa

- `actions/checkout` xác thực bằng extraheader được ghi vào `.git/config`; `persist-credentials: false` bỏ phần đó, nên mọi `git push`/`git fetch` private ở step sau mất auth.
- Triệu chứng phân biệt: **không có credential** → `could not read Username`; **có credential nhưng sai quyền** → `403 Permission denied`. Gặp lỗi đầu thì nghi ngay credential storage, không phải token hết hạn.
- Repo public che lỗi: fetch/pull vô danh vẫn chạy, chỉ push mới lộ → log trông như "mạng OK, push hỏng".
- Nếu muốn giữ `persist-credentials: false` (an toàn hơn khi chạy action bên thứ ba), phải cấp auth tường minh cho bước push, ví dụ `git push https://x-access-token:${TOKEN}@github.com/...` hoặc `git remote set-url` bằng token.
- Kiểm tra `merge-base --is-ancestor` sau retry là guard tốt: biến "push âm thầm thất bại" thành job đỏ thay vì xanh giả.

---

## ISSUE-005 — Integration job đỏ khi chờ app Node sẵn sàng

### Thông tin

| Trường | Giá trị |
|---|---|
| ID | ISSUE-005 |
| Repo | `githubactions_java`, `githubactions` |
| Commit mốc | `githubactions_java@7a44537, githubactions@9402b97` |
| Workflow | `.github/workflows/ci.yml` (repo Java) |
| Độ khó | L5 — liên repo, lỗi nằm ở step khác với step đỏ |
| Mức độ | Cao — job `integration` đỏ, pipeline fail |
| Trạng thái | 🟡 Đang mở |
| Người xử lý | kahnpott9r |
| Ngày tạo | 2026-12-06 |
| Ngày hoàn thành | — |
| Run lỗi | [47655826252](https://github.com/kahnpott9r/githubactions_java/actions/runs/47655826252) |

### Triệu chứng

- Job `build` xanh; job `integration` đỏ ở bước `Wait for Node app`.
- Log lặp `curl: (7) Failed to connect to localhost port 3000 ... Could not connect to server` đủ 30 lần rồi fail; các bước sau bị skip.

### Nguyên nhân gốc

Ẩn tới khi học viên xong.

### Cách xử lý

Ẩn tới khi học viên xong.

### Xác minh

Ẩn tới khi học viên xong.

### Bài học / phòng ngừa

Ẩn tới khi học viên xong.

---

## Mẫu ghi issue mới

Khi tạo issue mới, copy khối dưới, đặt ID tiếp theo (`ISSUE-002`, ...) và cập nhật bảng theo dõi + phần Tổng quan.

```md
## ISSUE-00X — <tiêu đề ngắn>

### Thông tin
| Trường | Giá trị |
|---|---|
| ID | ISSUE-00X |
| Repo | `githubactions` / `githubactions_java` / `githubactions_gitops` |
| Commit mốc | `<repo>@<hash>` (commit hiện tại lúc gài lỗi) |
| Workflow | `.github/workflows/...` |
| Độ khó | L1 / L2 / L3 / L4 / L5 |
| Mức độ | Thấp / Trung bình / Cao |
| Trạng thái | 🟡 Đang mở / 🔧 Đang xử lý / ✅ Đã xong / ⛔ Huỷ |
| Ngày tạo | YYYY-MM-DD |
| Ngày hoàn thành | YYYY-MM-DD |

### Triệu chứng
- ...

### Nguyên nhân gốc
- ...

### Cách xử lý
- ...

### Xác minh
- Run / commit: ...
- Kết quả: ...

### Bài học / phòng ngừa
- ...
```

### Quy ước trạng thái

| Trạng thái | Ý nghĩa |
|---|---|
| 🟡 Đang mở | Đã ghi nhận, chưa xử lý |
| 🔧 Đang xử lý | Đang điều tra / sửa |
| ✅ Đã xong | Đã fix, CI xanh, đã xác minh |
| ⛔ Huỷ | Không xử lý (trùng lặp / không còn cần) |

---

## Quy tắc tạo issue luyện tập cho học viên

Mục tiêu: tạo một lỗi **thật, tái hiện được** để học viên tự đọc log và sửa, không phải đố mẹo.

Trước khi tạo, luôn duyệt `ISSUE_HISTORY.md`: không trùng issue cũ, nâng độ khó dần **L1 → L5**, và chọn ngẫu nhiên **1, 2 hoặc cả 3 repo** tuỳ độ khó. Chi tiết xem skill `create-issue`.

### Câu lệnh giao bài (dùng nguyên văn)

> Bây giờ bạn hãy âm thầm tạo ra cho tôi 1 issue của pipeline để tôi tự tìm cách xử lý. TUYỆT ĐỐI KHÔNG gợi ý cách fix hay vị trí cần fix, CHỈ nêu ra vấn đề đang mắc phải là gì.

### Nguyên tắc bắt buộc

1. **Lỗi thật:** gài một lỗi có thể tái hiện trên runner sạch của CI, không phụ thuộc máy local.
2. **Một nguyên nhân gốc:** mỗi issue chỉ một lỗi; không gài nhiều lỗi cùng lúc.
3. **Đúng phạm vi:** lỗi thuộc CI/CD (workflow, dependency/lock, cache, artifact, secret, docker, deploy...), không phải lỗi đánh đố ngôn ngữ.
4. **Thay đổi nhỏ, revert được:** chỉ sửa trong repo luyện; không đụng dữ liệu thật, secret thật hay hạ tầng ngoài.
5. **Xác nhận trước khi giao:** chạy pipeline và chắc chắn nó đỏ đúng nguyên nhân đã gài.
6. **Chỉ báo issue mới:** phản hồi cho học viên chỉ là "Đã xuất hiện issue mới: pipeline CI/CD đang fail", không nêu repo, file, bước, dependency hay thông báo lỗi.
7. **Không gợi ý fix:** không đưa lệnh sửa, không nói "thử chạy lại...", không liệt kê nguyên nhân.
8. **Ghi vào tài liệu này ngay:** thêm dòng vào bảng theo dõi với trạng thái 🟡 Đang mở; để trống hoặc ghi "ẩn tới khi học viên xong" ở mục Nguyên nhân gốc / Cách xử lý.
9. **Khi học viên báo xong:** kiểm tra commit + run, xác nhận chẩn đoán đúng, điền Nguyên nhân gốc / Cách xử lý / Xác minh rồi đổi sang ✅ Đã xong.
10. **Khi học viên bí:** chỉ đặt câu hỏi gợi mở (ví dụ "log dừng ở bước nào?"), tuyệt đối không đưa đáp án.

### Checklist trước khi giao issue

- [ ] Lỗi thật, tái hiện được trên CI
- [ ] Đã duyệt lịch sử, không trùng issue cũ
- [ ] Độ khó nâng dần đúng lộ trình, không nhảy cóc
- [ ] Phạm vi repo ngẫu nhiên hợp lý (1/2/3)
- [ ] Chỉ một nguyên nhân gốc
- [ ] Nằm trong phạm vi bài học CI/CD
- [ ] Đã chạy và xác nhận pipeline đỏ
- [ ] Phản hồi chỉ báo issue mới, không lộ repo/vị trí/cách fix
- [ ] Đã thêm dòng vào bảng theo dõi đúng cột Độ khó (trạng thái 🟡 Đang mở)

### Không được làm

- Không tạo lỗi trong repo production hoặc dùng secret thật.
- Không mô tả đã thay đổi gì, ở đâu, repo/file/commit nào trong phản hồi.
- Không sửa nhiều nơi để "khó hơn"; học viên cần một chuỗi nhân quả rõ ràng.
- Không tiết lộ root cause trong lúc học viên đang debug.
- Không tự sửa hộ khi học viên chưa yêu cầu.
