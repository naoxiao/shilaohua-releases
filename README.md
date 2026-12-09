# 适老化触控辅助工具（又称“摇一摇严父”）

> **重要说明：本仓库为官方公开下载与反馈仓库，仅用于发布编译并签名后的安卓安装包（APK）及版本说明，不包含软件源代码（非开源项目）。**

专为长辈与普通安卓用户设计的触控辅助工具：开屏页的“跳过”、弹窗的“×”、推广卡片的“不感兴趣”、页面角落浮窗的“×”，轻轻**摇一摇手机**，即可替您点击页面自带的关闭按钮；被误拉进其他 App 时，摇一下还能一键返回。

- **最新版本下载（GitHub Releases）**：👉 [**点击前往 Releases 下载最新 APK**](https://github.com/naoxiao/shilaohua-releases/releases/latest)
- **官方下载站与购买激活**：👉 [https://erenformoney.com](https://erenformoney.com)
- **当前最新版本**：`v0.1.0`（Android 7.0+，免费试用 20 分钟）

---

## 主要功能

1. **摇一摇关闭开屏页**：打开 App 出现开屏页时，轻抖一下手机，替您点击页面自带的“跳过”。
2. **摇一摇关闭弹窗**：遇到红包、活动、提醒、签到等各类弹窗时，轻抖一下替您点击“× / 关闭 / 暂不”。
3. **摇一摇关闭推广卡片**：信息流里的推广卡片，摇一摇替您点击“⋮”并选择“不感兴趣”。
4. **摇一摇关闭浮窗**：页面角落的悬浮小图，摇一摇替您点击旁边的“×”。
5. **防止乱跳转**：
   - **误跳转返回**：不小心被拉进购物 App 或其他应用时，手机振动提示，摇一下立即返回原 App（可在软件设置中开启）。
   - **取消跳转提醒**：遇到系统弹出“正在尝试打开……”提示框时，摇一下替您点击“取消”。
6. **教一下**：遇到暂时关不掉的新页面，可通过截图/引导教软件认识关闭按钮。

---

## 隐私与安全说明

- **完全离线运行**：本软件不联网，不收集、不上传您手机上的任何屏幕内容或个人数据。
- **仅在摇动时响应**：软件仅在您主动摇一摇手机时替您点击页面原有按钮，不做后台静默操作。
- **购买与激活**：免费试用 20 分钟，满意后可一次买断、永久使用（9.9 元基础功能 / 19.8 元全部功能，已购 9.9 元可补差价升级）。购买时仅需使用软件显示的 8 位“本机编号”，前往软件内“购买与激活”或官网 [https://erenformoney.com/buy](https://erenformoney.com/buy) 即可获取离线激活码。

---

## 系统要求

- **支持**：Android 7.0（API 24）及以上的安卓手机（支持 `arm64-v8a` / `armeabi-v7a`）。
- **不支持**：苹果手机（iPhone / iPad）；升级到鸿蒙 5（纯血鸿蒙）的华为手机暂不支持。

---

## 下载与安装步骤

1. 点击上方 [**Releases 最新版本**](https://github.com/naoxiao/shilaohua-releases/releases/latest)，下载附件中的 `shilaohua-x.x.x.apk` 安装包（或在官网 [https://erenformoney.com](https://erenformoney.com) 直接下载）。
   - 如果在微信中打开链接，请点右上角 `···` 选择“在浏览器打开”后再下载。
2. 下载完成后点击安装包；若系统提示“允许安装未知来源应用”，按提示开启即可。
3. 本软件通过官网与 GitHub Releases 独立分发，安装时手机可能提示“未通过应用商店安全检测 / 可能有风险”，确认下方官方签名指纹一致后选择**“仍要安装”**或**“继续安装”**即可。
4. 安装后打开软件，跟随内置的动画引导开启“无障碍”权限即可开始使用。
   - **Android 13 及以上**：如果无障碍开关呈灰色无法开启，请按软件引导完成“允许受限设置”。
   - **版本更新**：下载新版 APK 直接覆盖安装即可，原有无障碍权限、自定义设置与激活状态均会自动保留。

---

## 正版与完整性校验（防篡改）

请务必仅从本仓库 [Releases](https://github.com/naoxiao/shilaohua-releases/releases) 或官网 [https://erenformoney.com](https://erenformoney.com) 下载安装包。

- **应用包名（Application ID）**：`com.antijump.helper`
- **官方签名证书 SHA-256 指纹**：
  ```text
  9501ff7de789c98aae0ca6656e6de8a93c05da0e71572a3c2de63fb663e61940
  ```

每次发布都会同时附带 `SHA256SUMS.txt` 文件。技术用户可在电脑端校验：

```bash
# 1. 校验安装包文件 SHA-256（与对应 Release 的 SHA256SUMS.txt 比对）
shasum -a 256 shilaohua-*.apk

# 2. 校验 APK 签名证书指纹（应与上方官方 SHA-256 完全一致）
apksigner verify --print-certs shilaohua-*.apk
```

---

## 问题反馈与联系我们

- **问题反馈 / 页面适配建议**：欢迎在 [GitHub Issues](https://github.com/naoxiao/shilaohua-releases/issues) 提交反馈（提交时请勿附带个人隐私信息或激活码）。
- **官方网站**：[https://erenformoney.com](https://erenformoney.com)
- **联系邮箱**：[erenformoney@gmail.com](mailto:erenformoney@gmail.com)

---

## 版权与许可声明

- 本软件为**闭源商业软件**，保留所有权利（All Rights Reserved），详见 [LICENSE](./LICENSE)。
- 软件内置的部分第三方规则数据遵循 MIT 许可证，详见 [THIRD_PARTY_NOTICES.txt](./THIRD_PARTY_NOTICES.txt)。
