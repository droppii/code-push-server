# code-push-server

Fork của `microsoft/code-push-server` (CodePush standalone) mà Droppii tự vận hành để phát bundle JavaScript OTA cho Biz Mobile và Customer Mobile. `api/` là server (Node, Express, Azure Blob/Table Storage, Redis); `cli/` là CLI `code-push-standalone` mà `Fastfile` của hai app gọi (`release-react`, `deployment history`) để phát hành bundle. Chỉ có một bản chạy, là production: nó phục vụ mọi deployment (`Dev`, `Staging`, `Beta`, `Appstore`) của các app `biz-ios`, `biz-android`, `mall-ios`, `mall-android`.

## Lệnh

npm, Node >= 18 (`api/package.json`); image build trên `node:18-alpine`. `api/` và `cli/` là hai package riêng, chạy lệnh trong từng thư mục.

| Việc | Thư mục | Lệnh |
| --- | --- | --- |
| Cài dependency | `api/`, `cli/` | `npm install` |
| Build | `api/` | `npm run build` (`tsc` + chép `script/views`) |
| Build | `cli/` | `npm run build` |
| Lint | `api/`, `cli/` | `npm run lint` |
| Chạy server local với `.env` | `api/` | `npm run start:env` (cần Azurite và `EMULATED=true`) |
| Chạy server + Azurite bằng Docker | `api/` | `docker compose up --build` |
| Chạy CLI sau khi build | `cli/` | `npm start` |

Không có script test trong hai `package.json`, dù `api/test/` và `cli/test/` còn file test của upstream; không có script type-check riêng (build bằng `tsc`). Biến môi trường của server: [api/ENVIRONMENT.md](api/ENVIRONMENT.md).

## Layout

| Đường dẫn | Nội dung |
| --- | --- |
| `api/script/routes/acquisition.ts` | Endpoint app gọi để kiểm cập nhật và báo trạng thái cài: đường nóng của mọi thiết bị |
| `api/script/routes/management.ts` | API quản trị mà CLI gọi: app, deployment, release, promote, rollback, access key |
| `api/script/routes/passport-authentication.ts` | Đăng nhập OAuth (GitHub) và cấp access key |
| `api/script/storage/` | `azure-storage.ts` (production), `json-storage.ts` (bộ nhớ, cho debug) |
| `api/script/redis-manager.ts` | Cache kết quả kiểm cập nhật và số liệu deployment |
| `api/script/utils/` | Chọn package theo rollout, diff package, `logger.ts` |
| `api/codepush-infrastructure.bicep`, `api/parameters.json` | Mẫu hạ tầng App Service của upstream; Droppii không dùng (xem Delivery) |
| `cli/script/` | Mã CLI `code-push-standalone` |

## Quy ước và bẫy

- Khác biệt của Droppii so với upstream nằm ở vài chỗ, giữ chúng khi đồng bộ upstream: URL tải package trả qua `CDN_URL` nếu biến này được đặt (`azure-storage.ts`); New Relic (`newrelic.setTransactionName` ở từng route quản trị, biến `NEW_RELIC_*` trong `Dockerfile`, `utils/logger.ts`); kết nối Redis không dùng TLS (`redis-manager.ts`).
- Hành vi của `acquisition` quyết định thiết bị production nhận bundle nào. Một lỗi ở đây ảnh hưởng mọi người dùng của cả hai app trong vài phút, không qua store review; đổi logic chọn package (`utils/acquisition.ts`, `rollout-selector.ts`) cần ca thử với label, package hash và phiên bản binary cụ thể.
- Request kiểm cập nhật thiếu cả `label` lẫn `packageHash` không xác định được bản đang chạy, nên server trả package mới nhất còn bật (`utils/acquisition.ts`).
- `Dockerfile` chạy `npm install` (không phải `npm ci`), nên image không khóa đúng theo `package-lock.json`.
- Workflow build image chỉ chạy khi push `main` có đổi `api/**`; thay đổi ở `cli/` không tạo artifact nào. `Fastfile` của hai app gọi `code-push-standalone` đã cài sẵn trên runner mobile, nên đổi CLI chỉ có hiệu lực khi runner được cài lại.
- `deploy.sh`, `.deployment`, file bicep là đường deploy App Service của upstream, không phải đường Droppii dùng.

## Vùng không tự ý sửa và cách kiểm trước khi merge

- Hợp đồng HTTP của `acquisition` và `management` (`api/script/types/rest-definitions.ts`): app đã phát hành và CLI trên runner phụ thuộc trực tiếp.
- Cấu hình OAuth và secret nằm ở cluster, không ở repo; `api/parameters.json` và `api/docker-compose.yml` chỉ chứa giá trị giữ chỗ.
- Trước khi merge: `npm run build` và `npm run lint` trong package đã sửa; thay đổi server thì chạy local với Azurite và thử `code-push-standalone` (register, release, kiểm cập nhật). Pull request chỉ có CodeQL chạy tự động; ruleset `delivery-gate` trên `main` yêu cầu pull request.

## Delivery

Trunk là `main`. Push `main` có đổi `api/**` build image `droppii.azurecr.io/droppii/codepush-server` với tag `main` và `sha-<commit>`. Server không có bản staging hay beta và không đi qua `next`/Promote: bản production chạy trên cluster `hk-prod`, đổi phiên bản bằng pull request vào `droppii/manifest` (`cluster/argocd/overlay/hk-prod/apps/codepush/`) nâng tag `sha-<commit>`.

## Standards

Handbook là nguồn của mọi quy tắc; file này không nhắc lại quy tắc.

- [mobile-release](https://github.com/droppii/engineering-knowledge/blob/main/handbook/standards/rules/mobile-release.md)
- [security](https://github.com/droppii/engineering-knowledge/blob/main/handbook/standards/rules/security.md)
- [runtime](https://github.com/droppii/engineering-knowledge/blob/main/handbook/standards/rules/runtime.md)
- [delivery](https://github.com/droppii/engineering-knowledge/blob/main/handbook/standards/rules/delivery.md)
- [observability](https://github.com/droppii/engineering-knowledge/blob/main/handbook/standards/rules/observability.md)
- [dependencies](https://github.com/droppii/engineering-knowledge/blob/main/handbook/standards/rules/dependencies.md)

## Tài liệu sâu hơn

- [api/README.md](api/README.md): chạy local, OAuth app, cấu hình `react-native-code-push` ở app
- [api/ENVIRONMENT.md](api/ENVIRONMENT.md): toàn bộ biến môi trường của server
- [cli/README.md](cli/README.md): lệnh của `code-push-standalone`
