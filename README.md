# 绑哪儿 · BangNaEr

**你的账号都绑在哪儿，一眼看清。**

绑哪儿是一款 iOS 账号绑定记录应用：把邮箱、手机号、微信、QQ、Apple、Google 等「登录身份」，和它们各自绑定的网站 / App 记在一起。哪个服务绑的是哪个邮箱、哪个手机号，换绑、注销、查漏时不用再靠记忆。

[![版本](https://img.shields.io/badge/version-1.0-blue)](https://github.com/Catsouth/bangnaer/releases)
[![许可证](https://img.shields.io/badge/license-GPL--3.0-green)](LICENSE)
[![平台](https://img.shields.io/badge/iOS-17%2B-black)](https://github.com/Catsouth/bangnaer/releases)

## 演示

<p align="center">
  <img src="docs/media/demo-full.gif" width="300" alt="绑哪儿操作演示">
</p>

<table align="center">
  <tr>
    <td align="center"><img src="docs/media/shot-sphere.jpg" width="260" alt="关系球"><br>关系球</td>
    <td align="center"><img src="docs/media/shot-wallet.jpg" width="260" alt="卡包"><br>卡包</td>
  </tr>
  <tr>
    <td align="center"><img src="docs/media/shot-sites.jpg" width="260" alt="全部 App"><br>全部 App</td>
    <td align="center"><img src="docs/media/shot-settings.jpg" width="260" alt="设置"><br>设置</td>
  </tr>
</table>

> 演示与截图均为应用内置的示例数据。

## 功能

### 记录与查看

- **卡包式身份管理**：邮箱、手机号、微信、QQ、Apple、Google、自定义，一种身份一张卡；横滑翻卡，一张卡看清它绑定的全部服务。
- **3D 关系球**：所有服务排成一颗球，拖动旋转、捏合缩放；点气泡看服务详情；长按顶部分组（Email / SIM / 自定义）弹出该组身份列表，选中一个身份后，球上只显示它绑定的服务，点空白恢复。
- **全部 App 列表**：按分组查看全部服务，支持分类筛选与搜索；行左滑可打开网站、编辑、删除，长按有完整菜单。
- **登录方式与状态标记**：每个服务可标注登录方式（密码 / 短信 / 第三方登录等）与使用状态，列表和详情里都能看到。

### 导入与整理

- **智能导入**：支持 Bitwarden / Vaultwarden 导出的 JSON、浏览器导出的 CSV，也可以直接粘贴一段文本或从剪贴板识别。导入只读取网站名和账号，先预览、去重再入库——**从不读取密码字段**。
- **自动识别添加**：新增身份时，剪贴板里的邮箱 / 手机号会自动成为候选，点一下填入。
- **换绑清单**：换手机号或邮箱时，按身份生成一份逐项打勾的换绑清单，进度会保存。
- **账号体检**：找出未绑定任何身份的服务、重复绑定等问题条目。
- **回收站**：所有删除先进回收站，删错了可以恢复。

### 安全

- **PIN + 面容 ID 锁定**：4–6 位 PIN（加盐哈希保存），可选 Face ID 解锁；冷启动自动上锁，后台超过 60 秒回来同样要解锁。
- **只存绑定关系，不存密码**：绑哪儿记录的是「哪个服务绑了哪个身份」，没有任何字段用来保存网站密码。

## 下载安装

发布的是**未签名 IPA**，需要用你自己的签名工具安装：

- GitHub Releases：<https://github.com/Catsouth/bangnaer/releases>（当前版本 1.0，构建 1043）
- 国内镜像（Gitee）：<https://gitee.com/illustrated-dictionary/bangnaer>

下载 IPA 后，用 AltStore / SideStore / 巨魔（TrollStore）等工具签名安装即可。系统要求 iOS 17 或更高版本。

## 快速上手

1. **加身份**：在卡包页添加你的邮箱、手机号等登录身份（剪贴板里有现成的会自动提示）。
2. **加网站**：给每个服务选好它绑定的身份，再标上登录方式。
3. **导入老数据**：以前用密码管理器的话，在设置里用智能导入，把导出文件喂进来一次补齐。
4. **开备份**：在设置里配好 WebDAV（见下文），之后每次保存都会自动备份。

第一次打开也可以先「载入示例」看一遍演示数据，觉得顺手再换成自己的。

## 数据与隐私

- 数据只保存在你自己的设备上。
- 应用不收集、不上传任何数据；唯一的对外传输是你自己配置的同步（WebDAV / Gist / iCloud），走的是你自己的账号和服务器。
- 不保存任何网站的密码；智能导入在解析时直接跳过密码字段。

## 同步与备份

### WebDAV

设置里填 WebDAV 地址、账号和密码（密码只存系统钥匙串）。保存后约 2 秒自动备份到云端，带内容哈希比对，没变化不重复上传；换设备时「从 WebDAV 恢复」一键还原。恢复前会先把本地现状另存一份，防止覆盖错。

### 加密 Gist 同步

也可以通过 GitHub Gist 同步：数据加密后存放在你自己的 Gist 里，适合没有 WebDAV 服务器的情况。

### iCloud 同步

开启后通过你自己的 iCloud 在设备间同步。

另外，随时可以在设置里导出 JSON 备份文件，导入时走系统文件选择器，自己的备份文件一定能导回来。

## 从源码构建

本仓库没有 Xcode 工程。构建由 GitHub Actions（`.github/workflows/ios.yml`）完成：在 macOS  runner 上用 `swiftc` 直接编译 `native-app/native/` 下的 Swift 源码，生成 App 图标与服务图标后打包成未签名 IPA。构建号 = git 提交数 + 1000。

推送到 `main` 或手动触发工作流即可出包；产物在工作流的 Artifacts 与 Releases 里。

## 项目结构

| 路径 | 内容 |
| --- | --- |
| `native-app/native/` | 原生 App 源码（SwiftUI），当前主线 |
| `native-app/tools/` | 图标生成、数据转换等脚本 |
| `native-app/ios/` | App 图标等资源模板 |
| `docs/` | 文档与 README 素材（`docs/media/`） |
| `scripts/` | 构建辅助脚本 |
| `src/`、`ios-app/` | 已冻结的网页版（v1.10.2）与旧壳工程，仅留档 |
| `tests/` | 网页版时期的测试脚本，仅留档 |

## 更新日志

版本变更见 [CHANGELOG.md](CHANGELOG.md)，安装包见 [Releases](https://github.com/Catsouth/bangnaer/releases)。

## 许可证与致谢

本项目以 **GPL-3.0** 开源（见 [LICENSE](LICENSE) 与 [NOTICE.md](NOTICE.md)）。

- 基于 [Ckxkx/account-atlas](https://github.com/Ckxkx/account-atlas)（作者 **huichen**）的原生 SwiftUI 源码二次开发，感谢原作者的开源工作。原项目的品牌资产（Logo、图标）不在 GPL 授权范围内，本项目未使用，App 图标为自制。
- 服务图标优先取自[离歌图标包](https://github.com/Catsouth/lige_icon)（作者 **lige47**，1,000+ 国内服务图标），缺失时自动补抓官方图标，感谢离歌的整理。
