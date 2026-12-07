<div align="center">
  <img src="assets/icon.png" width="96" height="96" alt="ZEEWHO App Icon" />
  <h1>ZEEWHO</h1>
  <p>面向 ZEEHO / 极核电动两轮车的 iOS 独立车机投屏与遥测客户端</p>
  <p>
    <a href="https://github.com/zeewho-labs/zeewho-release/releases/latest">
      <img src="https://img.shields.io/github/v/release/zeewho-labs/zeewho-release?label=Latest&color=0A84FF&style=flat-square" alt="Latest Release" />
    </a>
    <img src="https://img.shields.io/badge/iOS-16.0%2B-1C1C1E?style=flat-square" alt="iOS 16.0+" />
    <img src="https://img.shields.io/badge/Bundle_ID-com.zeewho.labs.app-2C2C2E?style=flat-square" alt="Bundle ID" />
    <a href="https://github.com/zeewho-labs/themes">
      <img src="https://img.shields.io/badge/Themes-zeewho--labs%2Fthemes-34C759?style=flat-square" alt="Themes Repo" />
    </a>
  </p>
  <p>
    <a href="https://github.com/zeewho-labs/zeewho-release/releases/latest"><strong>下载最新版 IPA / TIPA</strong></a>
    &nbsp;&middot;&nbsp;
    <a href="#安装与订阅"><strong>AltStore 源订阅</strong></a>
    &nbsp;&middot;&nbsp;
    <a href="docs/SELF_SIGN_GUIDE.md"><strong>全能签自签教程</strong></a>
    &nbsp;&middot;&nbsp;
    <a href="#界面预览"><strong>界面预览</strong></a>
    &nbsp;&middot;&nbsp;
    <a href="https://github.com/zeewho-labs/themes"><strong>官方主题仓</strong></a>
  </p>
</div>

---

## 核心特性

- **首页展台与车机投屏**：实时查看电量、预估续航、前后胎压与停车位置，支持一键连接车机投屏与锁屏后台持续出帧。
- **多主题仪表引擎**：内置原生经典仪表与多套社区风格主题，支持全屏仪表、高德导航分屏投屏以及自定义布局工坊（图片/动图/视频背景 + 多项实时数据排版）。
- **外部主题与订阅源**：内置官方主题订阅源（[zeewho-labs/themes](https://github.com/zeewho-labs/themes)），支持 `.zip` / `.zhtheme` 本地导入、网络直链与 JS 脚本主题渲染。
- **多品牌蓝牙 BMS 与骑行记录**：支持蚂蚁（Ant）、嘉佰达（JBD）、极空（JK）、达锂（Daly）等蓝牙 BMS 实时采集电压、电流、功率、压差与单体电芯，内置骑行轨迹回放、能耗统计与热力图。
- **桌面小组件与实时活动**：提供 iOS 桌面车况小组件及锁屏/灵动岛充电实时活动。

---

## 安装与订阅

### 方式一：订阅软件源（推荐，自动推送更新）

复制下方地址，在 **AltStore Classic**、**SideStore** 或 **TrollApps** 的「源 / Sources」中添加即可一键安装并接收后续版本更新：

```text
https://raw.githubusercontent.com/zeewho-labs/zeewho-release/main/altstore-source.json
```

### 方式二：手动下载安装包

前往 [Releases 页面](https://github.com/zeewho-labs/zeewho-release/releases/latest) 选择对应包体：

| 安装方式 | 下载文件 | 说明 |
| --- | --- | --- |
| **TrollStore（巨魔）** | `ZEEWHO-x.y.z.tipa` | 推荐，直接安装，包含全部扩展与完整系统权限 |
| **AltStore / SideStore / 自签工具** | `ZEEWHO-x.y.z.ipa` | 未签名 IPA，适用于各类签名工具或个人/企业开发者证书 |
| **完整性校验** | `ZEEWHO-x.y.z.sha256.txt` | 对应版本 `.ipa` 与 `.tipa` 的 SHA-256 校验值 |

### 方式三：全能签 + 淘宝个人证书自签（无巨魔 / 免电脑小白推荐）

没有 TrollStore（巨魔）环境、也不想每 7 天用电脑给免费 Apple ID 续签，可以使用手机端 **全能签** 配合淘宝购买的个人 P12 证书在手机上自助签名安装，详见保姆级图文步骤与避坑指南：

- [小白自签安装教程（全能签 + 淘宝个人证书）](docs/SELF_SIGN_GUIDE.md)
- 视频实操参考：[B 站检索「全能签 淘宝证书 IPA 签名教程」](https://search.bilibili.com/all?keyword=%E5%85%A8%E8%83%BD%E7%AD%BE+%E6%B7%98%E5%AE%9D%E8%AF%81%E4%B9%A6+IPA%E7%AD%BE%E5%90%8D%E6%95%99%E7%A8%8B)

> [!NOTE]
> 使用**免费个人 Apple ID** 通过 AltStore / SideStore 侧载时，受 iOS 系统限制需移除扩展插件（小组件、分享扩展与录屏投屏扩展不可用），且自动加入热点与读取 Wi-Fi SSID 权限无法签名，请手动连接车机 Wi-Fi 热点。使用**付费开发者证书**或 **TrollStore** 可获得全部功能。

---

## 界面预览

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/01-home-cockpit.png" alt="首页展台与车机投屏控制" />
      <br />
      <sub><strong>首页展台与投屏控制</strong></sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/02-hud-themes.png" alt="车机投屏多主题引擎" />
      <br />
      <sub><strong>车机投屏多主题引擎</strong></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/04-theme-gallery.png" alt="主题画廊与订阅源" />
      <br />
      <sub><strong>主题画廊与订阅源</strong></sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/03-theme-import.png" alt="外部主题导入" />
      <br />
      <sub><strong>外部主题导入（本地 / 网络 / 订阅源）</strong></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/05-bms-rides.png" alt="多品牌 BMS 电池监测与骑行记录" />
      <br />
      <sub><strong>多品牌 BMS 电池监测与骑行记录</strong></sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/06-widgets.png" alt="iOS 桌面车况与充电小组件" />
      <br />
      <sub><strong>iOS 桌面车况与充电小组件</strong></sub>
    </td>
  </tr>
</table>

---

## 主题订阅源

客户端已默认内置官方主题源，如需手动添加或参与社区主题投稿，请访问 [zeewho-labs/themes](https://github.com/zeewho-labs/themes)：

```text
https://raw.githubusercontent.com/zeewho-labs/themes/main/feed.json
```

---

<div align="center">
  <sub>由主仓库 GitHub Actions 自动构建并同步发布 &middot; 包名 <code>com.zeewho.labs.app</code></sub>
</div>
