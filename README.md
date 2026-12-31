# Scientific Presentation Cognition

An evidence-based AI skill for designing and reviewing scientific presentations.

**Design for cognition, not merely for decoration.**

Scientific Presentation Cognition translates research in cognitive psychology, multimedia learning, human–computer interaction and information visualization into actionable presentation-design and quality-review rules. It is intended for academic talks, lab meetings, thesis defenses, research progress reports and teaching, across disciplines and AI platforms.

## Before and after

The slides below are original, fictional examples created for this repository. They present the same synthetic benchmark data; the second reorganizes the information into a clear assertion, visual evidence and an explicit interpretation. No unpublished research or real experimental data are used.

| Before: dense information and competing focal points | After: grouped evidence and clear visual hierarchy |
| :---: | :---: |
| ![Conventional research slide, fictional benchmark](examples/before.png) | ![Cognition-oriented research slide, fictional benchmark](examples/after.png) |

## Core theories / 核心理论

| Theory | Application to scientific presentations |
|---|---|
| Gestalt Principles / 格式塔知觉原则 | Group related information through proximity, similarity, common region and continuity. |
| Cognitive Load Theory / 认知负荷理论 | Reduce unnecessary searching, decoding and cross-referencing. |
| Working Memory & Chunking / 工作记忆与组块 | Organize complex information into meaningful units. |
| Cognitive Communication / 认知沟通 | Align salience, discriminability, relevance and visual semantics with the message. |
| Multimedia Learning / 多媒体学习 | Coordinate graphics and explanation; use signaling, contiguity and segmentation appropriately. |
| Graphical Perception / 图形知觉 | Select accurate visual encodings based on the comparison or inference required. |
| Assertion–Evidence / 主张–证据 | Present a supported claim and the evidence that justifies it. |
| Computational Equivalence / 表征计算等价性 | Make relationships explicit to reduce visual search and inference costs. |

## Features

- Evidence-informed slide design and visual information organization
- Slide-by-slide review of cognitive load, grouping and attention hierarchy
- Chart selection, visual encoding and accessibility checks
- Verification of claim–evidence alignment and scientific content integrity
- Adaptation to projection, screen sharing and static reading
- Preservation of existing visual themes and user-selected colors

## Usage

Use the repository as an agent skill by placing its `SKILL.md` in an appropriate skill folder for your AI agent. Alternatively, provide the file directly to your assistant as instructions.

Example:

> Use scientific-presentation-cognition to audit this research presentation. Preserve the source data and existing color palette. Improve information organization, cognitive efficiency, and visual hierarchy. Report issues before editing.

The skill contains a generic implementation and review workflow; it does not claim that one template or color scheme is optimal for every presentation.

## Scientific foundations

- [Palmer (1992), Common Region: A New Principle of Perceptual Grouping](https://doi.org/10.1016/0010-0285(92)90014-S)
- [Sweller (1988), Cognitive Load During Problem Solving: Effects on Learning](https://doi.org/10.1016/0364-0213(88)90023-7)
- [Cowan (2001), The Magical Number 4 in Short-Term Memory](https://doi.org/10.1017/S0140525X01003922)
- [Kosslyn et al. (2012), PowerPoint Presentation Flaws and Failures: A Psychological Analysis](https://doi.org/10.3389/fpsyg.2012.00230)
- [Mayer (2017), Using Multimedia for E-learning](https://doi.org/10.1111/jcal.12197)
- [Cleveland & McGill (1984), Graphical Perception](https://doi.org/10.2307/2288400)
- [Garner & Alley (2013), How the Design of Presentation Slides Affects Audience Comprehension](https://writing.engr.psu.edu/ae_comprehension.pdf)
- [Larkin & Simon (1987), Why a Diagram is (Sometimes) Worth Ten Thousand Words](https://doi.org/10.1016/S0364-0213(87)80026-5)

See [SKILL.md](SKILL.md) for all twelve sources, their design implications, and limitations. Specific typography sizes, spacing, color choices and module counts are adjustable practical suggestions rather than experimentally established universal optima.

## 中文介绍

本项目将认知心理学、多媒体学习和信息可视化的实证原则整理为一套可复用的科研 PPT AI Skill，面向任何学科。它关注信息组织、阅读路径、认知负荷、主张与证据对应，以及数据完整性。参考论文与规范均在 SKILL.md 中注明，可供其他 AI 或使用者核查。

