# Lịch sử Issue — CI/CD

Tài liệu theo dõi các issue của 3 repo luyện CI/CD:

- [githubactions](https://github.com/kahnpott9r/githubactions) — app Node.js
- [githubactions_java](https://github.com/kahnpott9r/githubactions_java) — app Spring Boot
- [githubactions_gitops](https://github.com/kahnpott9r/githubactions_gitops) — manifest + ArgoCD

## Tổng quan

| Chỉ số | Giá trị |
|---|---|
| Tổng issue | 10 |
| Đã xong | 9 |
| Đang mở | 0 |
| Huỷ (trùng) | 1 |
| Tiến độ | **9/10 (90%)** |
| Độ khó gần nhất | L5 |
| Issue kế tiếp | — (đã đạt L5, cần chủ đề khác) |

## Bảng theo dõi

| ID | Repo | Tiêu đề | Độ khó | Mức độ | Trạng thái | Ngày tạo | Ngày xong | Commit mốc |
|---|---|---|---|---|---|---|---|---|
| ISSUE-001 | `githubactions` | CI fail vì `package.json` và `package-lock.json` lệch nhau | L3 | Cao | ✅ Đã xong | 2026-12-06 | 2026-12-06 | `githubactions@6a808ed` |
| ISSUE-002 | `githubactions_java`, `githubactions` | Pipeline đỏ ở job tích hợp liên repo | L4 | Cao | ✅ Đã xong | 2026-12-06 | 2026-12-06 | `githubactions_java@e2acbaf, githubactions@d7222ab` |
| ISSUE-003 | `githubactions_gitops`, `githubactions` | Pipeline GitOps đỏ sau khi CI cập nhật image tag | L5 | Cao | ✅ Đã xong | 2026-12-06 | 2026-12-06 | `githubactions_gitops@7f7cd98, githubactions@16a98a5` |
| ISSUE-004 | `githubactions` | CI đỏ khi bot cập nhật repo GitOps | L5 | Cao | ✅ Đã xong | 2026-12-06 | 2026-12-06 | `githubactions@b4ad99e` |
| ISSUE-005 | `githubactions_java`, `githubactions` | Integration job đỏ khi chờ app Node sẵn sàng | L5 | Cao | ✅ Đã xong | 2026-12-06 | 2026-12-06 | `githubactions_java@7a44537, githubactions@9402b97` |
| ISSUE-006 | `githubactions_java`, `githubactions` | CI đỏ ở job integration dù build xanh | L5 | Cao | ✅ Đã xong | 2026-12-07 | 2026-12-07 | `githubactions_java@5dc11c5, githubactions@643f619` |
| ISSUE-007 | `githubactions`, `githubactions_gitops` | CI đỏ ở job đóng gói image | L5 | Cao | ✅ Đã xong | 2026-12-07 | 2026-12-07 | `githubactions@2897903, githubactions_gitops@e4d92af` |
| ISSUE-008 | `githubactions`, `githubactions_gitops` | CI đỏ ở bước cập nhật repo GitOps | L5 | Cao | ✅ Đã xong | 2026-12-07 | 2026-12-07 | `githubactions@b2ff35e, githubactions_gitops@bbba5d5` |
| ISSUE-009 | `githubactions_java`, `githubactions` | Integration test đỏ dù app Node chạy bình thường | L5 | Cao | ✅ Đã xong | 2026-12-07 | 2026-12-07 | `githubactions_java@ab53d00, githubactions@7a1d442` |
| ISSUE-010 | `githubactions`, `githubactions_gitops` | Pipeline validate của GitOps đỏ sau khi bot cập nhật image tag | L5 | Cao | ⛔ Huỷ — trùng ISSUE-003 | 2026-12-07 | — | `githubactions@75f1cdb, githubactions_gitops@0677f16` |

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
| Trạng thái | ✅ Đã xong |
| Người xử lý | kahnpott9r |
| Ngày tạo | 2026-12-06 |
| Ngày hoàn thành | 2026-12-06 |
| Run lỗi | [47655826252](https://github.com/kahnpott9r/githubactions_java/actions/runs/47655826252) |
| Run xác minh | [47656885980](https://github.com/kahnpott9r/githubactions_java/actions/runs/47656885980) |

### Triệu chứng

- Job `build` xanh; job `integration` đỏ ở bước `Wait for Node app`.
- Log lặp `curl: (7) Failed to connect to localhost port 3000 ... Could not connect to server` đủ 30 lần rồi fail; các bước sau bị skip.

### Nguyên nhân gốc

Step `Start Node app` đặt `PORT: 3001` **chỉ trong env của riêng step đó**, nên app Node khởi động và nghe ở cổng 3001. Nhưng step `Wait for Node app` và biến `NODE_API_BASE_URL` của integration test vẫn hardcode `3000`:

```yaml
- name: Start Node app
  env:
    PORT: 3001
...
http://localhost:3000/api/health
```

Vì vậy `curl` gọi `localhost:3000` nhận `connection refused` đủ 30 lần rồi fail, trong khi app thực tế chạy bình thường ở 3001. Đây là lỗi cấu hình cổng không nhất quán giữa nơi chạy app và nơi kiểm tra/gọi app, không phải app Node không khởi động.

### Cách xử lý

- Commit [5115cde](https://github.com/kahnpott9r/githubactions_java/commit/5115cde) "use port from env": chuyển `PORT: 3001` từ env của step `Start Node app` lên **env cấp job** `integration`, để mọi step trong job dùng chung một nguồn cổng.
- Step `Wait for Node app` đổi URL sang `http://localhost:${{ env.PORT || 3000 }}/api/health`; `NODE_API_BASE_URL` đổi tương tự → không còn hardcode 3000.
- Không sửa app Node, không tăng retry/timeout để né lỗi.

### Xác minh

- Run lỗi [47655826252](https://github.com/kahnpott9r/githubactions_java/actions/runs/47655826252) tại `7a44537`: `integration` đỏ ở `Wait for Node app`, log lặp `curl: (7) ... port 3000`.
- Run [47656885980](https://github.com/kahnpott9r/githubactions_java/actions/runs/47656885980) tại `headSha=5115cde`: **success** trong 39s; job `build` và `integration` đều xanh; các step `Start Node app`, `Wait for Node app`, `Run integration tests` chạy thật, không bị skip.
- Repo `githubactions` không có commit mới sau mốc `9402b97` → fix chỉ nằm ở repo Java, đúng phạm vi.

### Bài học / phòng ngừa

- Cấu hình dùng chung (port, host, URL) nên khai báo ở **một chỗ** (env cấp workflow/job) rồi tham chiếu lại, tránh hardcode lặp ở nhiều step.
- `connection refused` không đồng nghĩa app chết: kiểm tra app đang nghe cổng nào (`ss -ltnp`, đọc `node-app.log`) trước khi tăng retry/timeout.
- `${{ env.PORT || 3000 }}` có fallback, nhưng khi env đã đặt cố định ở cấp job thì nhánh `3000` là dead code; cách gọn hơn là dùng thẳng `${{ env.PORT }}`. Trade-off: fallback giúp chạy local/không set env, nhưng dễ che lỗi thiếu cấu hình.
- Khi health check fail, nên in log app ra để phân biệt "app không start" với "app start sai cổng".

### Timeline

| Thời điểm | Sự kiện |
|---|---|
| 2026-12-06 | Thêm integration job, đặt `PORT: 3001` trong step `Start Node app` (commit `7a44537`) |
| 2026-12-06 | Run `47655826252` đỏ ở `Wait for Node app` (curl port 3000) |
| 2026-12-06 | Xác định app chạy 3001 còn health check gọi 3000 |
| 2026-12-06 | Đưa `PORT` lên env job, dùng `${{ env.PORT || 3000 }}` (commit `5115cde`) |
| 2026-12-06 | Run `47656885980` xanh, đóng issue |

---

## ISSUE-006 — CI đỏ ở job integration dù build xanh

### Thông tin

| Trường | Giá trị |
|---|---|
| ID | ISSUE-006 |
| Repo | `githubactions_java`, `githubactions` |
| Commit mốc | `githubactions_java@5dc11c5, githubactions@643f619` |
| Workflow | `.github/workflows/ci.yml` (repo Java) |
| Độ khó | L5 — liên repo, nhiều điều kiện |
| Mức độ | Cao — job `integration` đỏ, chặn pipeline |
| Trạng thái | ✅ Đã xong |
| Người xử lý | kahnpott9r |
| Ngày tạo | 2026-12-07 |
| Ngày hoàn thành | 2026-12-07 |
| Run lỗi | [47732636511](https://github.com/kahnpott9r/githubactions_java/actions/runs/47732636511) (attempt 1) |
| Run xác minh | Java [47732636511](https://github.com/kahnpott9r/githubactions_java/actions/runs/47732636511) (attempt 2) + Node [47734969520](https://github.com/kahnpott9r/githubactions/actions/runs/47734969520) |

### Triệu chứng

- Job `build` xanh; job `integration` đỏ ở bước `Wait for Node app`, các bước sau bị skip.
- Log lặp `curl: (7) Failed to connect to localhost port 3001 ...` đủ 30 lần rồi fail.

### Nguyên nhân gốc

Commit [643f619](https://github.com/kahnpott9r/githubactions/commit/643f619) chuyển `express` từ `dependencies` sang `devDependencies` trong `package.json` của repo Node (lock cập nhật theo, toàn bộ cây `express` bị đánh dấu `"dev": true`).

Job `integration` của repo Java checkout repo Node rồi cài bằng `npm ci --omit=dev` — lệnh này **bỏ toàn bộ devDependencies**, nên `express` không được cài. Khi `npm start` chạy `node src/server.js`:

```
Error: Cannot find module 'express'
```

tiến trình Node thoát ngay, nhưng vì chạy `nohup npm start > ../node-app.log 2>&1 &` nên bước `Start Node app` vẫn trả exit 0 (xanh). Sau đó `curl` gọi `localhost:3001` không có server → `connection refused` đủ 30 lần → job đỏ. Log CI của Java chỉ hiện curl, không in `node-app.log`, nên triệu chứng trông giống lỗi cổng nhưng gốc là thiếu dependency production.

Node CI vẫn xanh vì dùng `npm ci` (cài cả devDependencies) và test import trực tiếp `src/app`; job Docker build `--omit=dev` nhưng không chạy app nên không phát hiện.

### Cách xử lý

- Commit [20a807b](https://github.com/kahnpott9r/githubactions/commit/20a807b) "revert express to production depend": đưa `express` về `dependencies` trong `package.json`, `package-lock.json` bỏ cờ `"dev": true` cho cây `express`.
- Không sửa repo Java, không bỏ `--omit=dev`, không tăng retry/timeout.

### Xác minh

- Run lỗi [47732636511](https://github.com/kahnpott9r/githubactions_java/actions/runs/47732636511) attempt 1 tại `5dc11c5`: `integration` đỏ ở `Wait for Node app` (curl port 3001).
- Node run [47734969520](https://github.com/kahnpott9r/githubactions/actions/runs/47734969520) tại `20a807b`: **success**, cả `build`, `Docker image (GHCR)`, `Update image tag in GitOps repo` xanh.
- Re-run Java run [47732636511](https://github.com/kahnpott9r/githubactions_java/actions/runs/47732636511) attempt 2: **success**; job `build` và `integration` xanh; các step `Start Node app`, `Wait for Node app`, `Run integration tests` chạy thật (Java checkout `ref: main` nên dùng Node `20a807b`).
- Repo Java không có commit sửa nào sau mốc `5dc11c5` → fix đúng nằm ở producer (repo Node).

### Bài học / phòng ngừa

- Thư viện dùng lúc chạy phải nằm ở `dependencies`; `devDependencies` chỉ dành cho lint/test/build. `npm ci --omit=dev` bỏ sạch devDependencies nên thiếu module là app chết ngay khi start.
- `connection refused` có thể do app crash lúc khởi động, không chỉ do sai cổng: cần đọc log app (`node-app.log`) trước khi kết luận.
- `nohup ... &` luôn trả exit 0 → step "Start" không phát hiện app chết; nên kiểm tra tiến trình/health ngay sau khi start hoặc in log khi fail.
- Node CI xanh chưa đảm bảo cài production chạy được: test dùng devDependencies. Nên thêm `npm ci --omit=dev && npm run smoke` (hoặc chạy container) để bắt lỗi phân loại dependency.
- Sửa ở producer (`package.json` của Node), không nới `--omit=dev` ở consumer — bỏ `--omit=dev` sẽ che lỗi và làm môi trường integration khác production.

### Timeline

| Thời điểm | Sự kiện |
|---|---|
| 2026-12-07 | Chuyển `express` sang `devDependencies` (commit `643f619`) |
| 2026-12-07 | Java run `47732636511` attempt 1 đỏ ở `Wait for Node app` |
| 2026-12-07 | Xác định app Node thiếu `express` khi cài production, thoát ngay khi start |
| 2026-12-07 | Đưa `express` về `dependencies` (commit `20a807b`) |
| 2026-12-07 | Node run `47734969520` xanh; re-run Java attempt 2 xanh, đóng issue |

---

## ISSUE-007 — CI đỏ ở job đóng gói image

### Thông tin

| Trường | Giá trị |
|---|---|
| ID | ISSUE-007 |
| Repo | `githubactions`, `githubactions_gitops` |
| Commit mốc | `githubactions@2897903, githubactions_gitops@e4d92af` |
| Workflow | `.github/workflows/ci.yml` (repo Node) |
| Độ khó | L5 — quyền của token, lỗi chỉ lộ ở bước push |
| Mức độ | Cao — chặn build/push image và chuỗi CD |
| Trạng thái | ✅ Đã xong |
| Người xử lý | kahnpott9r |
| Ngày tạo | 2026-12-07 |
| Ngày hoàn thành | 2026-12-07 |
| Run lỗi | [47740214188](https://github.com/kahnpott9r/githubactions/actions/runs/47740214188) |
| Run xác minh | Node [47744404642](https://github.com/kahnpott9r/githubactions/actions/runs/47744404642) + GitOps [47744511836](https://github.com/kahnpott9r/githubactions_gitops/actions/runs/47744511836) |

### Triệu chứng

- Job `build` xanh; job `Docker image (GHCR)` đỏ ở bước `Build & push image`.
- `Log in to GHCR` và `Docker metadata` vẫn xanh, chỉ tới lúc push mới fail.
- Log: `denied: installation not allowed to Write organization package`; job `Update image tag in GitOps repo` bị skip.

### Nguyên nhân gốc

Commit [2897903](https://github.com/kahnpott9r/githubactions/commit/2897903) "ci: tighten docker job permissions" xoá `packages: write` khỏi `permissions` của job `docker`, chỉ còn `contents: read`.

Điểm quan trọng: `permissions` khai báo ở **cấp job sẽ thay thế** bộ quyền mặc định, không cộng dồn với `permissions` cấp workflow. Vì vậy `GITHUB_TOKEN` chỉ còn quyền đọc nội dung, mất quyền ghi package.

`docker/login-action` và `docker/metadata-action` chỉ cần xác thực/đọc nên vẫn xanh; tới bước push manifest lên GHCR mới bị từ chối:

```
ERROR: failed to push ghcr.io/kahnpott9r/githubactions:main:
denied: installation not allowed to Write organization package
```

Job `update-gitops` phụ thuộc `docker` nên bị skip, chuỗi CI → CD dừng.

### Cách xử lý

- Commit [b1b9a4f](https://github.com/kahnpott9r/githubactions/commit/b1b9a4f) "add write permission to write new image": thêm lại `packages: write` trong `permissions` của job `docker`, giữ nguyên `contents: read`.
- Không đổi sang PAT, không bỏ qua bước push, không tắt job.

### Xác minh

- Run lỗi [47740214188](https://github.com/kahnpott9r/githubactions/actions/runs/47740214188) tại `2897903`: `Docker image (GHCR)` đỏ ở `Build & push image`, lỗi `installation not allowed to Write organization package`.
- Node run [47744404642](https://github.com/kahnpott9r/githubactions/actions/runs/47744404642) tại `b1b9a4f`: **success**; cả `build`, `Docker image (GHCR)`, `Update image tag in GitOps repo` xanh, gồm `Build & push image` và `Set image tag, commit & push`.
- Bot commit [e3289ee](https://github.com/kahnpott9r/githubactions_gitops/commit/e3289ee) cập nhật `apps/node-app/kustomization.yaml` sang `sha-b1b9a4f`.
- GitOps run [47744511836](https://github.com/kahnpott9r/githubactions_gitops/actions/runs/47744511836) tại `e3289ee`: **success** → chuỗi CI → CD chạy trọn.

### Bài học / phòng ngừa

- `permissions` ở cấp job **ghi đè** (replace) `permissions` cấp workflow, không hợp nhất. Khai báo thiếu scope nào là token mất scope đó.
- Scope được kiểm tra tại thời điểm thao tác: login/metadata chỉ cần read nên xanh, push mới lộ thiếu `packages: write` → đừng kết luận "token sai" chỉ vì login thành công.
- Phân biệt lỗi: `installation not allowed to Write organization package` = thiếu scope ghi package; `unauthorized`/`denied: requested access` = sai credential hoặc không có quyền repo.
- Least privilege đúng cách: giữ `contents: read`, chỉ thêm `packages: write` cho job cần push. `GITHUB_TOKEN` chỉ push được package của chính repo; đẩy sang org/repo khác cần PAT hoặc GitHub App.
- Thay đổi quyền không làm đỏ PR build (`push: false`), chỉ lộ khi push lên `main` — cần chạy thử trên nhánh chính hoặc thêm kiểm tra quyền trước khi merge.

### Timeline

| Thời điểm | Sự kiện |
|---|---|
| 2026-12-07 | Xoá `packages: write` khỏi job docker (commit `2897903`) |
| 2026-12-07 | Node run `47740214188` đỏ ở `Build & push image`, lỗi thiếu quyền ghi package |
| 2026-12-07 | Xác định job-level `permissions` thay thế quyền mặc định, token chỉ còn `contents: read` |
| 2026-12-07 | Thêm lại `packages: write` (commit `b1b9a4f`) |
| 2026-12-07 | Node run `47744404642` xanh, bot commit `e3289ee`, GitOps run `47744511836` xanh, đóng issue |

---

## ISSUE-008 — CI đỏ ở bước cập nhật repo GitOps

### Thông tin

| Trường | Giá trị |
|---|---|
| ID | ISSUE-008 |
| Repo | `githubactions`, `githubactions_gitops` |
| Commit mốc | `githubactions@b2ff35e, githubactions_gitops@bbba5d5` |
| Workflow | `.github/workflows/ci.yml` (repo Node) |
| Độ khó | L5 — liên repo, lỗi ở chuỗi CI → CD |
| Mức độ | Cao — chặn cập nhật deploy, CD không chạy |
| Trạng thái | ✅ Đã xong |
| Người xử lý | kahnpott9r |
| Ngày tạo | 2026-12-07 |
| Ngày hoàn thành | 2026-12-07 |
| Run lỗi | [47746800747](https://github.com/kahnpott9r/githubactions/actions/runs/47746800747) |
| Run xác minh | Node [47747815808](https://github.com/kahnpott9r/githubactions/actions/runs/47747815808) + GitOps [47747928552](https://github.com/kahnpott9r/githubactions_gitops/actions/runs/47747928552) |

### Triệu chứng

- Job `build` và `Docker image (GHCR)` xanh.
- Job `Update image tag in GitOps repo` đỏ ở bước `Set image tag, commit & push`.
- Log kết thúc bằng `::error::Không push được vào kahnpott9r/githubactions_gitops`; GitOps không có run mới.

### Nguyên nhân gốc

Commit [b2ff35e](https://github.com/kahnpott9r/githubactions/commit/b2ff35e) đổi refspec push từ `HEAD:main` sang `HEAD:develop`:

```bash
git push origin HEAD:main   # trước
git push origin HEAD:develop  # sau
```

`git push <remote> <src>:<dst>` push commit lên **branch `<dst>` ở remote**. Vì `develop` chưa tồn tại, Git tạo branch mới và push **thành công** (exit 0), nên vòng retry `break` ngay. Trong khi đó `main` không nhận commit mới.

Guard ngay sau đó kiểm tra commit vừa tạo có nằm trên `main` không:

```bash
git fetch -q origin main
git merge-base --is-ancestor HEAD origin/main
```

`HEAD` (commit bot vừa commit) chỉ nằm trên `develop`, không phải tổ tiên của `origin/main` → guard fail và báo `Không push được vào ...`. Không có cơ chế tự merge `develop` vào `main`; guard chỉ phát hiện sai và dừng. Vì `main` không đổi, GitOps validate không chạy và CD không deploy.

### Cách xử lý

- Commit [4a831b4](https://github.com/kahnpott9r/githubactions/commit/4a831b4) "revert main branch for ops": đổi lại `git push origin HEAD:main`.
- Không sửa guard, không thêm bước merge, không đổi checkout branch.

### Xác minh

- Run lỗi [47746800747](https://github.com/kahnpott9r/githubactions/actions/runs/47746800747) tại `b2ff35e`: `Update image tag in GitOps repo` đỏ ở `Set image tag, commit & push`, log có `* [new branch] HEAD -> develop` rồi guard báo lỗi.
- Node run [47747815808](https://github.com/kahnpott9r/githubactions/actions/runs/47747815808) tại `4a831b4`: **success**; cả `build`, `Docker image (GHCR)`, `Update image tag in GitOps repo` xanh.
- Bot commit [2c2d64d](https://github.com/kahnpott9r/githubactions_gitops/commit/2c2d64d) trên `main` cập nhật `apps/node-app/kustomization.yaml` sang `sha-4a831b4`.
- GitOps run [47747928552](https://github.com/kahnpott9r/githubactions_gitops/actions/runs/47747928552) tại `2c2d64d`: **success** → chuỗi CI → CD chạy trọn.
- Nhánh `develop` tạo nhầm vẫn còn trên remote; nên xoá để tránh gây nhầm lẫn.

### Bài học / phòng ngừa

- Cú pháp `git push <remote> <src>:<dst>`: `<dst>` là branch đích ở remote. Gõ nhầm tên sẽ **tạo branch mới và push thành công**, không báo lỗi — nguy hiểm hơn push fail.
- Push exit 0 ≠ deploy đúng chỗ: phải kiểm tra commit đã nằm trên branch đích (`git merge-base --is-ancestor`, `git rev-parse origin/main`) chứ không chỉ nhìn exit code.
- Guard `merge-base --is-ancestor` là fail-fast tốt, nhưng thông báo "Không push được" dễ gây hiểu nhầm vì push đã thành công; nên log thêm `git rev-parse --abbrev-ref HEAD` / ref đích và ghi rõ "push sai branch".
- Branch protection trên `main` (require PR, restrict pushes) sẽ chặn cả việc tạo nhánh lạ và push nhầm.
- Dọn branch rác sau sự cố: xoá `develop` trên repo GitOps để tránh bot/người khác đọc nhầm.

### Timeline

| Thời điểm | Sự kiện |
|---|---|
| 2026-12-07 | Đổi refspec push sang `HEAD:develop` (commit `b2ff35e`) |
| 2026-12-07 | Node run `47746800747` đỏ ở bước cập nhật GitOps, guard báo không push được |
| 2026-12-07 | Xác định push tạo branch `develop`, `main` không đổi |
| 2026-12-07 | Đổi lại `HEAD:main` (commit `4a831b4`) |
| 2026-12-07 | Node run `47747815808` xanh, bot commit `2c2d64d`, GitOps run `47747928552` xanh, đóng issue |

---

## ISSUE-009 — Integration test đỏ dù app Node chạy bình thường

### Thông tin

| Trường | Giá trị |
|---|---|
| ID | ISSUE-009 |
| Repo | `githubactions_java`, `githubactions` |
| Commit mốc | `githubactions_java@ab53d00, githubactions@7a1d442` |
| Workflow | `.github/workflows/ci.yml` (repo Java) |
| Độ khó | L5 — liên repo, producer xanh nhưng consumer đỏ |
| Mức độ | Cao — job `integration` đỏ, chặn pipeline |
| Trạng thái | ✅ Đã xong |
| Người xử lý | kahnpott9r |
| Ngày tạo | 2026-12-07 |
| Ngày hoàn thành | 2026-12-07 |
| Run lỗi | [47750718392](https://github.com/kahnpott9r/githubactions_java/actions/runs/47750718392) |

### Triệu chứng

- Job `build` xanh; job `integration` đỏ ở bước `Run integration tests`, không phải ở `Wait for Node app`.
- Log: `Tests run: 4, Failures: 2`; cả `nodeAppIsHealthy` và `reportEndpointAggregatesNodeData` fail với `expected: "ok"` / `but was: null`.
- Node app khởi động bình thường, health check trả HTTP 200.

### Nguyên nhân gốc

Hai repo lệch hợp đồng response của `GET /api/health`:

- Commit [7a1d442](https://github.com/kahnpott9r/githubactions/commit/7a1d442) trên repo Node đổi response từ phẳng `{status, uptimeSeconds, timestamp}` sang bọc `{data: {status, uptimeSeconds, timestamp}}`, và cập nhật `src/app.js`, `test/app.test.js`, `scripts/smoke.js` cho khớp.
- Repo Java vẫn deserialize dạng phẳng: `NodeApiModels.Health(status, uptimeSeconds, timestamp)` (`src/main/java/vn/nal/todoreport/client/NodeApiModels.java`). Jackson không thấy field ở top-level nên trả `null` cho cả 3 field.
- Job `integration` của Java checkout `githubactions@main` rồi chạy app Node thật → node app vẫn HTTP 200, nhưng `nodeAppIsHealthy` và `reportEndpointAggregatesNodeData` fail với `expected: "ok" / but was: null`.
- CI repo Node vẫn xanh vì chỉ test theo hợp đồng mới của chính nó → producer xanh, consumer đỏ.

### Cách xử lý

- Học viên chọn revert thay vì đồng bộ consumer: commit [c0159fc](https://github.com/kahnpott9r/githubactions/commit/c0159fc) "Revert \"api: restructure health response\"" trên repo Node (13:16), đưa `/api/health` về dạng phẳng như trước.
- Repo Java không có commit mới (`ab53d00` vẫn là HEAD) — tức consumer giữ nguyên.
- Re-run lại run Java đang đỏ (attempt 2) vì job `integration` checkout `githubactions@main` tại thời điểm chạy, không tự trigger khi repo Node đổi.

### Xác minh

| Repo / run | Commit | Kết quả |
|---|---|---|
| [githubactions_java#47750718392](https://github.com/kahnpott9r/githubactions_java/actions/runs/47750718392) (attempt 2) | `ab53d00` + node `c0159fc` | ✅ success — `build` 06:50, `integration` 06:51 |
| [githubactions#47762621045](https://github.com/kahnpott9r/githubactions/actions/runs/47762621045) | `c0159fc` | ✅ success |
| [githubactions_gitops#47762749977](https://github.com/kahnpott9r/githubactions_gitops/actions/runs/47762749977) | `sha-c0159fc` | ✅ success, `apps/node-app/kustomization.yaml` → `newTag: sha-c0159fc` |

Chốt: giữ hợp đồng phẳng `{status, uptimeSeconds, timestamp}`; repo Java không cần thay đổi gì. Thay đổi bọc `{data: {...}}` không được land. Rủi ro tái diễn xử lý ở tầng quy trình (branch protection + required checks khi push xuyên repo), không phải bằng cách sửa code Java.

### Bài học / phòng ngừa

- API là hợp đồng giữa hai repo: đổi shape response phải đồng bộ consumer trong cùng đợt, kèm test ở phía consumer.
- Job integration checkout `main` của repo khác là phụ thuộc động: sửa repo Node không tự chạy lại CI Java, phải re-run/`workflow_dispatch` để xác minh.
- Nên có contract test (JSON schema hoặc test chung) chạy ở cả hai pipeline, hoặc version hoá API (`/api/v2/health`) khi buộc phải đổi shape.
- Revert không xoá thay đổi: `7a1d442` vẫn trong lịch sử, `c0159fc` chỉ đảo trạng thái triển khai; cái còn thiếu là một lần phát hành đồng bộ cả hai repo.
- Vai trò DevOps/SRE: thay đổi response xuyên repo phải là một thay đổi nguyên tử — dev sửa cả hai phía và push cùng đợt, hoặc bàn giao cho owner repo Java; không duyệt merge chỉ vì pipeline một phía xanh.
- Giảm phụ thuộc thứ tự deploy bằng consumer tolerant reader (bỏ qua field lạ) + version hoá endpoint (`/api/v2/health`).

---

## ISSUE-010 — Pipeline validate của GitOps đỏ sau khi bot cập nhật image tag

> ⛔ **Huỷ — trùng ISSUE-003.** Cùng repo, cùng workflow, cùng bước fail, cùng nguyên nhân
> (producer cắt tag sai độ dài so với validator), chỉ khác 40 vs 8 ký tự. Giữ lại để tra
> cứu, không tính vào tiến độ.

### Thông tin

| Trường | Giá trị |
|---|---|
| ID | ISSUE-010 |
| Repo | `githubactions`, `githubactions_gitops` |
| Commit mốc | `githubactions@75f1cdb, githubactions_gitops@0677f16` |
| Workflow | `.github/workflows/validate.yml` (repo GitOps) |
| Độ khó | L5 — liên repo, bot CI ghi dữ liệu mà consumer từ chối |
| Mức độ | Cao — pipeline GitOps đỏ trên nhánh `main` |
| Trạng thái | ⛔ Huỷ — trùng ISSUE-003 |
| Người xử lý | kahnpott9r |
| Ngày tạo | 2026-12-07 |
| Ngày hoàn thành | — |
| Run lỗi | [47859418399](https://github.com/kahnpott9r/githubactions_gitops/actions/runs/47859418399) |

### Triệu chứng

- Push xanh trên repo Node: `build`, `Docker image (GHCR)`, `Update image tag in GitOps repo` đều success.
- Repo GitOps nhận commit của bot kèm image tag mới, pipeline `Validate manifests` đỏ ở bước `Kiểm tra image tag`.
- `kubectl kustomize` vẫn render bình thường; chỉ bước kiểm tra định dạng tag fail.

### Nguyên nhân gốc

Hai nơi định nghĩa cùng một quy ước tag nhưng lệch nhau:

- Commit [75f1cdb](https://github.com/kahnpott9r/githubactions/commit/75f1cdb) trong job `update-gitops` đổi `TAG="sha-${GITHUB_SHA::7}"` thành `sha-${GITHUB_SHA::8}`.
- Bot ghi `newTag: sha-75f1cdbc` vào `apps/node-app/kustomization.yaml` của repo GitOps.
- Validator của repo GitOps chỉ nhận `^sha-[0-9a-f]{7}$` → bước `Kiểm tra image tag` fail, pipeline đỏ dù job Node xanh hoàn toàn.
- Ảnh thật do `docker/metadata-action` (`type=sha`, mặc định short) publish là `sha-<7>`; nới regex cho 8 ký tự sẽ khiến manifest trỏ tới tag không tồn tại → `ImagePullBackOff` khi ArgoCD sync.

### Cách xử lý

- Commit [`bb79b47`](https://github.com/kahnpott9r/githubactions/commit/bb79b47) "use 7 digits for image tag": trả `TAG` về `sha-${GITHUB_SHA::7}` (1 dòng), không đụng validator.
- Bot chạy lại, ghi `newTag: sha-bb79b47` (7 ký tự) → GitOps validate xanh.

### Xác minh

| Repo / run | Commit | Kết quả |
|---|---|---|
| [githubactions#47860252615](https://github.com/kahnpott9r/githubactions/actions/runs/47860252615) | `bb79b47` | ✅ success — build, Docker image (GHCR), Update image tag in GitOps repo |
| [githubactions_gitops#47860452716](https://github.com/kahnpott9r/githubactions_gitops/actions/runs/47860452716) | bot commit `363903d` (`newTag: sha-bb79b47`) | ✅ success |

### Bài học / phòng ngừa

- Một quy ước (độ dài tag) đang được định nghĩa ở 2 nơi: workflow producer và validator consumer. Sửa một nơi là đủ gây đỏ → nên lấy tag từ output của `docker/metadata-action` thay vì tự cắt `GITHUB_SHA`.
- Validator chỉ kiểm tra hình thức (`7 ký tự`), không kiểm tra tag có thật trong registry. Có thể bổ sung `docker manifest inspect ghcr.io/...:sha-xxxxxxx` (có auth) để bắt cả tag sai lẫn tag không tồn tại.
- Pipeline xanh ở producer không đảm bảo dữ liệu ghi sang repo khác hợp lệ; chạy thử đúng đường bot → GitOps → ArgoCD mới thấy lỗi.
- Bài học cho người ra đề: đối chiếu theo cặp (workflow + bước fail + nguyên nhân), không chỉ theo tiêu đề — nếu không sẽ lặp lại ISSUE-003.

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
