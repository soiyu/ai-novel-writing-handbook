# 改笔 Gaibi ×《AI 实战写网文：从 0 到 1 系列教程》开源实战手册

[![License](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![De-AI Model](https://img.shields.io/badge/开源去AI味模型-Qwen3.5--Novel--DeAI-2E8B70)](https://github.com/soiyu/Qwen3.5-Novel-DeAI)
[![Hugging Face](https://img.shields.io/badge/HuggingFace-Qwen3.5--4B--Novel--DeAI--v7.3-yellow)](https://huggingface.co/soiyu/Qwen3.5-4B-Novel-DeAI-v7.3)
[![ModelScope](https://img.shields.io/badge/ModelScope_国内高速-Qwen3.5--4B--DeAI-624AFF)](https://www.modelscope.cn/models/soiyu6688/Qwen3.5-4B-Novel-DeAI-v7.3)
[![Online Studio](https://img.shields.io/badge/在线润稿台-改笔_Gaibi_去AI味润色-0F766E)](https://no.aishownow.cn/)

> **前提**：别信什么“AI 一键日更十万字”，<mark><strong>不要去写你自己都不看的小说</strong></mark>。连你自己都读不下去的流水账，生成再快也只是电子垃圾。

本仓库是 **改笔（Gaibi）** 维护的 14 期日更实战系列 **《AI 实战写网文：从 0 到 1 系列教程》** 开源图文与模板总库，配套 **[站内超轻量教程专区](https://no.aishownow.cn/tutorials/ai-novel-0-to-1/)** 同步更新。

我们不发半吊子试水小说去赌上架，也不堆散乱无用的“百条万能提示词”——全程基于开源写作技能包 **[zenstory-ai/oh-story](https://github.com/zenstory-ai/oh-story)** 实战拆解，手把手带你把 **扫榜拆文、设定锁定、伏笔按点回收、高潮有张力、多视角对抗审稿、保真去AI味与网文润色** 跑成一套普通网文作者就能稳定复用的 AI 写小说流水线。

---

## 交流与同步阅读

- **作者实战交流 QQ 总群**：**`1125224586`**（进群备注：`GitHub` 或 `看第几课来的`，交流大纲、伏笔账本、`oh-story` 环境配置与去AI味润色实战）
- **在线教程专区（免梯子极速访问）**：[https://no.aishownow.cn/tutorials/ai-novel-0-to-1/](https://no.aishownow.cn/tutorials/ai-novel-0-to-1/)
- **开源去AI味模型与长章润色工具集**：[GitHub · `soiyu/Qwen3.5-Novel-DeAI`](https://github.com/soiyu/Qwen3.5-Novel-DeAI) / [魔搭国内高速 · `soiyu6688/Qwen3.5-4B-Novel-DeAI-v7.3`](https://www.modelscope.cn/models/soiyu6688/Qwen3.5-4B-Novel-DeAI-v7.3) / [Hugging Face · `soiyu/Qwen3.5-4B-Novel-DeAI-v7.3`](https://huggingface.co/soiyu/Qwen3.5-4B-Novel-DeAI-v7.3)（Apache-2.0，6GB 显存本地离线润色）
- **免部署在线去AI味润色与检测**：**[改笔（Gaibi）在线润稿台](https://no.aishownow.cn/)**（网文 / 公众号双垂类 27B 模型，注册免费试改约 1 万字） · **[免费中文 AI 味检测器](https://no.aishownow.cn/checker.html)** · **[魔搭免费创空间体检台](https://www.modelscope.cn/studios/soiyu6688/chinese-ai-cliche-detector)**

---

## 第一季 14 天完整课表

| 期数 | 教程主题 | 核心可复用产物 | 状态 |
|---|---|---|---|
| **新手特辑** | [零基础保姆级！5 步装好 AI 写小说神器 oh-story（DSH 真机一步步教，照抄就能开写）](./series_01_ai_novel/ep00_install/README.md) | 国产三大桌面 Agent 选型（DSH / WorkBuddy / 豆包）+ DSH 真机 5 步全自动安装指令 + `oh-story` 常用命令速查 | 已发布 |
| **Day 01** | [想用 AI 写长篇网文，工具到底怎么选？（2026 开源框架实测）](./series_01_ai_novel/ep01/README.md) | Top 6 实测横评 + `oh-story` 切国内镜像源一键安装提示词 | 已发布 |
| **Day 02** | [工作台搭好先别急着写：锁死「作者记忆」，彻底戒掉 AI 流水账！](./series_01_ai_novel/ep02/README.md) | 搭台 3 避坑 + `Author Memory` 6 层优先级图解 + 同场景真稿对照 + 一键提示词 | 已发布 |
| **Day 03** | [别让 AI 直接写第一章！开书前先扫榜，3 步拆出爆款「黄金三章」](./series_01_ai_novel/ep03/README.md) | V1/V2 红圈对照 + 四平台扫榜指标 + 黄金三章自动停靠拆文与一键提示词 | 已发布 |
| **Day 04** | [黄金三章定生死！起因后置 + 半收尾断章：让 AI 写出勾人开篇的三板斧](./series_01_ai_novel/ep04/README.md) | `4→1→3→2` 倒排公式 + 金手指亮一半 + 半收尾断章指令 | 已发布 |
| **Day 05** | [设定写了一大堆，AI 照样把角色写崩？用 oh-story 3 分钟搭出「可触发人物卡 + 关系网」](./series_01_ai_novel/ep05/README.md) | 4 份可触发活卡片结构 + 3 步落盘与验收流 + 一键建卡指令 | 已发布 |
| **Day 06** | [AI 写主角总像“塑料工具人”？全网老作者立体人设 4 招，直接填活人物卡（Day 06）](./series_01_ai_novel/ep06/README.md) | V1/V2 领赏戏对照 + 龙空责编安全反差 vs 毒点雷达 + 250字压力试戏升级指令 | 已发布 |
| **Day 07** | [别再让反派桀桀冷笑送人头！网文老作者高智商反派与蜘蛛网人物关系心法（Day 07）](./series_01_ai_novel/ep07/README.md) | 反派 3 铁律 + 配角独立利益 + 蜘蛛网关系升级指令 | 已发布 |
| **Day 08** | [一让 AI 写细纲就剧透全书？3 步用 oh-story 落盘「卷纲单元卡 + 10 章带锁细纲」（Day 08）](./series_01_ai_novel/ep08/README.md) | 3 层大纲落盘 + 卷纲单元卡 + 10 章带锁细纲一键指令 | 已发布 |
| **Day 09** | [为什么你用 AI 写网文总是平淡如水？起点番茄老作者压箱底的「一章四拍 + 高低压」细纲心法（Day 09）](./series_01_ai_novel/ep09/README.md) | 同章流水账 vs 一章四拍对照 + 高低压波浪与期待债 + 四类黄金断章一键升级指令 | 已发布 |
| **Day 10** | 伏笔怎么埋才不会被 AI 忘掉？三层埋线法 + 状态表强制回收 | 伏笔状态机追踪表模板 | 筹备中 |
| **Day 11** | AI 写的高潮总像白开水？蓄压、反转与延迟满足控拍实战 | 高潮五拍节拍表 + 情绪梯度约束 | 筹备中 |
| **Day 12** | 长篇防“失忆”架构：人物状态机、战力账本与作者记忆 | 跨章人物状态与资产账本模板 | 筹备中 |
| **Day 13** | 别直接发！多视角 AI 对抗式审稿，自动揪出吃书与逻辑漏洞 | 三视角对抗审稿报告与修稿闭环 | 筹备中 |
| **Day 14** | 存量半成品老稿怎么接管？逆向导入与短篇反转结构实战 | 老稿导入清单与 8000 字短篇反转表 | 筹备中 |
| **Day 15** | 写完初稿 AI 味太重怎么去？提示词三遍法 vs 专训模型真稿实测 | 真实网文样稿双栏盲评实测数据 | 筹备中 |
| **Day 16** | 从 0 到 1 全流程收官：一套可落地的 AI 写网文标准 SOP + 全套模板速查 | 全套总图 + 伏笔/高潮/审稿速查手册 | 筹备中 |

---

## 快速起步：一句话让桌面 AI 助手配齐环境并装好 `oh-story`

复制下面这段话发给你的桌面 AI 助手（Claude 桌面端 / Antigravity / Codex / OpenClaw 等），它会先体检、切好国内镜像源，在你确认后直接装好全套 13 个写作模块：

```text
请帮我直接把开源写网文工具包 oh-story 的本地环境配齐并装好（先做体检，正式安装前先等我点头确认）：
1. 检查我这台电脑当前的 Node、Python 和 Git 是否就绪，用普通人能听懂的大白话告诉我缺哪一项；
2. 为了防止国内网络下载卡住，请优先帮我配置好国内镜像源（npmmirror 淘宝源 / 清华 PyPI 源）；
3. 等我确认后，直接帮我把全套 oh-story 写作技能包（npx skills add zenstory-ai/oh-story-claudecode -y -g）装进我当前的桌面 AI 助手；
4. 装完自动核对 13 个写作模块是否完整就位，告诉我一切就绪，准备进入下一课建书目录和打开本地可视化工作台。
```

---

## 仓库目录结构

```text
ai-novel-writing-handbook/
├── README.md                    # 总纲与 14 天课表导航
├── series_01_ai_novel/          # 第一季《AI 实战写网文：从 0 到 1》日更正文、实图与模板
│   └── README.md
└── LICENSE                      # MIT License
```

如果这套教程对你有帮助，欢迎点右上角 **Star** 追更，或加入作者交流 QQ 群 **`1125224586`** 一起打磨实战流程。
