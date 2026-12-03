# 拾光 v2.8.1 迁移包

> v2.8.1 修复切换到系统日历提醒时没有弹出权限申请；未获权限时自动回到应用内提醒。
> v2.8.0 新增系统日历提醒：日程写入系统日历，由系统日历发出提醒。
> v2.7.1 修复退出应用后提醒不响；总日程表改为向上看未来、向下看过往。
> 完整更新日志见应用内「设置 → 版本更新」。

个人日记 + 记账应用。单文件网页实现，安卓壳包一层 WebView，iOS 走 PWA。
本包用于把当前环境里的全部成果转移到另一台设备，三种用途见下，按需取用。

```
Shiguang-v2.0.0-portable/
├── app/                     ← 直接可用的成品
│   ├── Shiguang-v2.8.1.apk  安卓安装包（218 KB）
│   ├── index.html           网页源码，唯一真源（427 KB）
│   └── ios-pwa/             iOS 用 PWA 站点（manifest + sw.js + 图标）
├── build/                   ← 安卓工程，可重新打包
│   ├── build.sh             可移植构建脚本
│   ├── project/             AndroidManifest、Java 源码、资源、assets
│   └── repo.xml
├── scripts/                 ← 版本补丁与发布脚本（patch_*.py）
├── tests/                   ← 自动化测试（test_*、smoke_online_*、review_*）
├── screenshots/             ← v2.0.0 功能示例图
└── keystore/                ← 签名证书（仅本地保管，不上传本仓库）
```

## 场景 A：新手机上直接使用

1. 把 `app/Shiguang-v2.8.1.apk` 传到手机（微信文件传输 / 数据线 / 网盘均可）
2. 点击安装，系统提示「未知来源」时允许本次安装
3. 迁移已有数据：
   - 旧机打开「设置 → 备份与恢复 → 立即备份」，可选加密（密码与隐私锁一致）
   - 把导出的 `shiguang-*.json` 传到新机
   - 新机「设置 → 备份与恢复 → 导入备份」，选择该文件
4. 附件（图片/视频）包含在备份里，无需单独拷

> 覆盖升级不需要卸载旧版：签名证书一致，安装后数据保留。
> 换新机才需要走第 3 步的 JSON 导入。

## 场景 B：iPhone / iPad

1. Safari 打开 PWA 地址（用 `inject_sharecode.py` 发布后生成的链接）
2. 分享 → 「添加到主屏幕」
3. 数据迁移同样走「备份与恢复」导出 / 导入 JSON；iOS 上导出会走系统分享面板，存到「文件」App

注意：PWA 与安卓 App 的数据是两套独立存储，不互通，只能靠 JSON 备份搬运。

## 场景 C：另一台电脑继续开发

### 依赖

```bash
# JDK 17+
java -version

# Android SDK 命令行工具后安装：
sdkmanager "platforms;android-34" "build-tools;34.0.0"
```

### 构建

```bash
cd build
KS_PASS='<本地保管的库口令>' KEY_PASS='<本地保管的密钥口令>' \
ANDROID_SDK_ROOT=$HOME/Android/Sdk ./build.sh
```

脚本会自动读取 `AndroidManifest.xml` 里的 `versionName` 决定输出文件名，
产物写到 `app/Shiguang-v<版本>.apk`，并打印 apksigner 验签结果、包内网页 MD5 与 SHA-256。

### 改代码的常规流程

1. 改 `app/index.html`（全部界面、逻辑、存储都在这个文件里）
2. 改版本号：`index.html` 里的 `const APP_VERSION`、`build/project/AndroidManifest.xml`
   的 `versionCode` / `versionName`、`MainActivity.java` 的 `getAppVersion()`
3. 同步 `ios-pwa`：`python3 scripts/build_ios_pwa.py`（脚本里路径写死为 `/workspace`，
   换机后需改成包内实际路径）
4. 重新打包：`cd build && ./build.sh`
5. 回归测试：`python3 tests/test_v200.py` 等，需要 playwright

## 签名证书（重要）

| 项 | 值 |
|---|---|
| 文件 | `keystore/Shiguang-signing.keystore`（别名 `shiguang`） |
| 证书 SHA-256 | `e4ca351f…62ca` |

**不要删除、不要外传。** 一旦丢失，新包无法覆盖安装旧版，用户只能卸载重装（数据需先备份）。
keystore 文件与口令只保存在本地：本仓库不含签名密钥，也不含任何明文口令（已由 `.gitignore` 排除）。
重新打包前，把 keystore 放回 `build/project/shiguang.keystore`，
再用环境变量 `KS_PASS` / `KEY_PASS` 提供口令，见下面的构建命令。

## 完整性校验

```
APK  SHA-256  230c594beb18f4e081d741c07faed323c418e9fb389fb6d8411cf30567766fef
APK  MD5      aad17ffd68251e4900a247660b634f0d
包内网页 MD5  aea403c67166f28a9143e73b9f676122（assets/www/index.html）
文件大小      222637 字节（218 KB）
```

校验命令：`sha256sum app/Shiguang-v2.8.1.apk`（Windows 用 `certutil -hashfile <文件> SHA256`）。

## v2.8.1 变更明细

| 项 | 说明 |
|---|---|
| 权限申请 | 改成由原生统一判断：已有权限直接同步，没问过就弹系统权限框，被永久拒绝则跳应用权限页 |
| 不再跳过 | 上一版页面先读状态再决定是否申请，读失败就整个跳过；现在切开关一律走原生申请 |
| 自动回退 | 未获权限时应用内闹钟继续工作，不再出现「开关开着却什么都不响」 |
| 授权后补同步 | 从系统设置授权返回时自动同步一次，不必再切开关 |
| 状态可见 | 设置页显示所用日历名与已同步条数；被拒时可「授予权限」或直接进系统设置 |
| 更新说明 | 历次更新说明改为一行一条的简写 |

## v2.8.0 变更明细

| 项 | 说明 |
|---|---|
| 提醒方式 | 设置 → 日程提醒 可选「应用内 / 系统日历」。选系统日历后，日程写进本机日历，提醒由系统日历发 |
| 可靠性 | 系统日历是系统级应用，不受电池优化、后台限制、自启动策略影响 |
| 独立日历 | 建一个「拾光日程」本地日历，建不出来则写进已有可写日历 |
| 重复日程 | 用 `RRULE` 表达每天 / 每周 / 每月 / 每年 + 间隔 + 截止日，一条事件管到底 |
| 整批重写 | 先按存下的 event id 删上次写的，再按当前日程插入，不碰自建事件 |
| 互斥 | 开启后应用内闹钟清空；关掉开关会清掉写进日历的事件 |
| 兼容 | 默认关闭，升级后行为不变 |

## 未打包的内容

`build/sdk/`（Android 构建工具链，约 397 MB）没有放进来——换机用 sdkmanager 重装更省事，
版本固定为 `platforms;android-34` 与 `build-tools;34.0.0` 即可，构建结果一致。
