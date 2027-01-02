# Authelia（社区打包版）— TerraMaster TOS 7 Docker 应用

> **非官方声明**：本应用（App ID: `lfy-authelia`，发布者：`LFY`）由第三方开发者基于开源项目 **Authelia（Apache-2.0）** 打包适配 TerraMaster TOS 7，**非官方出品**（Unofficial third-party package based on the open-source Authelia project, Apache-2.0 License）。
>
> - 上游开源仓库：<https://github.com/authelia/authelia>（Apache License 2.0）
> - 上游官方文档：<https://www.authelia.com/integration/prologue/get-started/>
> - 官方容器镜像：`authelia/authelia:4.39.28`（Docker Hub，支持 `linux/amd64` 与 `linux/arm64`，`config.ini` 版本号 `4.39.28` 与镜像标签完全一致）
> - **原样分发声明**：本打包工程仅原样引用上游 Docker Hub 官方镜像 `authelia/authelia:4.39.28`，**未对上游源码或镜像内容进行任何修改、重新编译或二次封装**。

## 简介

Authelia 是一款开源单点登录（SSO）与多因素认证（2FA / MFA）门户服务端，与 Nginx、Traefik、Caddy、HAProxy 等反向代理协同工作，为您的 TerraMaster NAS 自托管 Web 应用提供统一身份认证与访问控制：

- 支持单点登录（SSO）、基于域名与路径的细粒度访问控制规则（`one_factor` / `two_factor` / `deny` / `bypass`）
- 支持多种二次认证方式：TOTP 身份验证器、WebAuthn / Passkeys 硬件密钥、Duo Push
- 支持 OpenID Connect 1.0（OIDC）身份提供方与文件/LDAP 认证后端
- 轻量级 Go 单二进制服务，默认内置 SQLite 数据库，全部配置与数据保存在本地 NAS

## 非 root 架构设计与选型说明

本包严格遵循 TerraMaster TOS 7 非 root 安全规范，使用 **`authelia/authelia:4.39.28` + `user: "1000:1000"`** 原生非 root 运行：

1. **官方入口原生支持非 root**：上游 `/app/entrypoint.sh` 显式检测 `if [ "$(id -u)" != 0 ] || [ "$(id -g)" != 0 ]`，自动跳过 `chown` 与 `su-exec`，直接以 `1000:1000` 执行 `authelia`。
2. **非特权监听端口**：容器内监听 `9091` 端口（宿主机映射 `19091:9091`），无需 root 权限或额外能力。
3. **容器内可写路径洁净**：上游镜像将 `/app/.healthcheck.env` 权限预设为 `0666`，启动阶段 `writeHealthCheckEnv()` 无需 root 即可写入；TOS 7 安装阶段按 §9.6.1 自动将 `./config`（`/Volume<N>/DockerAppData/lfy-authelia/config`）属主设置为 `1000:1000`。

## 安装要求与步骤

### 运行前提

- TerraMaster **TOS 7.0 及以上**（支持 `x86_64` 与 `aarch64` 双架构）
- 已从 TOS 应用中心安装并启用 **DockerEngine**

### 安装方式

1. 在 TOS 应用中心搜索 **Authelia（社区打包版）** 点击安装（或通过开发者工具加载对应架构的发布包 `lfy-authelia-x86_64.tar.gz` / `lfy-authelia-aarch64.tar.gz`）。
2. 系统将自动拉取 Docker Hub 官方镜像 `authelia/authelia:4.39.28`、创建 `./config` 数据目录并将属主设置为 `1000:1000`，随后启动容器并自动完成首次零硬编码密钥引导初始化。
3. **升级说明**：当前 TOS 7 平台的 Docker 应用不支持在线原地升级；升级版本时请先卸载旧版本（**切勿勾选“同时删除数据”**），再安装新版本，原有配置与数据库目录 `/Volume<N>/DockerAppData/lfy-authelia/config` 将自动保留。

