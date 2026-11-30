# Pacetimer

Pacetimer 是一个移动端优先的跑步配速分段计算器。输入距离和配速后，页面会实时计算总用时，并预测常用分段距离的完成时间。项目为纯前端单页应用，不需要后端和数据库。

当前版本：`1.1-test`

## 功能

- 实时计算距离对应的总用时
- 常用分段预测：100 米、200 米、400 米、600 米、800 米、1,000 米、1,500 米、3,000 米、5,000 米、10,000 米、半程马拉松、全程马拉松
- 总用时超过 1 小时时显示为 `时:分:秒`
- 不足 1 分钟时直接显示秒数，例如 `30`、`59.6`
- 100 米、200 米、400 米精确到 0.1 秒
- 首次进入时距离和配速为空，不提前显示校验错误
- 配速支持多种写法：
  - `5:00`
  - `5：00`（中文冒号）
  - `500`（简写）
  - `5`（表示 5:00）
  - 配速上限为 `10:00/公里`
- 配速快捷选择按钮
- 移动端优先布局，适合手机屏幕使用
- 支持 PWA 安装，可添加到 Android 主屏幕
- 通过 Service Worker 缓存应用外壳，断网时仍可使用
- 页面完全离线可用，不请求任何外部资源

## 技术栈

- HTML5
- CSS3
- 原生 JavaScript
- 无框架、无构建步骤、无第三方运行时依赖

## 项目结构

```text
.
├── index.html                 # 单页应用源码
├── manifest.json              # PWA 清单
├── service-worker.js          # 离线缓存与请求拦截
├── icons/
│   ├── icon-192.png           # PWA 图标 192x192
│   ├── icon-512.png           # PWA 图标 512x512
│   ├── apple-touch-icon.png   # iOS 主屏幕图标
│   └── favicon-32.png         # 浏览器标签图标
├── README.md                  # 项目说明
└── Pacetimer-1.1-test.apk     # Android 测试安装包
```

## 本地运行

直接用浏览器打开 `index.html` 可以正常使用计算功能，但 `file://` 环境下浏览器不会注册 Service Worker，因此无法测试 PWA 安装和离线能力。

要完整测试 PWA，请启动本地静态服务器：

```bash
python -m http.server 8080
```

然后访问：

```text
http://localhost:8080
```

`localhost` 被视为安全上下文，可以正常注册 Service Worker。

## 输入规则

### 距离

- 单位为米
- 必须大于 0
- 支持小数和千位分隔符，例如 `5000`、`42195`、`42,195`

### 配速

- 含义为每公里用时
- 支持 `分:秒`、简写数字和中文冒号
- 秒数必须在 `00–59` 之间
- 配速必须大于 `0:00` 且不超过 `10:00/公里`

## Android 测试包

`Pacetimer-1.1-test.apk` 是测试用途的离线 WebView 安装包：

- 应用名：Pacetimer
- 包名：`com.dsh.pacecalculator`
- 最低系统：Android 6.0（API 23）
- 目标系统：Android 14（API 34）
- 不申请网络权限
- 使用 Android 调试签名，不可直接用于应用商店发布

安装时需要在手机上允许“安装未知来源应用”。如果手机中安装过使用其他调试签名的旧版本，请先卸载旧版本。

## 部署到 GitHub Pages

仓库上传后，可以在 GitHub 仓库中打开：

```text
Settings → Pages
```

选择：

- Branch: `main`
- Folder: `/ (root)`

保存后即可通过以下地址访问：

```text
https://fys-spec.github.io/pacetimer/
```

GitHub Pages 的 HTTPS 环境满足 PWA 的安装要求。

## 安装为 PWA

部署完成后，在 Android Chrome 中打开应用：

```text
https://fys-spec.github.io/pacetimer/
```

等待页面首次加载完成，然后刷新一次，让 Service Worker 接管页面。之后可以通过 Chrome 菜单选择“安装应用”或“添加到主屏幕”。

安装后应用会以 standalone 模式打开，并在断网时从本地缓存加载。

## PWA 文件说明

- `manifest.json`：定义应用名称、启动地址、显示模式与图标
- `service-worker.js`：预缓存应用外壳，并在页面导航时优先请求网络、失败时回退到缓存
- `icons/`：PWA、Android 主屏幕、iOS 主屏幕和浏览器标签图标

### 更新缓存

如果修改了 `index.html` 或图标，需要同时修改 `service-worker.js` 中的：

```js
const CACHE_NAME = 'pacetimer-shell-v1';
```

例如改为 `pacetimer-shell-v2`。这会触发旧缓存清理，确保用户获取到新版本。

## 重新推送到 GitHub

修改文件后，在项目根目录依次执行：

```bash
git add index.html manifest.json service-worker.js icons README.md
git commit -m "feat: add complete PWA support"
git push
```

GitHub Pages 会自动重新构建，通常需要等待 1–3 分钟。

## 计算说明

所有结果均按恒定配速匀速计算，未考虑起跑、坡度、补给、风向和体能变化，仅供训练和配速参考。

## License

当前项目未附带开源许可证。如需公开分发或允许他人复用，请补充相应的 `LICENSE` 文件。
