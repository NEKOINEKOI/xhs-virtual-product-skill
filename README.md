# xhs-virtual-product

<!-- TOMOAI:LANG:BEGIN -->
**中文** · [English](README.en.md)
<!-- TOMOAI:LANG:END -->

小红书虚拟产品执行协议。用于选品判定、笔记生成、成交与交付检查、不出单诊断。只保留判断规则与执行动作，不收录收益个案。

## 四个动作

| 动作 | 内容 | 输出 |
|---|---|---|
| 判品 | 类目准入复核、版权自查、五项判据、低粉高销对标拆解 | `结论：通过 / 否决` + 逐项理由 + 目标人群与长尾词 3–5 个 |
| 出笔记 | 流量池判定、首图与标题结构、内页与正文规范、硬红线 | 标题 3 候选 / 首图文案 / 正文 / 关键词与话题 / 挂链检查项 |
| 成交交付 | 商品页检查、交付物组装、自动发货配置、售后边界 | 发布前逐项确认清单 |
| 诊断 | 合规检查 + 漏斗数据定位第一个失败环节 | `失败环节：第 N 环` + 证据 + 唯一修正动作 + 复测指标 |

## 安装

作为 WorkBuddy 用户级 skill：

```bash
git clone https://github.com/NEKOINEKOI/xhs-virtual-product-skill.git ~/.workbuddy/skills/xhs-virtual-product
```

或直接把仓库中的 `SKILL.md` 放到 `~/.workbuddy/skills/xhs-virtual-product/SKILL.md`。

## 依赖与分工

- `dbs-xhs-title`：标题公式
- `dbs-content-risk-check`：内容风险通用检查

本 skill 只规定虚拟品类埋词、结构与硬红线，不重复造标题公式轮子。

## 边界

- 不含开店注册、类目申请、自动发货工具接入的完整 SOP
- 不保证收益；平台规则与准入条件在 2026 年多次调整，执行前须到千帆后台核对当期口径
- 排除好评返现、诱导删差评、站外问卷收集截图与收款码等规避平台监控的操作

<!-- TOMOAI:FOOTER:BEGIN -->
---

## 关于作者与许可

我是智井（TOMOAI），AI 自媒体博主，运营微信公众号「智井AI」与同名视频号，内容以 AI 工具测评和实战方法为主。

本项目及 TOMOAI 其他开放项目**仅供个人学习与自用，禁止商用**（包括但不限于销售、出租、集成进付费产品、对外提供有偿服务、在商业环境中使用）。第三方依赖、工具与素材遵循各自许可。完整条款见 [LICENSE](LICENSE)。

<div align="center">

| 微信公众号 · 智井AI | 微信视频号 · 智井AI |
| :---: | :---: |
| <img src="assets/brand/wechat-public-account.png" alt="智井AI 公众号二维码" width="220" /> | <img src="assets/brand/video-channel.png" alt="智井AI 视频号二维码" width="220" /> |

扫码关注，获取 AI 工具测评与实战更新。项目对你有帮助，可以给个 Star。

[@NEKOINEKOI](https://github.com/NEKOINEKOI) · 智井AI · TOMOAI

</div>
<!-- TOMOAI:FOOTER:END -->