> **发布提示（开发者，遵循 TOS 7 §15.2 规范）**：提交至 TerraMaster 开发者平台时，打包仓库必须为 **GitHub/Gitee 公开仓库**；请将构建产物 `lfy-authelia-x86_64.tar.gz` 与 `lfy-authelia-aarch64.tar.gz` 上传至仓库的 **Releases** 资产中（**切勿将 `.tar.gz` 提交到仓库根目录**），且单一 Release 中勿混放 `.deb` 与 `.tar.gz` 格式，并确保已发布的 Release 资产长期可用。

## 首次启动初始化与安全配置指南

### 1. 零硬编码密钥的原子首次引导

- 本打包配置与发布归档中**不包含任何硬编码密码、Token 或固定密钥**。
- 首次启动检测到 `/config/configuration.yml` 不存在时，容器入口脚本将在 `umask 077`（文件权限 `0600`）下自动执行原子初始化：
  1. 调用 `authelia crypto rand --length 64 --charset alphanumeric` 现场生成 3 组全新 64 位随机密钥（`jwt_secret`、`session.secret`、`storage.encryption_key`）。
  2. 若 `/config/users_database.yml` 不存在，调用 `authelia crypto hash generate argon2 --profile low-memory --random` 生成随机 Argon2id 哈希（不输出明文口令至日志），以原子临时文件重命名方式写入单条 `disabled: true` 的占位账号条目。
  3. 以原子临时文件重命名方式写入通过 Authelia v4.39 全部校验器的最小 `/config/configuration.yml`，随后 `exec /app/entrypoint.sh` 启动服务。
- 后续重启不会覆盖您已修改的 `configuration.yml` 或 `users_database.yml`；未在 compose 中硬写 `AUTHELIA_*_FILE` 环境变量，也避免您后续自定义配置文件时触发重复定义密钥冲突。

### 2. 局域网 HTTP 验证 vs 生产 HTTPS 反向代理要求（重要）

- 安装启动后，可点击桌面图标或访问 `http://<您的NAS局域网IP>:19091` 查看认证门户界面，或调用 `http://<您的NAS局域网IP>:19091/api/health` 验证健康状态（返回 `{"status":"OK"}`）。
  - 本应用为端口映射模式的独立认证门户，不经过 TOS 网关统一登录；非管理员 TOS 用户需经 NAS 管理员授权后方可在桌面看到应用入口。
- **HTTPS 强制要求（Authelia v4.39 校验规则）**：Authelia v4.39 在校验器中严格要求 `session.cookies[].authelia_url` 必须使用 **`https://`**（直接填写 `http://` 会被拒绝启动）。虽然 `server.address: 'tcp://:9091/'` 允许在局域网明文 HTTP 端口 `19091` 上打开门户与通过健康检查，但**正式 SSO 登录会话 Cookie 必须配合您的真实域名与 HTTPS 反向代理使用**，无法直接在明文 HTTP 或占位域名 `example.com` 下完成实际单点登录。

### 3. 生产环境启用步骤

1. **生成真实用户的 Argon2id 密码哈希**（切勿使用明文密码）：
   ```bash
   docker exec -it lfy-authelia authelia crypto hash generate argon2
   ```
2. **编辑用户数据库** `/Volume<N>/DockerAppData/lfy-authelia/config/users_database.yml`：
   - 保持 `placeholder` 禁用或删除它，新增您的真实用户名、邮箱、分组与上一步生成的 `$argon2id$...` 哈希。
3. **编辑主配置** `/Volume<N>/DockerAppData/lfy-authelia/config/configuration.yml`：
   - 将所有 `example.com` / `https://auth.example.com` / `*.example.com` 替换为您的真实域名（例如 `yourdomain.com` 与 `https://auth.yourdomain.com`）。
   - 按需调整 `access_control.rules` 访问策略。
   - 生产环境建议将 `notifier.filesystem`（写入 `notification.txt`）替换为 `notifier.smtp` 邮件通知。
