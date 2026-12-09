# TVbox-Configs

聚合公开视频接口，逐条按真实 CMS 响应探活、去重、分类，输出 TVBox / 影视仓 / MoonTV 等客户端可直接导入的订阅文件。GitHub Actions 每周一 00:00（北京时间）重新生成一次；源有改动可在管理页立即触发。

[English](README_EN.md) · [免责声明](DISCLAIMER.md) · [管理页](https://loonature.github.io/TVbox-Configs/) · [实时状态](api/status.json)

## 快速开始

TVBox / 影视仓：设置 → 配置地址，填入：

```
https://ghproxy.net/https://raw.githubusercontent.com/loonature/TVbox-Configs/main/api/tvbox.json
```

打不开时按顺序换线路：`gh-proxy.org` → `ghfast.top` → Raw 直连 → GitHub Pages。管理页「订阅地址」可一键复制全部线路。

影视仓导入后在「仓库管理」启用；换地址前先删旧配置并清缓存。

## 订阅文件

| 文件 | 客户端 | 用法 |
| :-- | :-- | :-- |
| `api/tvbox.json` | TVBox / 影视仓 | 单仓配置地址 |
| `api/tvbox.txt` | 支持多仓的 TVBox / 影视仓 | 多仓 TXT 入口 |
| `api/moontv.json` | MoonTV / LunaTV / KatelyaTV / DecoTV / MoonTVPlus | 粘贴 JSON |
| `api/list.json` | OuonnkiTV / KVideo / LibreTV | 数组源清单 |
| `api/sources.txt` | 接受 `名称\|API` 的客户端 | 纯文本清单 |
| `api/healthy.json` | 脚本 / 看板 | 仅可用源，含延迟、分类、可搜标记 |

`status.json`、`mirror.json`、`index.json` 为内部数据，不要填进客户端；`probe.json` 由网页「测试」触发的云端检测按需生成。

## 维护

- 只有探测通过（返回真实片单且带可播链接）的源才会写进订阅。
- 标注为「成人」的条目**默认不写入任何对外订阅文件**，只保留在 `sources/sources.json` 里继续编辑与探活；确需发布时用 `-allow-adult` 或环境变量 `TVBOX_ALLOW_ADULT=1` 显式开启。
- 管理页支持新增、批量导入、测试、编辑、启停、删除；改动先写入 `sources/sources.json`，点「立即重新生成」或等每周任务后发布。未设令牌时为只读。
- 删除会记入 `removed`，源库不会把已删接口重新抓回；`sources/feeds.json` 是一次性队列，抓取成功即清空。

## 部署

1. Fork 本仓库，在 Actions 启用工作流。
2. Settings → Pages：`Deploy from a branch`，分支 `main`、目录 `/ (root)`。
3. 仓库设为 Public；在管理页填入仅授权本仓库 `Contents`、`Actions` 读写的 fine-grained token。

订阅链接会自动使用你的用户名与仓库名。

## 免责声明

本项目是**配置文本生成器**，不是内容提供者。它只把第三方视频接口的**地址与分类标签**整理成文本，不抓取、不下载、不存储、不缓存、不转码、不代理、不分发任何音视频内容，也不具备播放能力。

- **接口来源**：由使用者自行录入，或来自使用者自行配置的第三方清单。本项目不拥有这些接口，未取得任何影视作品授权，不对其内容、版权状态、合法性与可用性作任何担保。
- **受限内容**：源清单可能包含第三方提供的「成人 / NSFW」接口，仅限达到法定成年年龄的用户；未满 18 周岁（或所在地更高年龄）者不得访问或导入。
- **风险自担**：使用风险自负。**免责声明不能免除强制性法律规定的责任，也不能作为侵权抗辩理由**。请自行确认符合所在地法律法规与平台规则，不得将订阅用于对外提供点播、直播或商业分发。
- **侵权处理**：权利人可通过仓库 Issue 提交通知，维护者核实后将删除或屏蔽相关条目。

完整条款共 17 节，涵盖项目性质与行为边界、第三方内容与知识产权、无担保、使用者义务、年龄限制、责任限制、使用者补偿、侵权通知与移除、许可范围、平台规则、适用法律与争议解决、条款可分性、修订与生效等，见 **[DISCLAIMER.md](DISCLAIMER.md)**；英文版见 [DISCLAIMER_EN.md](DISCLAIMER_EN.md)。
