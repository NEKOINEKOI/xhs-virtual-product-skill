# xhs-virtual-product

<!-- TOMOAI:LANG:BEGIN -->
[中文](README.md) · **English**
<!-- TOMOAI:LANG:END -->

An execution protocol for virtual products on Xiaohongshu. Covers product vetting, note drafting, sale and delivery checks, and no-order diagnosis. Contains only decision rules and execution steps, no income case studies.

## Four actions

| Action | Scope | Output |
|---|---|---|
| Vet product | Category admission check, copyright self-check, five criteria, breakdown of low-follower high-sales benchmarks | `Verdict: pass / reject` + item-by-item reasons + 3–5 target audience and long-tail keywords |
| Write note | Traffic pool check, cover and title structure, inner pages and body rules, hard red lines | 3 title candidates / cover copy / body / keywords and topics / link-check items |
| Close and deliver | Product page check, deliverable assembly, automated delivery setup, after-sales boundaries | Pre-publish checklist |
| Diagnose | Compliance check + funnel data to locate the first failing step | `Failing step: step N` + evidence + single corrective action + retest metric |

## Install

As a user-level WorkBuddy skill:

```bash
git clone https://github.com/NEKOINEKOI/xhs-virtual-product-skill.git ~/.workbuddy/skills/xhs-virtual-product
```

Or place `SKILL.md` from this repo at `~/.workbuddy/skills/xhs-virtual-product/SKILL.md`.

## Dependencies and division of work

- `dbs-xhs-title`: title formulas
- `dbs-content-risk-check`: general content risk check

This skill only defines keyword placement, structure and hard red lines for the virtual product category; it does not duplicate title formula work.

## Boundaries

- Does not include a full SOP for store registration, category application or automated delivery tool integration
- No income guarantee. Platform rules and admission criteria changed several times in 2026; verify current requirements in the Qianfan backend before acting
- Excludes review-for-refund, induced deletion of negative reviews, off-platform questionnaire screenshots, payment QR codes and other practices that evade platform monitoring

<!-- TOMOAI:FOOTER:BEGIN -->
---

## About the Author & License

I'm Zhijing (TOMOAI), an AI content creator behind the WeChat Official Account and WeChat Channels account "智井AI", covering hands-on AI tool reviews and practical workflows.

This project and all other TOMOAI open projects are **for personal learning and self-use only. No commercial use** (including but not limited to selling, renting, integrating into paid products, offering paid services, or using in a commercial environment). Third-party dependencies, tools and assets keep their own licenses. See [LICENSE](LICENSE) for details.

<div align="center">

| WeChat Official Account · 智井AI | WeChat Channels · 智井AI |
| :---: | :---: |
| <img src="assets/brand/wechat-public-account.png" alt="智井AI WeChat Official Account" width="220" /> | <img src="assets/brand/video-channel.png" alt="智井AI WeChat Channels" width="220" /> |

Scan to follow for AI tool reviews and practical updates. Star the repo if it helps.

[@NEKOINEKOI](https://github.com/NEKOINEKOI) · 智井AI · TOMOAI

</div>
<!-- TOMOAI:FOOTER:END -->
