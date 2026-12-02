## GitHub Actions

- [GitHub Actions documentation](https://docs.github.com/en/actions): tài liệu chính thức.
- [Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax): tra cứu mọi khoá trong file workflow.
- [Using custom workflows with GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages): deploy Pages bằng Actions.
- [Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use): permissions, secret, script injection, `pull_request_target`.
- [actionlint](https://github.com/rhysd/actionlint): kiểm tra file workflow trên máy.
- [lychee](https://github.com/lycheeverse/lychee) và [lychee-action](https://github.com/lycheeverse/lychee-action): công cụ kiểm tra link hỏng.

## Docker

- [Docker docs: Get started](https://docs.docker.com/get-started/): tài liệu nhập môn chính thức.
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/): mọi lệnh trong Dockerfile.
- [Docker build cache](https://docs.docker.com/build/cache/): layer và cache, giải thích kỹ hơn [chương 4](../modules/04-dockerfile/lessons/02-layers-cache-tags.md).
- [Volumes](https://docs.docker.com/engine/storage/volumes/) và [Networking](https://docs.docker.com/engine/network/): [chương 5](../modules/05-volumes-networks/lessons/01-volumes.md).
- [Compose file reference](https://docs.docker.com/reference/compose-file/): mọi khoá trong `compose.yaml`.
- Trang image chính thức trên Docker Hub: [nginx](https://hub.docker.com/_/nginx), [postgres](https://hub.docker.com/_/postgres) (biến môi trường, thư mục dữ liệu).

## GHCR và các action Docker

- [Working with the Container registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry): GHCR, quyền và visibility của package.
- [docker/build-push-action](https://github.com/docker/build-push-action), [docker/metadata-action](https://github.com/docker/metadata-action), [docker/login-action](https://github.com/docker/login-action).
- [Keeping your actions up to date with Dependabot](https://docs.github.com/en/code-security/dependabot/working-with-dependabot/keeping-your-actions-up-to-date-with-dependabot).

## Umami

- [Umami docs](https://umami.is/docs): cài đặt, thêm website, mã theo dõi.
- [Umami trên GitHub](https://github.com/umami-software/umami): mã nguồn, các bản phát hành và image.

## Track liên quan

- [Tự động hoá với Discord](/tracks/discord-webhook-automation): GitHub Secrets (chương 5) và workflow chạy theo lịch (chương 6).