4. **校验配置并重启容器**：
   ```bash
   docker exec lfy-authelia authelia validate-config --config /config/configuration.yml
   ```
   校验通过后在 TOS 容器管理器中重启 `lfy-authelia`。
5. **对接 HTTPS 反向代理（Nginx / Traefik / Caddy / HAProxy）**：
   - 将 `https://auth.<您的域名>` 反代至 `http://<您的NAS局域网IP>:19091`，并在受保护应用上配置 ForwardAuth / `auth_request` 指向 `/api/authz/auth-request` 或 `/api/authz/forward-auth`。详见官方代理集成指南：<https://www.authelia.com/integration/proxies/introduction/>。

### 4. `configuration.yml` 参考模板（占位符示例，无真实密钥）

首次启动生成的配置文件结构如下（密钥已自动随机填入；请仅按需修改域名、访问规则与通知渠道）：

```yaml
server:
  address: 'tcp://:9091/'

log:
  level: 'info'

identity_validation:
  reset_password:
    jwt_secret: '<AUTO_GENERATED_64_CHAR_RANDOM_SECRET>'

authentication_backend:
  file:
    path: '/config/users_database.yml'

access_control:
  default_policy: 'deny'
  rules:
    - domain: '*.yourdomain.com'
      policy: 'two_factor'

session:
  secret: '<AUTO_GENERATED_64_CHAR_RANDOM_SECRET>'
  cookies:
    - domain: 'yourdomain.com'
      authelia_url: 'https://auth.yourdomain.com'

storage:
  encryption_key: '<AUTO_GENERATED_64_CHAR_RANDOM_SECRET>'
  local:
    path: '/config/db.sqlite3'

notifier:
  # 生产环境建议替换为 smtp 配置
  filesystem:
    filename: '/config/notification.txt'
```

## 端口说明

| 宿主机端口 | 容器端口 | 协议 | 用途 |
|---|---|---|---|
| `19091` | `9091` | TCP (HTTP) | Authelia 认证门户 Web UI、反向代理 ForwardAuth 鉴权接口与 `/api/health` 健康检查入口（生产 SSO 请前置 HTTPS 反向代理） |

## 数据目录与权限声明（TOS 7 §10.8）

| 权限项 | 说明与用途 |
|---|---|
| 网络：端口 `19091` | 提供 Authelia Web 认证门户与 ForwardAuth 接口（桥接网络端口映射 `19091:9091`，未使用 `network_mode: host`） |
| 文件系统：`/Volume<N>/DockerAppData/lfy-authelia/config` | 挂载至容器内 `/config`（`./config:/config`），持久化保存 `configuration.yml`、`users_database.yml`、SQLite 数据库与文件通知输出 |
| 用户：`lfy-authelia`（TOS 平台用户）/ `1000:1000`（容器内非 root UID:GID） | 非 root 最小权限运行，未启用 `privileged` 特权模式；TOS 7 安装阶段自动将 `./config` 属主设置为 `1000:1000` |
| 共享文件夹：无（`None`） | Docker 应用不创建也不挂载任何 TNAS 共享文件夹 |

## 运行时文件清单（TOS 7 §12.9.6）

所有持久化运行时文件均严格写入 `/Volume<N>/DockerAppData/lfy-authelia/config`（容器内 `/config`），不向宿主机 `/tmp`、`/etc`、`/usr` 等系统目录写入文件：

