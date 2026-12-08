# 抖音视频提取（Android）

一个极简的安卓小工具：把抖音分享链接粘进去，解析出**无水印视频**或**图集（图片 / 动图）**，逐项保存到相册。

- 单文件 APK，约 40 KB，无需登录、无需 Root
- 支持普通视频、图文作品（多图 + 动图混合），可逐项保存或一键全部保存
- 保存位置：视频 → `Movies/Douyin`，图片 → `Pictures/Douyin`

## 工作原理

抖音分享页的数据由页面自己的脚本签名后请求，直接调接口会返回 403。所以本项目：

1. 在 App 内的 WebView 里加载分享页，让页面用自己的脚本取数据
2. 拦截页面发出的接口响应，并解析页面里 `images` 数组（图集）
3. 从作品数据里取 `play_addr`，保留抖音返回的带签名原地址，只把 `playwm` 换成 `play`
4. 自己用 HttpURLConnection 下载（带 UA / Referer，不附带网页 Cookie），按文件头判断真实类型，写入 MediaStore

**不做的事情**：不伪造 `a_bogus` / `msToken` 等签名参数，不批量爬取，不绕过登录。

## 使用

1. 在抖音里点「分享 → 复制链接」
2. 打开 App，粘贴到输入框，点「解析」
3. 普通视频：点「保存视频」；图文 / 混合作品：点「一键保存」按顺序全部存，或点单项「保存」

> 分享页结构说改就改，失效时提 issue 即可。

## 更新记录

### v2.6.0

- 解析改为优先走官方图集接口（`web/api/v2/aweme/slidesinfo`），快且稳；接口失败再退回 WebView 抓页面
- 动图识别修正：图集里带 `video` 的那一项才是动图，直接用它自带的视频地址
- 取视频地址只认作品自己的 `play_addr`，不再被配乐 mp3 带偏

### v2.5.1

- 界面精简：浅色背景 + 白色圆角卡片、抖音红主按钮、状态条按结果着色、列表项卡片化


- 修正：不再因为页面里有视频就丢掉所有图片，混合作品的图片能正常一起保存
- 只过滤封面缩略图（300×400）、logo、头像这类页面装饰

### v2.5.0

- 新增「一键保存」：多图 / 视频 / 动图混合作品按页面顺序逐项保存，失败不中断
- 多项作品不再自动弹选择框，单项「保存」按钮保留

### v2.4.3

- 修复：解析后点保存报「服务器没返回内容」。根因是 `evaluateJavascript`
  返回的字符串里换行是字面 `\n`（反斜杠 + n），旧代码按真正的换行符拆分，
  整段 DOM 清单被当成一条地址，下载时服务端只回空包
- 修复：不再把播放地址改写成 `iesdouyin.com/aweme/v1/play/?video_id=...`，
  避免丢掉 `sign` / `file_id` 等签名参数
- 修复：下载请求不再附带 WebView 的 Cookie（过期 Cookie 会触发空包）
- 优化：页面里既有视频又有封面图时，只取视频，不再混进封面对比图

### v2.3.2

- 图集对齐、动图识别、诊断模式

## 构建

不需要 Android Studio / Gradle，一台 Linux（aarch64 也可以）+ JDK 17 就够：

```bash
# 依赖
sudo apt-get install -y openjdk-17-jdk-headless aapt apksigner zipalign android-sdk-platform-23

# 可选：更新 compileSdk 用的 android.jar 与 d8
#   tools/platform36/android-36/android.jar
#   tools/r8.jar (com.android.tools:r8)

SDK_JAR=/usr/lib/android-sdk/platforms/android-23/android.jar ./build.sh
# 产物：build/douyin-dl.apk
```

## 免责声明

仅供个人学习与备份使用。请遵守抖音用户协议与相关法律法规，不要用于批量抓取、二次分发或商业用途。版权归原作者所有。

## License

MIT
