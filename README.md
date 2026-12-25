# 适老化触控辅助工具（又称“摇一摇严父”）

> **重要说明：本仓库为官方公开下载与反馈仓库，仅用于发布编译并签名后的安卓安装包（APK）及版本说明，不包含软件源代码（非开源项目）。**

专为长辈与普通安卓用户设计的触控辅助工具：开屏页的“跳过”、弹窗的“×”、推广卡片的“不感兴趣”、页面角落浮窗的“×”，轻轻**摇一摇手机**，即可替您点击页面自带的关闭按钮；被误拉进其他 App 时，摇一下还能一键返回。

- **最新版本下载（GitHub Releases）**：👉 [**点击前往 Releases 下载最新 APK**](https://github.com/naoxiao/shilaohua-releases/releases/latest)
- **官方下载站与购买激活**：👉 [https://erenformoney.com](https://erenformoney.com)
- **硬核横向对比视频（B 站）**：🎬 [**李跳跳、GKD、跳跳虎、disAD 四强硬核横评！遇上“合法+通用规则”的新对手谁更顶？**](https://b23.tv/aENuqKF)
- **当前最新版本**：`v0.5.0`（Android 7.0+，全部功能可免费试用 2 小时）

---

## 主要功能

1. **摇一摇关闭开屏页**：打开 App 出现开屏页时，轻抖一下手机，替您点击页面自带的“跳过”。
2. **摇一摇关闭弹窗**：遇到红包、活动、提醒、签到等各类弹窗时，轻抖一下替您点击“× / 关闭 / 暂不”。
3. **摇一摇关闭推广卡片**：信息流里的推广卡片，摇一摇替您点击“⋮”并选择“不感兴趣”。
4. **摇一摇关闭浮窗**：页面角落的悬浮小图，摇一摇替您点击旁边的“×”。
5. **防止乱跳转**：
   - **误跳转返回**：不小心被拉进购物 App 或其他应用时，手机振动提示，摇一下立即返回原 App（可在软件设置中开启）。
   - **取消跳转提醒**：遇到系统弹出“正在尝试打开……”提示框时，摇一下替您点击“取消”。
6. **教一下**：遇到暂时关不掉的新页面，可通过截图手指画圈教软件认识关闭按钮（截图仅看一眼不保存），并向下兼容导入 GKD 规则。

---

## 软件界面预览

界面简洁清爽、全离线运行；首页顶部即可直接调节“摇的力度”（支持“不容易误触”等多档灵敏度），下滑可开启“教一下”与“防止乱跳转”三件套。点击图片可查看大图：

<table>
  <tr>
    <td align="center" width="25%">
      <a href="./assets/ui_home_top.png"><img src="./assets/ui_home_top.png" width="190" alt="首页上半屏：运行状态、摇的力度（不容易误触）、摇一下就关与底部下滑提示" /></a><br />
      <b>首页 · 力度与开关</b><br />
      <sub>“摇的力度”置顶，一目了然</sub>
    </td>
    <td align="center" width="25%">
      <a href="./assets/ui_home_bottom.png"><img src="./assets/ui_home_bottom.png" width="190" alt="首页下半屏：四大关闭开关、教一下与防止乱跳转三件套" /></a><br />
      <b>首页 · 教一下与防乱跳</b><br />
      <sub>下滑开启“教一下”和防乱跳</sub>
    </td>
    <td align="center" width="25%">
      <a href="./assets/ui_shake_test.png"><img src="./assets/ui_shake_test.png" width="190" alt="测摇晃力度页面：实时峰值加速度与灵敏度阈值" /></a><br />
      <b>测摇晃力度</b><br />
      <sub>实时查看力度与灵敏度刻度</sub>
    </td>
    <td align="center" width="25%">
      <a href="./assets/ui_teach.png"><img src="./assets/ui_teach.png" width="190" alt="教一下页面：用截图圈出关闭按钮、规则导出与导入" /></a><br />
      <b>教一下</b><br />
      <sub>截图圈选按钮，支持导入导出</sub>
    </td>
  </tr>
</table>

---

## 硬核横评对比视频（vs 李跳跳 / GKD / 跳跳虎 / disAD）

想在 90 秒内直观了解本工具与传统跳广告软件的本质差异？点击下方封面前往 B 站观看完整 10 维度硬核横评：

[![李跳跳、GKD、跳跳虎、disAD 四强硬核横评！遇上“合法+通用规则”的新对手谁更顶？](./assets/compare_video_cover.jpg)](https://b23.tv/aENuqKF)

> 🎬 **B 站视频直达**：[**李跳跳、GKD、跳跳虎、disAD 四强硬核横评！遇上“合法+通用规则”的新对手谁更顶？**](https://b23.tv/aENuqKF)

**核心优势速览：**
- **合法合规、可持续更新**：回归合法无障碍辅助触控本质——不摇绝不动手、只点页面自带合法关闭键、不碰网络层（不占 VPN/DNS）、不改第三方 App、不碰视频贴片，远离停更与删库风险。
- **训练出通用规则引擎**：告别逐个 App 写死控件 ID 与满世界找第三方订阅源，靠语义、几何布局、模态层级与端侧视觉泛化通杀，天然抗改版。
- **灵敏度 9 档联动抢跑**：上限对齐法规摇一摇三阈值（`15 m/s²` / `3 秒` / `35°`），加速度与持续时间联动下探至 `0.1 m/s²` 与 `10 ms` 且不限转角，抢先触发、零误触。
- **2.3 MB 自研轻量 C++ 端侧视觉**：专治无障碍树为空的画布假按钮，摇动且读不到节点时才看一眼内存，阅后即焚不落盘。
- **独创防乱跳三件套 & 物理零联网**：覆盖误跳摇回、系统跳转框取消、通知栏偷偷下载刹停；权限清单无 `INTERNET` 权限、不占系统 VPN、兼容 Android 7.0+（32/64 位）。

---

## 隐私与安全说明

- **完全离线运行**：本软件不联网，不收集、不上传您手机上的任何屏幕内容或个人数据。
- **仅在摇动时响应**：软件仅在您主动摇一摇手机时替您点击页面原有按钮，不做后台静默操作。
- **免费试用**从首次开启无障碍服务时开始，连续计时 2 小时。升级沿用原试用开始时间，到期后保留已购买的功能。
- **购买与激活**：9.9 元一次买断、永久使用全部功能（一杯咖啡的钱，永久解锁全部功能，也支持作者继续更新适配；无订阅、无二次升级收费）。购买时仅需使用软件显示的 8 位“本机编号”，前往软件内“购买与激活”或官网 [https://erenformoney.com/buy](https://erenformoney.com/buy) 即可获取离线激活码。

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