| 路径（相对 `/Volume<N>/DockerAppData/lfy-authelia/config/`，除非特别注明） | 用途 | 格式 | 创建时机 | 增长与轮转策略 | 生命周期 |
|---|---|---|---|---|---|
| `configuration.yml` | Authelia 主配置文件（`0600`，含首次启动随机生成的密钥、域名、会话与访问策略） | YAML | 首次启动原子引导创建 | < 1 MB（含加密密钥，请妥善备份） | 持久化：重启与重装均保留 |
| `users_database.yml` | 文件认证后端用户数据库（`0600`，首次启动写入 `disabled: true` 占位条目） | YAML | 首次启动原子引导创建 | < 1 MB（含用户 Argon2id 哈希，请妥善备份） | 持久化：重启与重装均保留 |
| `db.sqlite3`（及 `-journal` / `-wal` / `-shm`） | Authelia 本地 SQLite 存储（TOTP/WebAuthn 2FA 设备绑定、登录审计与用户偏好） | SQLite3 / 二进制 | 首次启动自动创建 | 随设备绑定与登录审计缓慢增长，建议定期备份；journal/WAL 自动回收 | 持久化：重启与重装均保留 |
| `notification.txt` | 文件系统通知器输出（在未配置 SMTP 前记录密码重置与身份验证链接） | 纯文本 | 触发验证/重置通知时创建 | 体积很小，切换至 SMTP 后可安全删除或定期清空 | 持久化：用户可自行清理 |
| 容器内部临时路径（非持久化，仅限容器可写层）：`/app/.healthcheck.env` | 上游官方镜像健康检查辅助环境变量文件（模式 `0666`） | 文本（key=value） | 容器启动阶段由 Authelia 写入 | < 1 KB，不写入宿主机目录 | 临时：随容器重建自动重置 |
| 容器标准输出日志（Docker 日志驱动托管） | 服务启动、配置校验与认证审计日志（默认输出至 stdout/stderr） | 结构化文本 | 容器启动后持续输出 | 由 TOS DockerEngine 日志驱动管理，可通过容器管理器或 `docker logs lfy-authelia` 查看 | 随容器生命周期管理 |

## 配置与健康检查

- **环境变量**（零硬编码密钥）：
  - `TZ=${TZ:-Asia/Shanghai}`：时区设置（支持覆盖；Alpine 基础镜像内置 `tzdata`）
- **健康检查**：每 `30s` 执行 `wget -q -O /dev/null --tries=1 http://127.0.0.1:9091/api/health`（`timeout: 10s`、`retries: 3`、`start_period: 30s`），以 HTTP GET 直接校验 `200 OK`（`{"status":"OK"}`），避免上游 `/app/healthcheck.sh` 在启动早期未初始化时的误报。
- **应用元数据**：通过 `x-app-meta.web` 声明 Web 访问入口（`port: 19091`，`protocol: http`）。

## 本地构建

在 `lfy-authelia/` 目录下执行构建脚本（支持 Linux、macOS 与 Windows Git Bash）：

```bash
cd lfy-authelia
./build.sh
```

脚本将从 `src/` 读取源文件，自动去除 BOM 并将换行符规范化为纯 LF，分别生成 `platform` 为 `x86_64` 与 `aarch64` 的 `config.ini`，打包输出以下两个双架构安装归档（根目录仅包含 `config.ini`、`lfy-authelia.lang`、`lfy-authelia.svg`、`docker-compose.yml` 共 4 个 `0644` 常规文件，并自动完成完整性自检）：

- `dist/lfy-authelia-x86_64.tar.gz`
- `dist/lfy-authelia-aarch64.tar.gz`

## 售后与技术支持

- 打包维护者：`LFY`
- 售后联系邮箱：`2160763843a@gmail.com`
- 打包仓库 Issue：<https://github.com/2160763843a-cpu/lfy-authelia-tos7/issues>
- 上游官方文档：<https://www.authelia.com/integration/prologue/get-started/>
- 上游项目仓库：<https://github.com/authelia/authelia>

> 问题反馈提示：与 TerraMaster TOS 7 打包适配相关的问题请提交至上方打包仓库 Issue 或联系维护者邮箱；与 Authelia 认证功能本身相关的问题请反馈至上游仓库或社区。

## 更新日志

