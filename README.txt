# Personal Discovery Hub — Android PWA

## 使用方式
1. 将整个文件夹部署到支持 HTTPS 的静态网站托管服务。
2. 用安卓手机 Chrome 打开部署后的 `index.html`。
3. Chrome 菜单中选择“安装应用”或“添加到主屏幕”（具体文案因版本而异）。
4. 安装后可从主屏幕启动。

## 本地测试
在电脑上进入本目录运行：
`python -m http.server 8000`
电脑浏览器访问 `http://localhost:8000` 可测试。
安卓手机不能把电脑的 localhost 当作自己的电脑；跨设备测试需同一 Wi-Fi 下使用电脑局域网 IP，并注意 Service Worker 仅在 HTTPS 或 localhost 下可用。

## 数据
记录保存在当前浏览器的 IndexedDB 中。PWA 安装、清除浏览器数据或更换设备时，先导出 JSON 备份。卸载或清除网站数据可能导致本地数据丢失。

## 隐私与边界
应用不抓取网页、不自动下载媒体、不访问私密群组、不绕过付费墙。仅记录合法公开页面及创作者官方链接。
