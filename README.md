# GPU-Hot

GPU-Hot 是一个中文 GPU 资源监控与实例管理页面，适合在已有算力平台的内网中部署。前端只有一个 HTML 文件，内含样式、图标和 JavaScript，无需安装依赖或构建。

**[下载 index.html](https://raw.githubusercontent.com/zhangdapao33/GPU-Hot/main/index.html)** · [查看源文件](./index.html)

如果浏览器直接显示源码，请按 `Ctrl+S`（macOS 用 `⌘S`），保存为 `index.html`。

## 使用前准备

登录、监控和实例操作依赖兼容的后端 API。请通过 Web 服务器访问页面。直接双击文件或只部署到 GitHub Pages，无法使用默认的登录和监控接口。

### 方式一：同站点部署（推荐）

1. 将 `index.html` 放入内网 Web 服务器的静态文件目录。
2. 将该站点的 `/api/` 请求转发到现有后端，保留完整请求路径和认证请求头。
3. 在浏览器中打开部署后的页面，用平台账号登录。进入「资源监控」后点击「刷新全部」，检查服务器列表和 GPU 占用信息。

默认配置如下。留空时，页面会向当前站点请求 `/api/auth/login`、`/api/server/list` 等接口。

```html
<meta name="api-base" content="">
```

### 方式二：前端和后端分开部署

在本地部署副本中，将 `api-base` 设置为后端地址，例如：

```html
<meta name="api-base" content="https://api.example.com">
```

替换为实际地址，末尾无需添加 `/api`。后端需允许前端站点跨域访问，并支持相应的请求方法及 `Authorization`、`userid`、`Refresh-Token` 和 `Content-Type` 请求头。HTTPS 页面应使用 HTTPS 接口。

## 已实现的功能

| 页面 | 功能 |
| --- | --- |
| 资源监控 | 按服务器、显卡型号和占用状态筛选，切换卡片或列表，查看显存占用圆环、算力、温度、占用者和磁盘告警 |
| 容器实例 | 查看配置、SSH 连接信息、GPU 闲置情况及停止后的保留期，启动、停止或删除实例 |
| 工作目录 | 搜索、按状态筛选、查看存储费用、改名、转移和删除 |
| 机时与账单 | 按日期查询账单、查看累计用量、提交机时申请及查看个人申请记录 |
| 账号与消息 | 注册、登录、编辑个人资料、修改密码、筛选消息及标记已读 |

删除实例或工作目录前会要求确认名称。实际操作权限和计费规则由后端决定。

## 接口与登录

部署时可先核对以下接口。前端按平台的响应格式读取数据，具体字段见 [index.html](./index.html) 中的 `api`、`normalize` 和 `content` 函数。

| 用途 | 接口 |
| --- | --- |
| 登录与令牌续期 | `POST /api/auth/login`、`POST /api/auth/refresh` |
| 服务器和 GPU 占用 | `GET /api/server/list`、`GET /api/monitor/gpu-occupancy`、`GET /api/monitor/server/{ip}` |
| 容器和目录 | `GET /api/instance/my`、`GET /api/workspace/my`、`GET /api/workspace/summary` |
| 账单、机时和消息 | `GET /api/expense/records`、`GET /api/machine/my`、`GET /api/message/list` |

勾选「记住登录状态」后，浏览器会将令牌和用户资料保存在本地存储中。未勾选时使用会话存储。共享电脑上请在使用结束后点击「退出」。

## 当前限制

容器创建、修改配置和克隆、工作目录复制，以及部分教师和管理员功能仍待实现。上线前请用实际账号核对登录、资源数据和操作权限。