### 4.39.28
- 首次发布，适配 TerraMaster TOS 7.0+（`x86_64` / `aarch64` 双架构）
- 原样引用 Docker Hub 官方多架构镜像 `authelia/authelia:4.39.28`
- 配置原生非 root 运行用户（`1000:1000`）、零硬编码密钥首次启动原子引导（`authelia crypto rand` / `argon2`）、Web 端口映射 `19091:9091`、持久化目录 `./config:/config`、`/api/health` 健康检查、`x-app-meta` 元数据与完整 26 语言 `lfy-authelia.lang`

## 许可证与合规声明

- **打包文件许可证**：本仓库中的 TOS 7 打包配置、构建脚本、原创图标与说明文档（`src/`、`build.sh`、`README.md`）采用 **MIT License** 发布，详见 [LICENSE](./LICENSE)。
- **上游软件许可证**：上游项目 **Authelia**（<https://github.com/authelia/authelia>，`Copyright 2026 Authelia`）采用 **Apache License, Version 2.0** 开源，完整未删节的 Apache-2.0 许可证全文附于 [LICENSE](./LICENSE)。
- **未修改原样分发声明**：本应用仅通过 `docker-compose.yml` 引用 Docker Hub 官方发布的 `authelia/authelia:4.39.28` 镜像，未修改或重新编译任何上游 Authelia 源码或二进制文件。

## Privacy Policy

Privacy policy (data stored on your NAS, retention, user rights, security
measures, third-party sharing, deletion channel):
https://github.com/2160763843a-cpu/lfy-authelia-tos7/blob/main/PRIVACY.md

Third-party API disclosure: No third-party APIs are called by default. Optional SMTP notifications, if you configure them, go through the mail server you specify.

## 审核整改说明（清单 TOS-APP-CL-20261231-01）

2027-01-01 收到 x86_64 有条件批准（已上架）审核结果，整改项 C10/C2/C3–C6/S11/T1。逐项说明：

- C10/C2：源码仓库公开，README 完整；上游 Apache-2.0 许可证全文见 LICENSE，应用名为 Authelia (Community)，图标自绘，与上游无隶属关系。
- C3/C4/C5/C6：隐私政策见 PRIVACY.md（https://github.com/2160763843a-cpu/lfy-authelia-tos7/blob/main/PRIVACY.md），覆盖保存期、用户权利、安全措施、第三方共享与删除渠道；默认不向第三方上传数据，可选 SMTP 通知仅经用户自行配置的邮件服务器发送，实际行为与声明一致。
- S11：容器以非 root `1000:1000` 运行，无 privileged、无 host 网络，配置目录为相对 bind mount 并归该用户所有。
- T1（CVE）：2027-01-01 以 Trivy 0.69.3 扫描官方镜像 authelia/authelia:4.39.28，共 13 个 HIGH（Go stdlib v1.27.1 的 CVE-2026-97048/97049/97050/97053 等、golang.org/x/net v0.59.0、klauspost/compress v1.20.0），均需上游以新版 Go/依赖重新构建修复；本包原样引用官方镜像不做修改，将在上游发布修复版本后第一时间升级。部署于局域网、非 root（1000:1000）运行，未修复前请勿直接暴露公网（Authelia 本应置于反向代理之后）。

### aarch64 审核整改说明（清单 TOS-APP-CL-20270101-01）

2027-01-02 aarch64 版有条件批准上架，整改项 C10/C3/T1 与 x86_64 版相同：C10 源码仓库公开、README 完整；C3 隐私政策见 PRIVACY.md（https://github.com/2160763843a-cpu/lfy-authelia-tos7/blob/main/PRIVACY.md）；T1 见上文 Trivy 0.69.3 扫描结论（官方镜像 authelia/authelia:4.39.28 多架构同版，13 个 HIGH 需上游以新版 Go/依赖重构建，本包原样引用官方镜像，上游修复后第一时间升级，局域网非 root 运行、勿直接暴露公网）。下个版本提交时将引用本清单号复核。
