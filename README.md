# 芋道管理系统 · Vue3 前端

基于 Vue 3 + Vite + TypeScript + Element Plus 的中后台管理前端，源自 [yudao-ui-admin-vue3](https://gitee.com/yudaocode/yudao-ui-admin-vue3)，采用 MIT 协议开源。

前端本身不包含服务端逻辑，需要配合后端服务使用（默认本地后端地址 `http://localhost:48080`）。

## 技术栈

| 框架 / 工具        | 说明              | 版本                     |
| -------------- | --------------- | ---------------------- |
| Vue            | 渐进式 JavaScript 框架 | 3.5.41                 |
| Vite           | 开发与构建工具          | 8.2.1                  |
| TypeScript     | JavaScript 的超集   | 6.0.3                  |
| Element Plus   | UI 组件库           | 2.14.4                 |
| Pinia          | 状态管理             | 4.0.2                  |
| Vue Router     | 路由               | 5.2.0                  |
| Vue I18n       | 国际化              | 11.4.8                 |
| UnoCSS         | 原子化 CSS          | 66.7.5                 |
| Axios          | HTTP 请求库         | 1.19.0                 |
| ECharts        | 图表库              | 6.1.0                  |
| Node.js        | 运行环境             | `^22.22.1 \|\| >=24.11.0` |
| pnpm           | 包管理器（强制）         | `>= 10.28.0`           |

## 环境要求

- Node.js `^22.22.1 || >=24.11.0`（见 `package.json` 的 `engines`）
- pnpm `>= 10.28.0`（`package.json` 已通过 `packageManager` 锁定为 `pnpm@10.28.0`）
- 可访问的后端服务（本地默认 `http://localhost:48080`）

```bash
node -v
pnpm -v
# 未安装 pnpm 时
npm i -g pnpm@10.28.0
```

## 快速开始

```bash
# 1. 安装依赖
pnpm i

# 2. 启动开发服务（本地全栈模式）
pnpm dev
```

启动后浏览器默认访问 `http://localhost:80`（端口由 `.env` 的 `VITE_PORT` 控制，`VITE_OPEN=true` 时会自动打开）。

默认登录信息（由 `.env` 提供，仅用于本地调试）：

| 项   | 值        |
| ---- | -------- |
| 租户   | 芋道源码     |
| 账号   | admin    |
| 密码   | admin123 |

> `.env.local` 中关闭了验证码（`VITE_APP_CAPTCHA_ENABLE=false`），便于本地登录；生产构建默认开启。

### 开发模式说明

| 命令                | 读取的环境文件                              | 说明                             |
| ----------------- | ------------------------------------ | ------------------------------ |
| `pnpm dev`        | `.env` + `.env.local`                | 本地全栈：前端 + 本机后端（`localhost:48080`） |
| `pnpm dev-server` | `.env` + `.env.local` + `.env.dev`   | 前端本地运行，接口指向远程开发环境              |
| `pnpm preview`    | 先执行 `build:local`，再 `vite preview`   | 预览本地构建产物                       |

## 环境变量

Vite 在构建/启动时按以下顺序加载环境文件，后加载的会覆盖前面的同名变量：

```
.env  <  .env.local  <  .env.[mode]  <  .env.[mode].local
```

当前项目提供的环境文件：

| 文件            | 用途                                    |
| ------------- | ------------------------------------- |
| `.env`        | 通用配置：标题、端口、租户/验证码开关、默认账号、API 加解密等     |
| `.env.local`  | 本地全栈开发（`pnpm dev`），已纳入版本管理             |
| `.env.dev`    | 开发环境（`pnpm dev-server` / `pnpm build:dev`） |
| `.env.test`   | 测试环境打包（`pnpm build:test`）              |
| `.env.stage`  | 预发布环境打包（`pnpm build:stage`）            |
| `.env.prod`   | 生产环境打包（`pnpm build:prod`）              |

> 注意：环境变量在**构建期**注入，修改后必须重新构建才能生效；不要指望部署后改 `.env` 文件。

常用变量：

| 变量                                  | 说明                                             |
| ----------------------------------- | ---------------------------------------------- |
| `VITE_APP_TITLE`                    | 系统标题 / 浏览器标题                                   |
| `VITE_PORT`                         | 开发服务端口，默认 `80`（被占用或权限不足时可改）                     |
| `VITE_OPEN`                         | 启动后是否自动打开浏览器                                   |
| `VITE_BASE_URL`                     | 后端服务地址（不含接口前缀），如 `http://localhost:48080`      |
| `VITE_API_URL`                      | 接口前缀，默认 `/admin-api`，最终请求地址为两者拼接                |
| `VITE_BASE_PATH`                    | 部署基础路径，必须与静态服务器/Nginx 的访问路径一致                   |
| `VITE_OUT_DIR`                      | 构建输出目录                                         |
| `VITE_UPLOAD_TYPE`                  | 文件上传方式：`server` 后端上传 / `client` 前端直传 S3         |
| `VITE_APP_TENANT_ENABLE`            | 多租户开关                                          |
| `VITE_APP_CAPTCHA_ENABLE`           | 登录验证码开关                                        |
| `VITE_MALL_H5_DOMAIN`               | 商城 H5 会员端域名                                    |
| `VITE_GOVIEW_URL`                   | GoView 数据大屏服务地址                                 |
| `VITE_APP_API_ENCRYPT_*`            | 接口加解密开关、请求头、算法与密钥，需与后端保持一致                      |
| `VITE_DROP_DEBUGGER` / `VITE_DROP_CONSOLE` | 构建时是否移除 `debugger` / `console`                  |
| `VITE_SOURCEMAP`                    | 是否生成 sourcemap                                |
| `VITE_COMPRESS`                     | 预压缩方式：`none`、`gzip`、`brotli` 或组合 `gzip,brotli`  |

## 构建与部署

### 构建命令

| 命令                 | 模式          | 输出目录         |
| ------------------ | ----------- | ------------ |
| `pnpm build:local` | `env.local` | `dist`       |
| `pnpm build:dev`   | `dev`       | `dist`       |
| `pnpm build:test`  | `test`      | `dist-test`  |
| `pnpm build:stage` | `stage`     | `dist-stage` |
| `pnpm build:prod`  | `prod`      | `dist-prod`  |

```bash
# 生产构建
pnpm build:prod

# 本地预览构建产物
pnpm serve:prod
```

构建产物是纯静态文件，可部署到 Nginx、对象存储 + CDN 或任意静态文件服务器。

### 部署要点

1. **路由回退**：前端使用 History 路由（`createWebHistory`），服务器必须把未命中的路径回退到 `index.html`，否则刷新子页面会 404。
2. **基础路径**：`VITE_BASE_PATH` 必须与实际访问路径一致。部署在根路径时保持 `/`；部署在子路径（如 `/admin-ui-vue3/`）时，构建前改为对应值，并同步配置 Nginx 的 `location`。
3. **接口地址**：`VITE_BASE_URL` + `VITE_API_URL` 在构建时写入代码，部署域名确定后再构建。
4. **跨域处理**：后端已开启跨域时可直接填写后端域名；否则建议通过 Nginx 反向代理同域访问接口。

Nginx 参考配置（根路径部署 + 同域代理接口）：

```nginx
server {
    listen       80;
    server_name  admin.example.com;
    root         /usr/share/nginx/html;
    index        index.html;

    # 开启预压缩时按需启用
    # gzip_static on;

    # History 路由回退
    location / {
        try_files $uri $uri/ /index.html;
    }

    # 反向代理后端接口（与 VITE_API_URL=/admin-api 对应）
    location /admin-api/ {
        proxy_pass         http://127.0.0.1:48080/admin-api/;
        proxy_set_header   Host              $host;
        proxy_set_header   X-Real-IP         $remote_addr;
        proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
    }

    # 静态资源长缓存，index.html 不缓存
    location ~* \.(js|css|png|jpg|jpeg|gif|svg|ico|woff2?)$ {
        expires 7d;
        add_header Cache-Control "public, max-age=604800";
    }

    location = /index.html {
        add_header Cache-Control "no-cache";
    }
}
```

> 使用同域反向代理时，把 `VITE_BASE_URL` 设为空字符串，使最终接口地址为 `/admin-api`。

### 构建可选能力

| 变量                                 | 默认       | 作用                                              |
| ---------------------------------- | -------- | ----------------------------------------------- |
| `VITE_COMPRESS`                    | `none`   | 生成 `.gz` / `.br` 预压缩文件（大于 10KB 才压缩）              |
| `VITE_SOURCEMAP`                   | `false`  | 生成独立 `.map` 文件                                  |
| `VITE_USE_BUNDLE_ANALYZER`         | 关闭       | 设为 `true` 生成打包体积分析报告                             |
| `VITE_USE_ONLINE_ICON`             | 在线       | 设为 `false` 时构建离线图标子集；可用 `VITE_OFFLINE_ICONS` 补充图标 |
| `VITE_USE_ALL_ELEMENT_PLUS_STYLE`  | 按需       | 设为 `true` 时引入 Element Plus 全量样式                  |
| `VITE_USE_CSS_SPLIT`               | 按 chunk  | 设为 `false` 时合并为单个 CSS 文件                        |
| `VITE_CSS_TARGET`                  | Vite 默认  | CSS 产物目标，如 `chrome87,safari14`                  |
| `VITE_DEV_URL_COPY`                | 关闭       | 仅开发模式：启动后复制访问地址，取值 `local` / `network`          |

打包体积分析：默认关闭，需要时给任意 `build:*` 命令加上环境变量 `VITE_USE_BUNDLE_ANALYZER=true`。

```bash
# macOS / Linux
VITE_USE_BUNDLE_ANALYZER=true pnpm build:prod
```

```powershell
# Windows PowerShell
$env:VITE_USE_BUNDLE_ANALYZER='true'; pnpm build:prod; Remove-Item Env:VITE_USE_BUNDLE_ANALYZER
```

构建完成后，离线报告在 `output/bundle-analyzer/stats.html`，不会打进部署目录，每次分析会覆盖上一次的报告。

## 项目结构

```text
full-admin-ui
├─ build/                        # Vite 构建配置与自定义插件
│  └─ vite/
│     ├─ index.ts                # 插件装配入口（Vue/JSX/自动导入/UnoCSS/压缩等）
│     ├─ elementPlusStyle.ts     # Element Plus 全量/按需样式处理
│     ├─ offlineIcons.ts         # 离线图标子集生成
│     ├─ optimize.ts             # optimizeDeps 依赖预构建配置
│     └─ urlCopy.ts              # 开发启动后复制访问地址
├─ public/                       # 不经过构建处理的静态资源
├─ src/
│  ├─ api/                       # 按业务模块划分的接口定义
│  │  ├─ system/ infra/ bpm/ pay/ member/ mall/ ...
│  │  └─ ai/ ai1/ crm/ erp/ wms/ mes/ hrm/ fms/ pms/ oa/ im/ iot/ mp/ report/
│  ├─ assets/                    # 图片、音频、地图数据、SVG 图标
│  ├─ components/                # 全局复用组件（Table、Dialog、Icon、上传、编辑器等）
│  ├─ config/axios/              # Axios 实例、拦截器、错误码、请求取消
│  ├─ directives/                # 自定义指令（v-hasPermi / v-hasRole）
│  ├─ hooks/                     # 组合式函数（useTable、useForm、useMessage 等）
│  ├─ layout/                    # 后台整体布局与顶栏、菜单、标签页等组件
│  ├─ locales/                   # 国际化语言包（en / zh-CN）
│  ├─ plugins/                   # 第三方库初始化（element-plus、i18n、echarts 等）
│  ├─ router/                    # 路由实例、静态路由、动态路由处理
│  ├─ store/                     # Pinia 状态（user / permission / app / dict 等）
│  ├─ styles/                    # 全局样式与 SCSS 变量
│  ├─ types/                     # 全局类型与自动生成声明
│  ├─ utils/                     # 工具函数（请求、权限、字典、加密、下载等）
│  ├─ views/                     # 页面，按业务模块划分
│  ├─ App.vue                    # 根组件
│  ├─ main.ts                    # 应用入口
│  └─ permission.ts              # 全局路由守卫、用户信息与动态路由加载
├─ types/
│  └─ env.d.ts                   # import.meta.env 类型定义
├─ .env / .env.local / .env.dev / .env.test / .env.stage / .env.prod
├─ index.html                    # HTML 模板
├─ vite.config.ts                # Vite 主配置（别名、构建、CSS、插件）
├─ uno.config.ts                 # UnoCSS 配置
├─ tsconfig.json                 # TypeScript 配置
├─ eslint.config.mjs             # ESLint 配置
├─ prettier.config.js            # Prettier 配置
├─ stylelint.config.js           # Stylelint 配置
└─ package.json
```

### 关键目录说明

| 目录 / 文件                | 说明                                                                         |
| ---------------------- | -------------------------------------------------------------------------- |
| `src/api`              | 按后端模块组织的接口函数，统一通过 `src/config/axios` 的实例发请求                                 |
| `src/views`            | 页面组件，目录与 `src/api` 一一对应；侧边栏菜单由后端菜单数据动态生成                                   |
| `src/layout`           | 布局框架（侧边栏、顶栏、标签页、设置抽屉等），切换布局风格时从这里入手                                        |
| `src/store/modules`    | `permission` 负责动态路由生成，`user` 负责登录态与用户信息，`dict` 负责字典缓存                       |
| `src/permission.ts`    | 路由守卫：登录校验、用户信息加载、菜单路由注册、白名单跳转                                              |
| `src/components`       | 业务无关的通用组件，如 `Table`、`Dialog`、`Pagination`、`UploadFile`、`Echart`、`Editor` |
| `src/config/axios`     | 请求封装：Token、租户、加解密、401 无感刷新、错误提示                                            |
| `build/vite/index.ts`  | 所有 Vite 插件集中注册，新增构建插件从这里接入                                                 |
| `types/env.d.ts`       | 新增 `VITE_` 环境变量时，需要在这里补充类型声明                                               |

## 常用脚本

| 命令                        | 说明                        |
| ------------------------- | ------------------------- |
| `pnpm i`                  | 安装依赖                      |
| `pnpm dev`                | 本地全栈开发                    |
| `pnpm dev-server`         | 前端本地 + 远程开发环境后端            |
| `pnpm build:prod`         | 生产环境构建                    |
| `pnpm serve:prod`         | 预览生产构建产物                  |
| `pnpm ts:check`           | TypeScript 类型检查           |
| `pnpm lint`               | 依次执行 ESLint、Stylelint、Prettier 检查 |
| `pnpm lint:eslint`        | ESLint 检查并自动修复            |
| `pnpm lint:style`         | Stylelint 检查并自动修复         |
| `pnpm lint:format`        | Prettier 格式化              |
| `pnpm clean`              | 删除 `node_modules`         |
| `pnpm clean:cache`        | 删除 `node_modules/.cache`  |

提交前建议执行 `pnpm lint`；项目使用 lint-staged，提交时会自动处理暂存文件。

## 功能模块

| 模块   | 目录                | 说明                                                          |
| ---- | ----------------- | ----------------------------------------------------------- |
| 系统管理 | `views/system`    | 用户、角色、菜单、部门、岗位、字典、租户、短信、邮件、站内信、OAuth2、地区、操作/登录日志等            |
| 基础设施 | `views/infra`     | 代码生成、配置、文件、定时任务、Redis/MySQL 监控、Swagger、WebSocket、API 日志等     |
| 工作流程 | `views/bpm`       | 流程模型、表单、流程实例、待办/已办、仿钉钉与 BPMN 设计器                            |
| 支付系统 | `views/pay`       | 商户应用、支付/退款订单、回调通知、钱包、收银台                                    |
| 会员中心 | `views/member`    | 会员、标签、等级、分组、积分签到                                            |
| 商城系统 | `views/mall`      | 商品、促销、交易、统计                                                 |
| CRM  | `views/crm`       | 线索、客户、联系人、商机、合同、回款、统计                                       |
| ERP  | `views/erp`       | 采购、销售、库存、产品、财务                                              |
| WMS  | `views/wms`       | 库存、入库/出库订单、基础资料                                             |
| MES  | `views/mes`       | 生产、质量、设备、仓储等制造执行模块                                          |
| HRM  | `views/hrm`       | 员工、部门、考勤、招聘、社保、薪资、绩效                                       |
| FMS  | `views/fms`       | 凭证、账簿、报表、结账                                                 |
| PMS  | `views/pms`       | 项目、知识库                                                      |
| OA   | `views/oa`        | 请假、加班、报销、出差、会议、公告、任务、日程、用车等                                 |
| IM   | `views/im`        | 即时通讯会话与后台管理                                                 |
| 公众号  | `views/mp`        | 公众号账号、素材、菜单、自动回复、消息、用户、统计                                   |
| 物联网  | `views/iot`       | 产品、设备、物模型、规则、告警、OTA                                       |
| AI   | `views/ai`、`views/ai1` | 对话、知识库、模型、工作流、绘图、语音、OCR、思维导图等                             |
| 报表   | `views/report`    | GoView 大屏、积木报表、UReport                                    |
| 其他   | `views/Home`、`views/Login`、`views/Profile` 等 | 首页、登录、个人中心、错误页、重定向、内嵌页等                                     |

菜单与按钮权限由后端菜单数据驱动，前端通过 `v-hasPermi`、`v-hasRole` 控制按钮级权限。

## 开发工具推荐

推荐使用 VS Code，安装 `.vscode/extensions.json` 中推荐的插件，主要包括：

| 插件                       | 作用                  |
| ------------------------ | ------------------- |
| Vue - Official           | Vue 与 TypeScript 支持 |
| ESLint / Prettier        | 脚本检查与代码格式化          |
| Stylelint                | CSS/SCSS 检查         |
| UnoCSS                   | 原子类智能提示             |
| i18n Ally                | 国际化提示与检查            |
| Iconify IntelliSense     | 图标预览与搜索             |
| DotENV                   | `.env` 文件高亮         |

## 常见问题

**启动端口 80 被占用 / 无权限？**
修改 `.env` 中的 `VITE_PORT`（例如 `8080`），重新启动即可。

**页面能打开但接口全部失败？**
检查 `VITE_BASE_URL` 是否指向可访问的后端，以及后端是否开启跨域；浏览器控制台 Network 中的实际请求地址为 `VITE_BASE_URL + VITE_API_URL + 接口路径`。

**刷新子页面 404？**
静态服务器未配置 History 路由回退，按上文 Nginx 配置补上 `try_files $uri $uri/ /index.html;`。

**构建后资源 404 / 白屏？**
检查 `VITE_BASE_PATH` 是否与部署路径一致；部署到子路径时，Nginx 的 `location` 需要与之匹配。

**图标不显示？**
默认使用 Iconify 在线图标，需要外网访问；内网部署时设置 `VITE_USE_ONLINE_ICON=false` 构建离线图标子集，若后台菜单中的图标不在源码字面量里，通过 `VITE_OFFLINE_ICONS=mdi:home,tabler:ai` 补充。

## 许可证

[MIT](./LICENSE)
