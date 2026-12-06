# 光圈棱镜许可证 · AperturePrism License（APL 1.0）

**中英合订版 · Bilingual Consolidated Edition**

> **光圈决定进光量，棱镜决定折射线。**
> 光圈越开，愿意让渡的自由越多；棱镜的折射角度，决定了衍生作品必须沿着哪条光路走。

---

## 关于本文件

本文件是 **光圈棱镜许可证（AperturePrism License，简称 APL）1.0** 家族的**中英合订本**，
收录全部四个授权强度版本，**中文在前（第一部分），英文接续（第二部分）**，两部分的条目编号、
章节顺序、条款结构完全一一对应，可直接并排比对。

单版分册见同目录下 `APL-1.0-<代号>-<名称>.md`（中文正本）与 `.en.md`（英文对照）；
选用建议与落地步骤见 `README.md`。

**效力说明（重要）**：中文文本为**生效文本**，英文文本为方便阅读的对照译本。
两部分如有歧义或冲突，**以中文为准**（见各版第 8.3 条 / Article 8.3）。

版权持有人：**光圈棱镜 AperturePrism 团队及其贡献者**
官网：<https://www.aprism.top> · 邮箱：<hello@aprism.top>
代码托管：<https://gitea.binbim.top/AperturePrism> · <https://github.com/AperturePrism> · <https://cnb.cool/Apertureprism>

---

## 四个版本速查

| 版本 | 光圈档位 | 一句话定位 | 近似参照 |
| --- | --- | --- | --- |
| **APL-1.0-P 宽松版** | 全开 f/1.2 | 拿去用，随便改，商用也行，留下署名即可 | MIT / Apache-2.0 |
| **APL-1.0-W 弱著佐权版** | 恒星光 f/4 | 随便用，但改过的文件必须仍以 APL 开源 | MPL-2.0（文件级） |
| **APL-1.0-S 源码可见版** | 半收光 f/8 | 源码看得见、自用随便部署，**商用/商业托管要授权** | Elastic License 2.0（思路） |
| **APL-1.0-N 非商业版** | 针孔 f/22 | 只许读、学、跑、贡献，不许再分发、不许商用 | CC BY-NC-SA（思路） |

> 「近似参照」仅用于帮助理解强度，**不是**同一份许可证，也不代表可互换。

## 四版共同点（所有版本强制保留）

无论选哪一档，以下四项「光圈棱镜专属条款」都**不可删除、不可豁免**：

1. **版权声明不可移除** —— 源码、二进制、文档、关于页面中不得删除或遮蔽原作者版权声明与许可证全文。
2. **署名 + 修改声明** —— 对外分发衍生作品须保留「AperturePrism / 光圈棱镜」署名，并在显著位置说明由谁、于何时、做了哪些修改。
3. **品牌与商标保留** —— 「AperturePrism」「光圈棱镜」「APrism」名称、Logo、图标与域名**不在授权范围内**，不得暗示官方背书或冒充官方版本。
4. **网络服务标注来源** —— 若用本作品对外提供网络服务，须在服务首页或「关于/致谢」页显著标注来源与许可证链接。

此外四版都包含：专利授权条款（含专利报复终止）、违约终止与 30 日补救期、完整免责与责任限制、中华人民共和国法律适用。

> **一处差异请留意**：N 非商业版的贡献条款要求贡献者同意版权持有人可**以任何许可证（含商业许可证）再许可**，
> 这是 N 版维持双许可（非商业版 + 商业授权）的基础；P/W/S 三版无此要求。

---

## 目录

**第一部分 · 中文正本**

- 其一 · APL-1.0-P 宽松版
- 其二 · APL-1.0-W 弱著佐权版
- 其三 · APL-1.0-S 源码可见版
- 其四 · APL-1.0-N 非商业版

**第二部分 · English Reference Translation**

- Part One · APL-1.0-P Permissive Edition
- Part Two · APL-1.0-W Weak Copyleft Edition
- Part Three · APL-1.0-S Source-Available Edition
- Part Four · APL-1.0-N Non-Commercial Edition

---
---

# 第一部分 · 中文正本

> 本部分为生效文本。以下四版共享同一套定义框架与专属条款，仅授权强度不同。


---

## 其一 · APL-1.0-P 宽松版

**AperturePrism License — Permissive Edition**  
版本 1.0 · 代号 `APL-1.0-P`  
SPDX 标识：`LicenseRef-AperturePrism-1.0-P`

版权所有 (c) 2025-2026 光圈棱镜 AperturePrism 团队及其贡献者  
<https://www.aprism.top> · <hello@aprism.top>

---

### 序言

光圈棱镜是一支由设计师与工程师组成的独立团队。我们把代码看作光：**光只有在被折射、被复用、被继续传递之后，才真正照亮东西**。因此本版本选择把光圈开到最大——你可以自由地取用、修改、分发甚至售卖基于本作品的服务，只需让后来的人始终看得见光是从哪里来的。

本许可证是**条款式授权**，不是放弃版权。凡行使本许可证授予的权利，即视为你已完整阅读、理解并同意全部条款。

---

### 第一条 定义

1.1 **「本许可证」** 指本部分《光圈棱镜许可证（宽松版）》1.0 版全文。

1.2 **「本作品」** 指版权持有人以本许可证发布的软件、源代码、文档、设计资源及其他材料，包括其全部或部分内容。

1.3 **「版权持有人」** 指光圈棱镜 AperturePrism 团队及对本作品享有著作权的各位贡献者。

1.4 **「您」** 指行使本许可证授予之权利的自然人或法人，包括其雇员与受托方。

1.5 **「修改」** 指对本作品任何部分的增删、改写、重构、翻译、移植、反编译后重建，或以其他方式产生的、整体上非原样的新版本。

1.6 **「衍生作品」** 指基于本作品全部或实质性部分所形成的任何作品，包括修改版本、将本作品与其他材料组合形成的整体作品，以及由本作品直接生成的产物。

1.7 **「分发」** 指以任何方式向第三方提供本作品或其衍生作品的副本，包括但不限于发布、传输、上架应用商店、镜像、内网共享、随硬件交付，无论是否收费。

1.8 **「官方标识」** 指「AperturePrism」「光圈棱镜」「APrism」文字标识、可识别的光圈棱镜 Logo、图标、视觉识别元素，以及 `aprism.top` 及其子域名。

1.9 **「关联方」** 指直接或间接控制您、被您控制，或与您共同受第三方控制的任何实体；「控制」指持有过半数表决权、占据董事会多数席位，或通过协议、股权及其他安排实际决定其经营管理的权力。

---

### 第二条 授权

在遵守第三条、第四条的前提下，版权持有人授予您一项**全球范围、永久、非独占、免费、可再许可**的授权，允许您：

2.1 复制、运行、公开展示本作品；

2.2 修改本作品并创作衍生作品；

2.3 以源代码或二进制形式分发本作品及其衍生作品；

2.4 将本作品及其衍生作品用于**任何目的，包括商业目的**，无需支付费用、无需事先通知。

2.5 **专利授权**：版权持有人就其拥有的、被本作品必然侵犯的必要专利权利要求，授予您制造、使用、销售、许诺销售、进口本作品所需的非独占、全球、免费、不可撤销（除下述终止情形外）的许可。若您（或您的关联方）就本作品向版权持有人或任何贡献者提起专利诉讼，主张本作品构成专利侵权，则本许可证授予您的全部专利许可自起诉之日**立即终止**。

2.6 本许可证**不授予**任何商标、商号、服务标记、域名或官方标识的使用权；相关使用见第 3.3 条。

---

### 第三条 条件（光圈棱镜专属条款）

行使第二条授予的权利，以下条件**必须同时满足**。任一条不满足，第二条的授权对该行为不生效。

3.1 **版权声明不可移除。** 您不得删除、遮蔽、改写或以任何方式弱化本作品中的版权声明、作者署名、许可证声明及其链接。在源代码形式中，须保留每个文件头部原有的声明；在二进制或打包形式中，须在「关于」「许可证」「致谢」等可合理查阅的位置完整呈现本许可证全文或可访问链接。

3.2 **署名与修改声明。** 分发衍生作品时，您须：  
 (a) 在显著位置保留「AperturePrism（光圈棱镜）」署名及本作品来源链接；  
 (b) 明确标注该版本已被修改，说明**修改者身份、修改时间与修改内容摘要**；  
 (c) 不得以任何方式暗示该衍生作品由光圈棱镜官方发布、审核或背书。

3.3 **品牌与商标保留。** 官方标识不在本许可证授权范围内。您可以事实性地说明「本项目基于 AperturePrism 的 XX 项目」；但不得：  
 (a) 将官方标识用作您产品或服务的名称、图标、应用商店标题、域名或社交媒体账号；  
 (b) 使他人合理误认为您的版本是官方版本或获得官方认可；  
 (c) 注册与官方标识相同或近似的商标、域名、账号。  
 经版权持有人书面许可（<hello@aprism.top>）的除外。  

3.4 **网络服务标注来源。** 若您以本作品或其衍生作品对外提供可公开访问的网络服务（网站、API、SaaS、机器人等），须在该服务的首页、页脚或「关于/致谢」页面，以清晰可见的方式标注：
 「本项目基于 AperturePrism（光圈棱镜）项目：<https://www.aprism.top>」并附本许可证链接。  

3.5 **随附许可证。** 分发时须向接收者提供本许可证全文，并使其知悉本许可证条款。衍生作品可以整体采用其他许可证（包括更严格的商业许可证），但该整体许可证不得适用于本作品未修改的部分，亦不得削减接收者对未修改部分依本许可证已取得的权利，且衍生作品须继续满足第 3.1–3.4 条。

---

### 第四条 贡献

4.1 除非您明确书面另行声明，您以 Pull Request、Patch、Issue 附带代码等方式**有意提交**给本作品的内容，均视为按本许可证授权给版权持有人及所有接收者，无需附加条款。

4.2 您声明您对所提交内容享有必要权利，且提交内容不侵犯第三方权利。版权持有人无义务采纳任何贡献。

---

### 第五条 终止与恢复

5.1 您违反本许可证任一条款，本许可证授予您的全部权利**自动终止**，无需另行通知。但第 2.5 条授予的专利许可仅依该条自身规定的条件终止，不因本条而终止。

5.2 **补救期**：若您为首次违反，且在收到版权持有人书面通知后 **30 日内**彻底停止违反行为并完成补救（包括下架、补全声明），则本许可证自补救完成之日恢复效力。

5.3 版权持有人可另行以书面方式恢复您的授权，恢复不影响其就已发生违约行为追究责任的权利。

5.4 本许可证终止后，您已合法分发的副本的接收者，其依本许可证取得的授权不因此终止，前提是其自身持续合规。

---

### 第六条 免责声明

本作品按**「现状」**提供，不附带任何明示或默示的保证，包括但不限于对适销性、特定用途适用性、权利完整性、无瑕疵、无病毒及不侵犯第三方权利的保证。您自行承担使用本作品的全部风险，包括但不限于数据丢失、业务中断、设备损坏及合规风险。

### 第七条 责任限制

在适用法律允许的最大范围内，版权持有人及各位贡献者**不对**因本作品或本许可证引起的任何直接、间接、偶然、特殊、惩罚性、示范性损害或利润、数据、商誉损失承担责任，无论其基于合同、侵权、无过错责任或其他理论，亦不论是否已被告知该等损害的可能性。适用法律不允许完全排除的，本节责任以您为本作品实际支付的费用为限（若未付费，则为人民币 0 元）。

### 第八条 法律适用与争议解决

8.1 本许可证的效力、解释与履行适用**中华人民共和国法律**（不含冲突法规则）。

8.2 因本许可证产生的争议，双方应首先友好协商；协商不成，任何一方可向**被告住所地或者合同履行地有管辖权的人民法院**提起诉讼。

8.3 本许可证以中文版本为准；任何译文仅为方便阅读，与中文本文义冲突时以中文为准。

### 第九条 版本

9.1 版权持有人可不时发布本许可证的新版本。新版本不自动适用于已按 1.0 版发布的代码；若某项目声明「按 APL 及其后续版本授权」，则可选择适用任一后续版本。

9.2 本许可证不得被修改后仍以「光圈棱镜许可证」名义发布。如需定制条款，请另行联系版权持有人取得书面许可。

9.3 **可分割性。** 本许可证任一条款被认定为无效或不可执行的，不影响其余条款的效力；双方应以最接近该条款原意且合法有效的方式予以替代。

---

**使用本作品即表示您已阅读、理解并同意本许可证全部条款。**

如需商业合作、豁免特定条款或品牌授权，请联系：<hello@aprism.top>


---
---

## 其二 · APL-1.0-W 弱著佐权版

**AperturePrism License — Weak Copyleft Edition**  
版本 1.0 · 代号 `APL-1.0-W`  
SPDX 标识：`LicenseRef-AperturePrism-1.0-W`

版权所有 (c) 2025-2026 光圈棱镜 AperturePrism 团队及其贡献者  
<https://www.aprism.top> · <hello@aprism.top>

---

### 序言

棱镜只有在光穿过它之后才产生光谱。我们希望自己的代码被穿过、被改造、被继续使用，也相信**改造过的那一部分，应当沿着同一条光路继续传播**——这就是本版本的核心：文件级著佐权。

你可以在自己的任何项目里使用本作品，哪怕闭源、哪怕商用；但只要你修改了本作品的文件，那些文件（及其衍生文件）在分发时就必须继续以本许可证开源。这样，团队的基础设施不会因为分叉而失血，下游也不必担心被锁死。

---

### 第一条 定义

1.1 **「本许可证」** 指本部分《光圈棱镜许可证（弱著佐权版）》1.0 版全文。

1.2 **「本作品」** 指版权持有人以本许可证发布的软件、源代码、文档、设计资源及其他材料，包括其全部或部分内容。

1.3 **「版权持有人」** 指光圈棱镜 AperturePrism 团队及对本作品享有著作权的各位贡献者。

1.4 **「您」** 指行使本许可证授予之权利的自然人或法人，包括其雇员与受托方。

1.5 **「修改」** 指对本作品任何部分的增删、改写、重构、翻译、移植、反编译后重建，或以其他方式产生的、整体上非原样的新版本。

1.6 **「修改文件」** 指包含或派生自本作品源代码的任何文件，包括原文件被改动后的版本、原文件的翻译/移植版本，以及由原文件拆分或合并而来的文件。

1.7 **「较大作品」** 指由「修改文件」与不含本作品代码的其他文件组合形成的整体作品。

1.8 **「衍生作品」** 指基于本作品全部或实质性部分所形成的任何作品，包括修改版本与较大作品。

1.9 **「分发」** 指以任何方式向第三方提供本作品或其衍生作品的副本，包括但不限于发布、传输、上架应用商店、镜像、内网共享、随硬件交付，无论是否收费。

1.10 **「官方标识」** 指「AperturePrism」「光圈棱镜」「APrism」文字标识、可识别的光圈棱镜 Logo、图标、视觉识别元素，以及 `aprism.top` 及其子域名。

1.11 **「关联方」** 指直接或间接控制您、被您控制，或与您共同受第三方控制的任何实体；「控制」指持有过半数表决权、占据董事会多数席位，或通过协议、股权及其他安排实际决定其经营管理的权力。

---

### 第二条 授权

在遵守第三条、第四条的前提下，版权持有人授予您一项**全球范围、永久、非独占、免费、可再许可**的授权，允许您：

2.1 复制、运行、公开展示本作品；

2.2 修改本作品并创作衍生作品；

2.3 以源代码或二进制形式分发本作品及其衍生作品；

2.4 将本作品及其衍生作品用于**任何目的，包括商业目的**，无需支付费用、无需事先通知。

2.5 **较大作品的许可自由。** 您可以将本作品的「修改文件」与其他代码组合成「较大作品」，并**仅就您自己创作的部分**选择任意许可证（包括专有许可证），前提是「修改文件」本身仍按第 3.5 条以本许可证提供。

2.6 **专利授权**：版权持有人就其拥有的、被本作品必然侵犯的必要专利权利要求，授予您制造、使用、销售、许诺销售、进口本作品所需的非独占、全球、免费、不可撤销（除下述终止情形外）的许可。若您（或您的关联方）就本作品向版权持有人或任何贡献者提起专利诉讼，主张本作品构成专利侵权，则本许可证授予您的全部专利许可自起诉之日**立即终止**。

2.7 本许可证**不授予**任何商标、商号、服务标记、域名或官方标识的使用权；相关使用见第 3.3 条。

---

### 第三条 条件（光圈棱镜专属条款）

3.1 **版权声明不可移除。** 您不得删除、遮蔽、改写或以任何方式弱化本作品中的版权声明、作者署名、许可证声明及其链接。在源代码形式中，须保留每个文件头部原有的声明；在二进制或打包形式中，须在「关于」「许可证」「致谢」等可合理查阅的位置完整呈现本许可证全文或可访问链接。

3.2 **署名与修改声明。** 分发衍生作品时，您须：  
 (a) 在显著位置保留「AperturePrism（光圈棱镜）」署名及本作品来源链接；  
 (b) 明确标注该版本已被修改，说明**修改者身份、修改时间与修改内容摘要**；  
 (c) 不得以任何方式暗示该衍生作品由光圈棱镜官方发布、审核或背书。

3.3 **品牌与商标保留。** 官方标识不在本许可证授权范围内。您可以事实性地说明「本项目基于 AperturePrism 的 XX 项目」；但不得：  
 (a) 将官方标识用作您产品或服务的名称、图标、应用商店标题、域名或社交媒体账号；  
 (b) 使他人合理误认为您的版本是官方版本或获得官方认可；  
 (c) 注册与官方标识相同或近似的商标、域名、账号。  
 经版权持有人书面许可（<hello@aprism.top>）的除外。  

3.4 **网络服务标注来源。** 若您以本作品或其衍生作品对外提供可公开访问的网络服务（网站、API、SaaS、机器人等），须在该服务的首页、页脚或「关于/致谢」页面，以清晰可见的方式标注：
 「本项目基于 AperturePrism（光圈棱镜）项目：<https://www.aprism.top>」并附本许可证链接。  

3.5 **修改文件的著佐权义务。** 分发「修改文件」时，您必须：  
 (a) 以**本许可证同一版本**（或版权持有人日后发布的后续版本）提供其完整源代码；  
 (b) 向接收者提供本许可证全文，并不得对接收者行使本许可证权利附加任何额外限制；  
 (c) 不得将「修改文件」单独以专有许可证或更严格许可证再许可。  
 源代码形式交付即视为满足 (a)；以二进制形式交付时，须同时以合理方式（同一下载页、随附介质或书面承诺的公开仓库）提供对应源代码，且该源代码须与所交付二进制完全对应。  

3.6 **不得削减接收者权利。** 无论「较大作品」整体采用何种许可证，接收者对其中「修改文件」依本许可证取得的权利不得被削减或附加条件。

---

### 第四条 贡献

4.1 除非您明确书面另行声明，您以 Pull Request、Patch、Issue 附带代码等方式**有意提交**给本作品的内容，均视为按本许可证授权给版权持有人及所有接收者，无需附加条款。

4.2 您声明您对所提交内容享有必要权利，且提交内容不侵犯第三方权利。版权持有人无义务采纳任何贡献。

---

### 第五条 终止与恢复

5.1 您违反本许可证任一条款，本许可证授予您的全部权利**自动终止**，无需另行通知。但第 2.6 条授予的专利许可仅依该条自身规定的条件终止，不因本条而终止。

5.2 **补救期**：若您为首次违反，且在收到版权持有人书面通知后 **30 日内**彻底停止违反行为并完成补救（包括以本许可证公开修改文件、补全声明），则本许可证自补救完成之日恢复效力。

5.3 版权持有人可另行以书面方式恢复您的授权，恢复不影响其就已发生违约行为追究责任的权利。

5.4 本许可证终止后，您已合法分发的副本的接收者，其依本许可证取得的授权不因此终止，前提是其自身持续合规。

---

### 第六条 免责声明

本作品按**「现状」**提供，不附带任何明示或默示的保证，包括但不限于对适销性、特定用途适用性、权利完整性、无瑕疵、无病毒及不侵犯第三方权利的保证。您自行承担使用本作品的全部风险，包括但不限于数据丢失、业务中断、设备损坏及合规风险。

### 第七条 责任限制

在适用法律允许的最大范围内，版权持有人及各位贡献者**不对**因本作品或本许可证引起的任何直接、间接、偶然、特殊、惩罚性、示范性损害或利润、数据、商誉损失承担责任，无论其基于合同、侵权、无过错责任或其他理论，亦不论是否已被告知该等损害的可能性。适用法律不允许完全排除的，本节责任以您为本作品实际支付的费用为限（若未付费，则为人民币 0 元）。

### 第八条 法律适用与争议解决

8.1 本许可证的效力、解释与履行适用**中华人民共和国法律**（不含冲突法规则）。

8.2 因本许可证产生的争议，双方应首先友好协商；协商不成，任何一方可向**被告住所地或者合同履行地有管辖权的人民法院**提起诉讼。

8.3 本许可证以中文版本为准；任何译文仅为方便阅读，与中文本文义冲突时以中文为准。

### 第九条 版本

9.1 版权持有人可不时发布本许可证的新版本。新版本不自动适用于已按 1.0 版发布的代码；若某项目声明「按 APL 及其后续版本授权」，则可选择适用任一后续版本。

9.2 本许可证不得被修改后仍以「光圈棱镜许可证」名义发布。如需定制条款，请另行联系版权持有人取得书面许可。

9.3 **可分割性。** 本许可证任一条款被认定为无效或不可执行的，不影响其余条款的效力；双方应以最接近该条款原意且合法有效的方式予以替代。

---

**使用本作品即表示您已阅读、理解并同意本许可证全部条款。**

如需商业合作、豁免特定条款或品牌授权，请联系：<hello@aprism.top>


---
---

## 其三 · APL-1.0-S 源码可见版

**AperturePrism License — Source-Available Edition**  
版本 1.0 · 代号 `APL-1.0-S`  
SPDX 标识：`LicenseRef-AperturePrism-1.0-S`

版权所有 (c) 2025-2026 光圈棱镜 AperturePrism 团队及其贡献者  
<https://www.aprism.top> · <hello@aprism.top>

---

### 序言

光圈半开的时候，光能进来，但不会全部散出去。

这个版本适用于我们把源码摆在明面上、但**不希望它被直接改装成一门生意**的项目（面板、代理网关、API 服务这类）。你可以自由阅读、学习、修改、自己部署给自己用；但如果你要凭它对外提供商业产品或收费服务，请先来找我们谈一次。

我们并不反对商业化——我们只是希望在光被拿去卖之前，先知道自己折射到了哪里。

---

### 第一条 定义

1.1 **「本许可证」** 指本部分《光圈棱镜许可证（源码可见版）》1.0 版全文。

1.2 **「本作品」** 指版权持有人以本许可证发布的软件、源代码、文档、设计资源及其他材料，包括其全部或部分内容。

1.3 **「版权持有人」** 指光圈棱镜 AperturePrism 团队及对本作品享有著作权的各位贡献者。

1.4 **「您」** 指行使本许可证授予之权利的自然人或法人，包括其雇员与受托方。

1.5 **「修改」** 指对本作品任何部分的增删、改写、重构、翻译、移植、反编译后重建，或以其他方式产生的、整体上非原样的新版本。

1.6 **「衍生作品」** 指基于本作品全部或实质性部分所形成的任何作品，包括修改版本、将本作品与其他材料组合形成的整体作品，以及由本作品直接生成的产物。

1.7 **「商业目的」** 指以获取直接或间接经济收益为主要目的之一的使用，包括但不限于：对外销售本作品或其衍生作品；以本作品或其衍生作品的全部或主要功能为基础提供收费服务（含订阅、按量计费、一次性收费）；将其嵌入用于销售的硬件或商业产品；用于向客户交付的付费项目。**纯粹内部自用、教学、研究与个人非营利用途不属于商业目的**（内部自用的具体认定另见第 2.6 条）。「非商业目的」指不属于本条「商业目的」的任何使用。

1.8 **「商业授权」** 指版权持有人另行以书面形式授予的商业使用许可。

1.9 **「分发」** 指以任何方式向第三方提供本作品或其衍生作品的副本，包括但不限于发布、传输、上架应用商店、镜像、内网共享、随硬件交付，无论是否收费。

1.10 **「官方标识」** 指「AperturePrism」「光圈棱镜」「APrism」文字标识、可识别的光圈棱镜 Logo、图标、视觉识别元素，以及 `aprism.top` 及其子域名。

1.11 **「关联方」** 指直接或间接控制您、被您控制，或与您共同受第三方控制的任何实体；「控制」指持有过半数表决权、占据董事会多数席位，或通过协议、股权及其他安排实际决定其经营管理的权力。

---

### 第二条 授权

在遵守第三条、第四条的前提下，版权持有人授予您一项**全球范围、永久、非独占、免费、不可再许可**的授权，允许您：

2.1 复制、运行本作品，供**非商业目的**使用；

2.2 修改本作品并创作衍生作品，供**非商业目的**使用；

2.3 分发本作品及其衍生作品，前提是分发本身不服务于商业目的，且完全遵守第三条；

2.4 在非商业范围内公开展示、教学演示、技术交流与开源贡献。

2.5 **商业使用须取得商业授权。** 未取得商业授权，您不得将本作品或其衍生作品用于任何商业目的，包括第 1.7 条列举的全部情形。商业授权申请：<hello@aprism.top>。

2.6 **本项目内部使用例外。** 若您所在组织将本作品或其衍生作品用于**自身经营活动所必需**的内部系统（例如自建内网穿透、内部运维面板、内部 API 网关），且不向第三方提供以其为主要功能的服务，亦不对外分发，则视为非商业目的，无需商业授权。此例外的适用存在疑问时，请先联系版权持有人确认。

2.7 **专利授权**：版权持有人就其拥有的、被本作品必然侵犯的必要专利权利要求，授予您制造、使用、销售、许诺销售、进口本作品所需的非独占、全球、免费、不可撤销（除下述终止情形外）的许可，**限于本许可证允许的使用范围**。若您（或您的关联方）就本作品向版权持有人或任何贡献者提起专利诉讼，主张本作品构成专利侵权，则本许可证授予您的全部专利许可自起诉之日**立即终止**。

2.8 本许可证**不授予**任何商标、商号、服务标记、域名或官方标识的使用权；相关使用见第 3.3 条。

---

### 第三条 条件（光圈棱镜专属条款）

3.1 **版权声明不可移除。** 您不得删除、遮蔽、改写或以任何方式弱化本作品中的版权声明、作者署名、许可证声明及其链接。在源代码形式中，须保留每个文件头部原有的声明；在二进制或打包形式中，须在「关于」「许可证」「致谢」等可合理查阅的位置完整呈现本许可证全文或可访问链接。

3.2 **署名与修改声明。** 分发衍生作品时，您须：  
 (a) 在显著位置保留「AperturePrism（光圈棱镜）」署名及本作品来源链接；  
 (b) 明确标注该版本已被修改，说明**修改者身份、修改时间与修改内容摘要**；  
 (c) 不得以任何方式暗示该衍生作品由光圈棱镜官方发布、审核或背书。

3.3 **品牌与商标保留。** 官方标识不在本许可证授权范围内。您可以事实性地说明「本项目基于 AperturePrism 的 XX 项目」；但不得：  
 (a) 将官方标识用作您产品或服务的名称、图标、应用商店标题、域名或社交媒体账号；  
 (b) 使他人合理误认为您的版本是官方版本或获得官方认可；  
 (c) 注册与官方标识相同或近似的商标、域名、账号。  
 经版权持有人书面许可（<hello@aprism.top>）的除外。  

3.4 **网络服务标注来源。** 若您以本作品或其衍生作品对外提供可公开访问的网络服务（网站、API、SaaS、机器人等），无论是否收费，均须在该服务的首页、页脚或「关于/致谢」页面，以清晰可见的方式标注：
 「本项目基于 AperturePrism（光圈棱镜）项目：<https://www.aprism.top>」并附本许可证链接。  

3.5 **随附许可证。** 分发时须向接收者提供本许可证全文，并使其知悉本许可证条款。衍生作品不得改用其他许可证，亦不得对本许可证施加额外限制。**以二进制形式分发时，须同时以合理方式提供与之对应的完整源代码**（同一下载页、随附介质或公开可访问的仓库）。

3.6 **不得规避。** 您不得通过拆分、包装、二次抽象、托管中间层或变更部署形态等方式，实质上规避第 2.5 条对商业使用的限制。

---

### 第四条 贡献

4.1 除非您明确书面另行声明，您以 Pull Request、Patch、Issue 附带代码等方式**有意提交**给本作品的内容，均视为按本许可证授权给版权持有人及所有接收者，无需附加条款。

4.2 您声明您对所提交内容享有必要权利，且提交内容不侵犯第三方权利。版权持有人无义务采纳任何贡献。

---

### 第五条 终止与恢复

5.1 您违反本许可证任一条款，本许可证授予您的全部权利**自动终止**，无需另行通知。但第 2.7 条授予的专利许可仅依该条自身规定的条件终止，不因本条而终止。

5.2 **补救期**：若您为首次违反，且在收到版权持有人书面通知后 **30 日内**彻底停止违反行为并完成补救（包括下线商业服务、补全声明、取得商业授权），则本许可证自补救完成之日恢复效力；**但对于未经授权已发生的商业使用，版权持有人保留追究相应费用的权利。**

5.3 版权持有人可另行以书面方式恢复您的授权，恢复不影响其就已发生违约行为追究责任的权利。

5.4 本许可证终止后，您已合法分发的副本的接收者，其依本许可证取得的授权不因此终止，前提是其自身持续合规。

---

### 第六条 免责声明

本作品按**「现状」**提供，不附带任何明示或默示的保证，包括但不限于对适销性、特定用途适用性、权利完整性、无瑕疵、无病毒及不侵犯第三方权利的保证。您自行承担使用本作品的全部风险，包括但不限于数据丢失、业务中断、设备损坏及合规风险。

### 第七条 责任限制

在适用法律允许的最大范围内，版权持有人及各位贡献者**不对**因本作品或本许可证引起的任何直接、间接、偶然、特殊、惩罚性、示范性损害或利润、数据、商誉损失承担责任，无论其基于合同、侵权、无过错责任或其他理论，亦不论是否已被告知该等损害的可能性。适用法律不允许完全排除的，本节责任以您为本作品实际支付的费用为限（若未付费，则为人民币 0 元）。

### 第八条 法律适用与争议解决

8.1 本许可证的效力、解释与履行适用**中华人民共和国法律**（不含冲突法规则）。

8.2 因本许可证产生的争议，双方应首先友好协商；协商不成，任何一方可向**被告住所地或者合同履行地有管辖权的人民法院**提起诉讼。

8.3 本许可证以中文版本为准；任何译文仅为方便阅读，与中文本文义冲突时以中文为准。

### 第九条 版本

9.1 版权持有人可不时发布本许可证的新版本。新版本不自动适用于已按 1.0 版发布的代码。

9.2 版权持有人保留随时将本作品后续版本改用其他许可证的权利；已发布的版本不受影响。

9.3 本许可证不得被修改后仍以「光圈棱镜许可证」名义发布。如需定制条款，请另行联系版权持有人取得书面许可。

9.4 **可分割性。** 本许可证任一条款被认定为无效或不可执行的，不影响其余条款的效力；双方应以最接近该条款原意且合法有效的方式予以替代。

---

**使用本作品即表示您已阅读、理解并同意本许可证全部条款。**

商业授权、条款豁免与品牌授权请联系：<hello@aprism.top>


---
---

## 其四 · APL-1.0-N 非商业版

**AperturePrism License — Non-Commercial Edition**  
版本 1.0 · 代号 `APL-1.0-N`  
SPDX 标识：`LicenseRef-AperturePrism-1.0-N`

版权所有 (c) 2025-2026 光圈棱镜 AperturePrism 团队及其贡献者  
<https://www.aprism.top> · <hello@aprism.top>

---

### 序言

把光圈收到最小，光只剩下一束，但那一束足够看清东西。

这个版本用于我们**更愿意被阅读、被学习、被引用，而不是被拿去再分发**的作品：设计源码、实验性仓库、教学示例，以及纯粹用来展示我们怎么做事的东西。你可以读它、跑它、改着装在自己机器上，也可以在课堂上讲它；但请不要把它打包成你的产品，也不要拿它去赚钱。

想商用？来找我们，多半有得谈。

---

### 第一条 定义

1.1 **「本许可证」** 指本部分《光圈棱镜许可证（非商业版）》1.0 版全文。

1.2 **「本作品」** 指版权持有人以本许可证发布的软件、源代码、文档、设计资源及其他材料，包括其全部或部分内容。

1.3 **「版权持有人」** 指光圈棱镜 AperturePrism 团队及对本作品享有著作权的各位贡献者。

1.4 **「您」** 指行使本许可证授予之权利的自然人或法人，包括其雇员与受托方。

1.5 **「修改」** 指对本作品任何部分的增删、改写、重构、翻译、移植、反编译后重建，或以其他方式产生的、整体上非原样的新版本。

1.6 **「衍生作品」** 指基于本作品全部或实质性部分所形成的任何作品。

1.7 **「非商业目的」** 指不以获取直接或间接经济收益为目的的使用，包括个人学习、学术研究、教学、技术评测、安全研究、个人非公开项目，以及为向本作品提交贡献而进行的修改。

1.8 **「商业目的」** 指任何以获取直接或间接经济收益为目的之一的使用，包括但不限于：对外销售；提供收费服务；嵌入用于销售的硬件或商业产品；用于向客户交付的付费项目；用于企业内部经营性生产环境以降低采购成本。**是否直接收费不影响认定，关键在于是否服务于营利性经营。**

1.9 **「分发」** 指以任何方式向第三方提供本作品或其衍生作品的副本，包括但不限于发布、传输、上架应用商店、镜像、内网共享、随硬件交付，无论是否收费。

1.10 **「官方标识」** 指「AperturePrism」「光圈棱镜」「APrism」文字标识、可识别的光圈棱镜 Logo、图标、视觉识别元素，以及 `aprism.top` 及其子域名。

1.11 **「关联方」** 指直接或间接控制您、被您控制，或与您共同受第三方控制的任何实体；「控制」指持有过半数表决权、占据董事会多数席位，或通过协议、股权及其他安排实际决定其经营管理的权力。

---

### 第二条 授权

在遵守第三条、第四条的前提下，版权持有人授予您一项**全球范围、永久、非独占、免费、不可再许可、不可转让**的授权，允许您：

2.1 复制本作品，供**非商业目的**使用；

2.2 运行本作品，供**非商业目的**使用；

2.3 修改本作品并创作衍生作品，**但仅限于您自身非商业目的使用，不得对外分发**；

2.4 为教学、学术研究、技术评测、安全研究之目的展示本作品或其片段，并合理引用其代码片段（须附署名与来源）。

2.5 **本版本不授予分发权。** 未经版权持有人书面许可，您不得以任何形式向第三方分发本作品、其修改版本或衍生作品的原样或改写副本，无论是否收费。若您是开源项目的贡献者并希望复用本作品的部分内容，请先联系 <hello@aprism.top>。

2.6 **本版本不授予商业使用权。** 任何商业目的使用均需事先取得版权持有人的书面商业授权。

2.7 **专利授权**：版权持有人就其拥有的、被本作品必然侵犯的必要专利权利要求，授予您制造、使用本作品所需的非独占、全球、免费、不可撤销（除下述终止情形外）的许可，**严格限于本许可证允许的非商业使用范围**。若您（或您的关联方）就本作品向版权持有人或任何贡献者提起专利诉讼，主张本作品构成专利侵权，则本许可证授予您的全部专利许可自起诉之日**立即终止**。

2.8 本许可证**不授予**任何商标、商号、服务标记、域名或官方标识的使用权；相关使用见第 3.3 条。

---

### 第三条 条件（光圈棱镜专属条款）

3.1 **版权声明不可移除。** 您不得删除、遮蔽、改写或以任何方式弱化本作品中的版权声明、作者署名、许可证声明及其链接。在源代码形式中，须保留每个文件头部原有的声明。

3.2 **署名与修改声明。** 在您向他人展示、引用或说明本作品或您的修改版本时（包括演示、报告、论文、博客、演讲），须：  
 (a) 在显著位置标注「AperturePrism（光圈棱镜）」署名及本作品来源链接；  
 (b) 明确标注该版本已被修改，说明**修改者身份、修改时间与修改内容摘要**；  
 (c) 不得以任何方式暗示您的修改版本由光圈棱镜官方发布、审核或背书。

3.3 **品牌与商标保留。** 官方标识不在本许可证授权范围内。您可以事实性地说明「本项目基于／参考了 AperturePrism 的 XX 项目」；但不得：  
 (a) 将官方标识用作您的项目、作品、账号或服务的名称、图标、标识；  
 (b) 使他人合理误认为您的版本是官方版本或获得官方认可；  
 (c) 注册与官方标识相同或近似的商标、域名、账号。  
 经版权持有人书面许可（<hello@aprism.top>）的除外。  

3.4 **网络服务标注来源。** 若您以本作品搭建服务于公众的网络演示（如公开 Demo、在线评测环境），须在该页面显著标注「本项目基于 AperturePrism（光圈棱镜）项目：<https://www.aprism.top>」并附本许可证链接；该演示不得附带任何收费、捐赠入口或广告。

3.5 **不得绕过。** 您不得通过拆分、包装、二次抽象、外包、代持或变更部署形态等方式，实质上规避第 2.5、2.6 条对分发与商业使用的限制。

---

### 第四条 贡献

4.1 除非您明确书面另行声明，您以 Pull Request、Patch、Issue 附带代码等方式**有意提交**给本作品的内容，均视为按本许可证授权给版权持有人，并允许版权持有人以任何许可证（包括商业许可证）再许可。**这是本版本与 P/W/S 三版的显著差别，提交前请确认您接受。**

4.2 您声明您对所提交内容享有必要权利，且提交内容不侵犯第三方权利。版权持有人无义务采纳任何贡献。

---

### 第五条 终止与恢复

5.1 您违反本许可证任一条款，本许可证授予您的全部权利**自动终止**，无需另行通知。但第 2.7 条授予的专利许可仅依该条自身规定的条件终止，不因本条而终止。

5.2 **补救期**：若您为首次违反，且在收到版权持有人书面通知后 **30 日内**彻底停止违反行为并完成补救（包括删除违规分发的副本、下线相关服务、补全声明、取得书面许可），则本许可证自补救完成之日恢复效力；**但对于未经授权已发生的分发或商业使用，版权持有人保留追究责任的权利。**

5.3 版权持有人可另行以书面方式恢复您的授权，恢复不影响其就已发生违约行为追究责任的权利。

5.4 本版本不授予分发权，故不产生「下游接收者继续有效」的效果。经版权持有人书面许可分发的情形，以该书面许可内容为准。

---

### 第六条 免责声明

本作品按**「现状」**提供，不附带任何明示或默示的保证，包括但不限于对适销性、特定用途适用性、权利完整性、无瑕疵、无病毒及不侵犯第三方权利的保证。您自行承担使用本作品的全部风险，包括但不限于数据丢失、业务中断、设备损坏及合规风险。

### 第七条 责任限制

在适用法律允许的最大范围内，版权持有人及各位贡献者**不对**因本作品或本许可证引起的任何直接、间接、偶然、特殊、惩罚性、示范性损害或利润、数据、商誉损失承担责任，无论其基于合同、侵权、无过错责任或其他理论，亦不论是否已被告知该等损害的可能性。适用法律不允许完全排除的，本节责任以您为本作品实际支付的费用为限（若未付费，则为人民币 0 元）。

### 第八条 法律适用与争议解决

8.1 本许可证的效力、解释与履行适用**中华人民共和国法律**（不含冲突法规则）。

8.2 因本许可证产生的争议，双方应首先友好协商；协商不成，任何一方可向**被告住所地或者合同履行地有管辖权的人民法院**提起诉讼。

8.3 本许可证以中文版本为准；任何译文仅为方便阅读，与中文本文义冲突时以中文为准。

### 第九条 版本

9.1 版权持有人可不时发布本许可证的新版本。新版本不自动适用于已按 1.0 版发布的代码。

9.2 版权持有人保留随时将本作品后续版本改用其他许可证的权利；已发布的版本不受影响。

9.3 本许可证不得被修改后仍以「光圈棱镜许可证」名义发布。如需定制条款，请另行联系版权持有人取得书面许可。

9.4 **可分割性。** 本许可证任一条款被认定为无效或不可执行的，不影响其余条款的效力；双方应以最接近该条款原意且合法有效的方式予以替代。

---

**使用本作品即表示您已阅读、理解并同意本许可证全部条款。**

引用许可、商业授权与品牌授权请联系：<hello@aprism.top>


---
---

# Part II · English Reference Translation

> Courtesy translation for reference only. **The Chinese text in Part I is controlling**;
> where a translation conflicts with the Chinese text, the Chinese text prevails (Article 8.3).


---

## Part One · APL-1.0-P Permissive Edition

**光圈棱镜许可证（宽松版）**  
Version 1.0 · Codename `APL-1.0-P`  
SPDX identifier: `LicenseRef-AperturePrism-1.0-P`

Copyright (c) 2025-2026 the AperturePrism team and its contributors  
<https://www.aprism.top> · <hello@aprism.top>

> **Language notice.** This English text is a courtesy translation of the Chinese original for reference only. In case of any discrepancy or conflict in meaning, **the Chinese text prevails** (see Article 8.3).

---

### Preamble

AperturePrism is an independent team of designers and engineers. We think of code as light: **light only truly illuminates something once it is refracted, reused, and passed on.** This edition therefore opens the aperture as wide as it goes — you are free to take, modify, distribute, and even sell services built on this Work, provided that those who come after can always see where the light came from.

This License is a **conditional grant of rights**, not a relinquishment of copyright. Exercising any right granted here constitutes full acceptance of all of its terms.

---

### Article 1 — Definitions

1.1 **"This License"** means the full text of version 1.0 of the AperturePrism License — Permissive Edition.

1.2 **"The Work"** means the software, source code, documentation, design assets, and other materials released by the Copyright Holder under this License, in whole or in part.

1.3 **"Copyright Holder"** means the AperturePrism team and each contributor holding copyright in the Work.

1.4 **"You"** means the natural or legal person exercising rights granted by this License, including its employees and contractors.

1.5 **"Modify"** means to add to, delete from, rewrite, refactor, translate, port, reconstruct by decompilation, or otherwise produce a new version of any part of the Work that is not identical as a whole to the original.

1.6 **"Derivative Work"** means any work formed on the basis of all or a substantial part of the Work, including modified versions, combined works into which the Work is incorporated with other materials, and outputs generated directly from the Work.

1.7 **"Distribute"** means to make copies of the Work or a Derivative Work available to any third party in any manner, including publication, transmission, app-store listing, mirroring, internal network sharing, and delivery together with hardware, whether or not for a fee.

1.8 **"Official Marks"** means the "AperturePrism", "光圈棱镜", and "APrism" word marks, the recognizable AperturePrism logo, icons, and visual identity elements, and `aprism.top` together with its subdomains.

1.9 **"Affiliate"** means any entity that directly or indirectly controls You, is controlled by You, or is under common control with You; "control" means the power to direct the management and policies of an entity, whether through ownership of a majority of voting securities, a majority of board seats, or otherwise by contract, equity, or other arrangement.

---

### Article 2 — Grant of Rights

Subject to Articles 3 and 4, the Copyright Holder grants You a **worldwide, perpetual, non-exclusive, royalty-free, sublicensable** license to:

2.1 copy, run, and publicly display the Work;

2.2 Modify the Work and create Derivative Works;

2.3 Distribute the Work and Derivative Works in source or binary form;

2.4 use the Work and Derivative Works for **any purpose, including commercial purposes**, with no fee and no prior notice required.

2.5 **Patent grant.** The Copyright Holder grants You a non-exclusive, worldwide, royalty-free license, irrevocable except as stated below, under those patent claims owned by the Copyright Holder that are necessarily infringed by the Work, to make, use, sell, offer for sale, and import the Work. If You (or an affiliate of Yours) bring a patent action against the Copyright Holder or any contributor alleging that the Work infringes a patent, all patent licenses granted to You under this License **terminate immediately** as of the date the action is filed.

2.6 This License grants **no** right to any trademark, trade name, service mark, domain name, or Official Mark; see Section 3.3.

---

### Article 3 — Conditions (AperturePrism-Specific Terms)

The following conditions **must all** be satisfied in order to exercise the rights granted by Article 2. If any condition is not met, the grant in Article 2 does not take effect as to that act.

3.1 **Copyright notices may not be removed.** You may not delete, obscure, alter, or in any way weaken the copyright notices, author attributions, and license notices and links contained in the Work. In source form, retain the notices originally present in each file header; in binary or packaged form, present this License in full, or a link to it, in a reasonably accessible location such as an "About", "Licenses", or "Credits" screen.

3.2 **Attribution and modification notice.** When Distributing a Derivative Work, You must:  
 (a) retain, in a prominent place, the attribution "AperturePrism (光圈棱镜)" and a link to the origin of the Work;  
 (b) state clearly that the version has been modified, identifying **who modified it, when, and a summary of what was changed**;  
 (c) in no way suggest that the Derivative Work is published, reviewed, or endorsed by AperturePrism.

3.3 **Reservation of brand and trademarks.** The Official Marks are not licensed under this License. You may factually state that "this project is based on project XX by AperturePrism"; however, You may not:  
 (a) use the Official Marks as the name, icon, app-store title, domain name, or social media handle of Your product or service;  
 (b) cause others reasonably to believe that Your version is an official version or is officially endorsed;  
 (c) register trademarks, domain names, or accounts identical or confusingly similar to the Official Marks.  
 Except with the prior written permission of the Copyright Holder (<hello@aprism.top>).  

3.4 **Attribution for network services.** If You use the Work or a Derivative Work to provide a publicly accessible network service (website, API, SaaS, bot, etc.), You must display, clearly and visibly, on the service's home page, footer, or "About"/"Credits" page: "This project is based on a project by AperturePrism (光圈棱镜): <https://www.aprism.top>", together with a link to this License.

3.5 **Accompanying license.** When Distributing, You must provide recipients with the full text of this License and make them aware of its terms. A Derivative Work may as a whole be licensed under other terms (including more restrictive commercial terms), but those terms **may not be applied to** the unmodified portions of the Work, and **may not diminish** the rights recipients already hold under this License in those portions; the Derivative Work must continue to satisfy Sections 3.1–3.4.

---

### Article 4 — Contributions

4.1 Unless You explicitly state otherwise in writing, any content You **intentionally submit** to the Work — via pull requests, patches, or code included in issues — is licensed under this License to the Copyright Holder and to all recipients, with no additional terms.

4.2 You represent that You hold the necessary rights in what You submit and that Your submission does not infringe the rights of any third party. The Copyright Holder is under no obligation to accept any contribution.

---

### Article 5 — Termination and Reinstatement

5.1 If You breach any term of this License, all rights granted to You under this License **terminate automatically**, without further notice. **However, the patent license granted under Section 2.5 terminates only on the grounds set out in that Section, and not under this Section.**

5.2 **Cure period.** If this is Your first breach and You fully cease the breaching conduct and complete remediation (including takedown and completing any missing notices) **within 30 days** of receiving written notice from the Copyright Holder, this License is reinstated as of the date remediation is completed.

5.3 The Copyright Holder may separately reinstate Your rights in writing; reinstatement does not waive its right to pursue liability for breaches that already occurred.

5.4 If this License terminates, the rights of recipients of copies You lawfully Distributed do not terminate, provided those recipients remain compliant with this License themselves.

---

### Article 6 — Disclaimer of Warranty

The Work is provided **"AS IS"**, without warranty of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, title, absence of defects or viruses, and non-infringement of third-party rights. You bear the entire risk of using the Work, including but not limited to data loss, business interruption, equipment damage, and compliance risk.

### Article 7 — Limitation of Liability

To the maximum extent permitted by applicable law, the Copyright Holder and each contributor are **not liable** for any direct, indirect, incidental, special, exemplary, or punitive damages, or for loss of profits, data, or goodwill, arising from the Work or this License, whether based in contract, tort, strict liability, or any other theory, and whether or not advised of the possibility of such damages. Where applicable law does not permit a full exclusion, liability under this Article is limited to the amount You actually paid for the Work (and if nothing was paid, to CNY 0).

### Article 8 — Governing Law and Dispute Resolution

8.1 The validity, interpretation, and performance of this License are governed by the laws of the **People's Republic of China** (excluding conflict-of-law rules).

8.2 Disputes arising from this License shall first be resolved through good-faith negotiation; failing that, either party may bring an action before the **competent people's court at the defendant's domicile or at the place of performance**.

8.3 **The Chinese text of this License is controlling.** Any translation is provided for convenience only; where a translation conflicts with the Chinese text, the Chinese text prevails.

### Article 9 — Versions

9.1 The Copyright Holder may issue new versions of this License from time to time. A new version does not automatically apply to code already released under version 1.0; if a project states that it is licensed "under the APL and any later version", any later version may be selected.

9.2 This License may not be modified and then published under the name "AperturePrism License". For custom terms, contact the Copyright Holder for written permission.

9.3 **Severability.** If any provision of this License is held invalid or unenforceable, the remaining provisions remain in full force, and the invalid or unenforceable provision shall be replaced by a valid provision that most closely reflects its original intent.

---

**Using the Work signifies that You have read, understood, and agreed to all terms of this License.**

For commercial partnerships, waivers of specific terms, or brand licensing, contact: <hello@aprism.top>


---

## Part Two · APL-1.0-W Weak Copyleft Edition

**光圈棱镜许可证（弱著佐权版）**  
Version 1.0 · Codename `APL-1.0-W`  
SPDX identifier: `LicenseRef-AperturePrism-1.0-W`

Copyright (c) 2025-2026 the AperturePrism team and its contributors  
<https://www.aprism.top> · <hello@aprism.top>

> **Language notice.** This English text is a courtesy translation of the Chinese original for reference only. In case of any discrepancy or conflict in meaning, **the Chinese text prevails** (see Article 8.3).

---

### Preamble

A prism only produces a spectrum once light passes through it. We want our code to be passed through, reworked, and used further — and we believe that **the parts that were reworked should keep travelling along the same optical path**. That is the core of this edition: file-level copyleft.

You may use the Work in any project of Yours, including closed-source and commercial ones; but if You modify files of the Work, those files (and files derived from them) must remain open source under this License when Distributed. This keeps the team's infrastructure from bleeding out through forks, while downstream users are never locked in.

---

### Article 1 — Definitions

1.1 **"This License"** means the full text of version 1.0 of the AperturePrism License — Weak Copyleft Edition.

1.2 **"The Work"** means the software, source code, documentation, design assets, and other materials released by the Copyright Holder under this License, in whole or in part.

1.3 **"Copyright Holder"** means the AperturePrism team and each contributor holding copyright in the Work.

1.4 **"You"** means the natural or legal person exercising rights granted by this License, including its employees and contractors.

1.5 **"Modify"** means to add to, delete from, rewrite, refactor, translate, port, reconstruct by decompilation, or otherwise produce a new version of any part of the Work that is not identical as a whole to the original.

1.6 **"Modified File"** means any file that contains or is derived from source code of the Work, including altered versions of original files, translated or ported versions of original files, and files split from or merged out of original files.

1.7 **"Larger Work"** means a combined work formed from Modified Files together with other files that contain no code from the Work.

1.8 **"Derivative Work"** means any work formed on the basis of all or a substantial part of the Work, including modified versions and Larger Works.

1.9 **"Distribute"** means to make copies of the Work or a Derivative Work available to any third party in any manner, including publication, transmission, app-store listing, mirroring, internal network sharing, and delivery together with hardware, whether or not for a fee.

1.10 **"Official Marks"** means the "AperturePrism", "光圈棱镜", and "APrism" word marks, the recognizable AperturePrism logo, icons, and visual identity elements, and `aprism.top` together with its subdomains.

1.11 **"Affiliate"** means any entity that directly or indirectly controls You, is controlled by You, or is under common control with You; "control" means the power to direct the management and policies of an entity, whether through ownership of a majority of voting securities, a majority of board seats, or otherwise by contract, equity, or other arrangement.

---

### Article 2 — Grant of Rights

Subject to Articles 3 and 4, the Copyright Holder grants You a **worldwide, perpetual, non-exclusive, royalty-free, sublicensable** license to:

2.1 copy, run, and publicly display the Work;

2.2 Modify the Work and create Derivative Works;

2.3 Distribute the Work and Derivative Works in source or binary form;

2.4 use the Work and Derivative Works for **any purpose, including commercial purposes**, with no fee and no prior notice required.

2.5 **Licensing freedom for Larger Works.** You may combine Modified Files with other code into a Larger Work and choose any license — including a proprietary one — **for the parts You authored**, provided the Modified Files themselves continue to be made available under this License pursuant to Section 3.5.

2.6 **Patent grant.** The Copyright Holder grants You a non-exclusive, worldwide, royalty-free license, irrevocable except as stated below, under those patent claims owned by the Copyright Holder that are necessarily infringed by the Work, to make, use, sell, offer for sale, and import the Work. If You (or an affiliate of Yours) bring a patent action against the Copyright Holder or any contributor alleging that the Work infringes a patent, all patent licenses granted to You under this License **terminate immediately** as of the date the action is filed.

2.7 This License grants **no** right to any trademark, trade name, service mark, domain name, or Official Mark; see Section 3.3.

---

### Article 3 — Conditions (AperturePrism-Specific Terms)

3.1 **Copyright notices may not be removed.** You may not delete, obscure, alter, or in any way weaken the copyright notices, author attributions, and license notices and links contained in the Work. In source form, retain the notices originally present in each file header; in binary or packaged form, present this License in full, or a link to it, in a reasonably accessible location such as an "About", "Licenses", or "Credits" screen.

3.2 **Attribution and modification notice.** When Distributing a Derivative Work, You must:  
 (a) retain, in a prominent place, the attribution "AperturePrism (光圈棱镜)" and a link to the origin of the Work;  
 (b) state clearly that the version has been modified, identifying **who modified it, when, and a summary of what was changed**;  
 (c) in no way suggest that the Derivative Work is published, reviewed, or endorsed by AperturePrism.

3.3 **Reservation of brand and trademarks.** The Official Marks are not licensed under this License. You may factually state that "this project is based on project XX by AperturePrism"; however, You may not:  
 (a) use the Official Marks as the name, icon, app-store title, domain name, or social media handle of Your product or service;  
 (b) cause others reasonably to believe that Your version is an official version or is officially endorsed;  
 (c) register trademarks, domain names, or accounts identical or confusingly similar to the Official Marks.  
 Except with the prior written permission of the Copyright Holder (<hello@aprism.top>).  

3.4 **Attribution for network services.** If You use the Work or a Derivative Work to provide a publicly accessible network service (website, API, SaaS, bot, etc.), You must display, clearly and visibly, on the service's home page, footer, or "About"/"Credits" page: "This project is based on a project by AperturePrism (光圈棱镜): <https://www.aprism.top>", together with a link to this License.

3.5 **Copyleft obligation for Modified Files.** When Distributing Modified Files, You must:  
 (a) make their complete source code available under **the same version of this License** (or a later version issued by the Copyright Holder);  
 (b) provide recipients with the full text of this License, and impose no additional restrictions on recipients' exercise of the rights granted by it;  
 (c) not sublicense Modified Files, on their own, under a proprietary or more restrictive license.  
 Delivering in source form satisfies (a); when delivering in binary form, You must also make the corresponding source code available by reasonable means (the same download page, accompanying media, or a publicly available repository committed to in writing), and that source code must correspond exactly to the binary delivered.  

3.6 **No diminution of recipient rights.** Whichever license a Larger Work as a whole uses, recipients' rights under this License in the Modified Files it contains may not be diminished or made conditional.

---

### Article 4 — Contributions

4.1 Unless You explicitly state otherwise in writing, any content You **intentionally submit** to the Work — via pull requests, patches, or code included in issues — is licensed under this License to the Copyright Holder and to all recipients, with no additional terms.

4.2 You represent that You hold the necessary rights in what You submit and that Your submission does not infringe the rights of any third party. The Copyright Holder is under no obligation to accept any contribution.

---

### Article 5 — Termination and Reinstatement

5.1 If You breach any term of this License, all rights granted to You under this License **terminate automatically**, without further notice. **However, the patent license granted under Section 2.6 terminates only on the grounds set out in that Section, and not under this Section.**

5.2 **Cure period.** If this is Your first breach and You fully cease the breaching conduct and complete remediation (including releasing Modified Files under this License and completing notices) **within 30 days** of receiving written notice from the Copyright Holder, this License is reinstated as of the date remediation is completed.

5.3 The Copyright Holder may separately reinstate Your rights in writing; reinstatement does not waive its right to pursue liability for breaches that already occurred.

5.4 If this License terminates, the rights of recipients of copies You lawfully Distributed do not terminate, provided those recipients remain compliant with this License themselves.

---

### Article 6 — Disclaimer of Warranty

The Work is provided **"AS IS"**, without warranty of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, title, absence of defects or viruses, and non-infringement of third-party rights. You bear the entire risk of using the Work, including but not limited to data loss, business interruption, equipment damage, and compliance risk.

### Article 7 — Limitation of Liability

To the maximum extent permitted by applicable law, the Copyright Holder and each contributor are **not liable** for any direct, indirect, incidental, special, exemplary, or punitive damages, or for loss of profits, data, or goodwill, arising from the Work or this License, whether based in contract, tort, strict liability, or any other theory, and whether or not advised of the possibility of such damages. Where applicable law does not permit a full exclusion, liability under this Article is limited to the amount You actually paid for the Work (and if nothing was paid, to CNY 0).

### Article 8 — Governing Law and Dispute Resolution

8.1 The validity, interpretation, and performance of this License are governed by the laws of the **People's Republic of China** (excluding conflict-of-law rules).

8.2 Disputes arising from this License shall first be resolved through good-faith negotiation; failing that, either party may bring an action before the **competent people's court at the defendant's domicile or at the place of performance**.

8.3 **The Chinese text of this License is controlling.** Any translation is provided for convenience only; where a translation conflicts with the Chinese text, the Chinese text prevails.

### Article 9 — Versions

9.1 The Copyright Holder may issue new versions of this License from time to time. A new version does not automatically apply to code already released under version 1.0; if a project states that it is licensed "under the APL and any later version", any later version may be selected.

9.2 This License may not be modified and then published under the name "AperturePrism License". For custom terms, contact the Copyright Holder for written permission.

9.3 **Severability.** If any provision of this License is held invalid or unenforceable, the remaining provisions remain in full force, and the invalid or unenforceable provision shall be replaced by a valid provision that most closely reflects its original intent.

---

**Using the Work signifies that You have read, understood, and agreed to all terms of this License.**

For commercial partnerships, waivers of specific terms, or brand licensing, contact: <hello@aprism.top>


---

## Part Three · APL-1.0-S Source-Available Edition

**光圈棱镜许可证（源码可见版）**  
Version 1.0 · Codename `APL-1.0-S`  
SPDX identifier: `LicenseRef-AperturePrism-1.0-S`

Copyright (c) 2025-2026 the AperturePrism team and its contributors  
<https://www.aprism.top> · <hello@aprism.top>

> **Language notice.** This English text is a courtesy translation of the Chinese original for reference only. In case of any discrepancy or conflict in meaning, **the Chinese text prevails** (see Article 8.3).

---

### Preamble

With the aperture half-open, light gets in, but not all of it escapes.

This edition is for projects where we put the source out in the open yet **do not want it to be converted straight into a business** — panels, proxy gateways, API services and the like. You are free to read, study, modify, and deploy it for your own use; but if you want to build a commercial product or a paid service on top of it, come and talk to us first.

We are not against commercialisation — we simply want to know where the light lands before it is sold.

---

### Article 1 — Definitions

1.1 **"This License"** means the full text of version 1.0 of the AperturePrism License — Source-Available Edition.

1.2 **"The Work"** means the software, source code, documentation, design assets, and other materials released by the Copyright Holder under this License, in whole or in part.

1.3 **"Copyright Holder"** means the AperturePrism team and each contributor holding copyright in the Work.

1.4 **"You"** means the natural or legal person exercising rights granted by this License, including its employees and contractors.

1.5 **"Modify"** means to add to, delete from, rewrite, refactor, translate, port, reconstruct by decompilation, or otherwise produce a new version of any part of the Work that is not identical as a whole to the original.

1.6 **"Derivative Work"** means any work formed on the basis of all or a substantial part of the Work, including modified versions, combined works into which the Work is incorporated with other materials, and outputs generated directly from the Work.

1.7 **"Commercial Purpose"** means use where obtaining direct or indirect economic benefit is one of its main purposes, including but not limited to: selling the Work or a Derivative Work; providing a paid service (including subscription, usage-based, or one-off fees) whose whole or primary functionality is the Work or a Derivative Work; embedding it in hardware or commercial products offered for sale; and paid client delivery projects. **Purely internal use, teaching, research, and personal non-profit use are not Commercial Purposes** (the specific test for internal use is set out in Section 2.6). "Non-Commercial Purpose" means any use that is not a Commercial Purpose under this Section.

1.8 **"Commercial License"** means a separate commercial license granted in writing by the Copyright Holder.

1.9 **"Distribute"** means to make copies of the Work or a Derivative Work available to any third party in any manner, including publication, transmission, app-store listing, mirroring, internal network sharing, and delivery together with hardware, whether or not for a fee.

1.10 **"Official Marks"** means the "AperturePrism", "光圈棱镜", and "APrism" word marks, the recognizable AperturePrism logo, icons, and visual identity elements, and `aprism.top` together with its subdomains.

1.11 **"Affiliate"** means any entity that directly or indirectly controls You, is controlled by You, or is under common control with You; "control" means the power to direct the management and policies of an entity, whether through ownership of a majority of voting securities, a majority of board seats, or otherwise by contract, equity, or other arrangement.

---

### Article 2 — Grant of Rights

Subject to Articles 3 and 4, the Copyright Holder grants You a **worldwide, perpetual, non-exclusive, royalty-free, non-sublicensable** license to:

2.1 copy and run the Work for **non-commercial purposes**;

2.2 Modify the Work and create Derivative Works for **non-commercial purposes**;

2.3 Distribute the Work and Derivative Works, provided the Distribution itself does not serve a Commercial Purpose and fully complies with Article 3;

2.4 publicly display the Work within a non-commercial scope, and use it for teaching demonstrations, technical exchange, and open-source contribution.

2.5 **Commercial use requires a Commercial License.** Without a Commercial License, You may not use the Work or a Derivative Work for any Commercial Purpose, including all cases listed in Section 1.7. Commercial license requests: <hello@aprism.top>.

2.6 **Internal-use exception.** If Your organisation uses the Work or a Derivative Work in internal systems **necessary for its own business operations** (for example, self-hosted tunnelling, an internal operations panel, or an internal API gateway), does not offer any service to third parties whose primary functionality is the Work or a Derivative Work, and does not Distribute it, that is deemed a non-commercial purpose and requires no Commercial License. If the applicability of this exception is unclear, contact the Copyright Holder first for confirmation.

2.7 **Patent grant.** The Copyright Holder grants You a non-exclusive, worldwide, royalty-free license, irrevocable except as stated below, under those patent claims owned by the Copyright Holder that are necessarily infringed by the Work, to make, use, sell, offer for sale, and import the Work, **limited to the scope of use permitted by this License**. If You (or an affiliate of Yours) bring a patent action against the Copyright Holder or any contributor alleging that the Work infringes a patent, all patent licenses granted to You under this License **terminate immediately** as of the date the action is filed.

2.8 This License grants **no** right to any trademark, trade name, service mark, domain name, or Official Mark; see Section 3.3.

---

### Article 3 — Conditions (AperturePrism-Specific Terms)

3.1 **Copyright notices may not be removed.** You may not delete, obscure, alter, or in any way weaken the copyright notices, author attributions, and license notices and links contained in the Work. In source form, retain the notices originally present in each file header; in binary or packaged form, present this License in full, or a link to it, in a reasonably accessible location such as an "About", "Licenses", or "Credits" screen.

3.2 **Attribution and modification notice.** When Distributing a Derivative Work, You must:  
 (a) retain, in a prominent place, the attribution "AperturePrism (光圈棱镜)" and a link to the origin of the Work;  
 (b) state clearly that the version has been modified, identifying **who modified it, when, and a summary of what was changed**;  
 (c) in no way suggest that the Derivative Work is published, reviewed, or endorsed by AperturePrism.

3.3 **Reservation of brand and trademarks.** The Official Marks are not licensed under this License. You may factually state that "this project is based on project XX by AperturePrism"; however, You may not:  
 (a) use the Official Marks as the name, icon, app-store title, domain name, or social media handle of Your product or service;  
 (b) cause others reasonably to believe that Your version is an official version or is officially endorsed;  
 (c) register trademarks, domain names, or accounts identical or confusingly similar to the Official Marks.  
 Except with the prior written permission of the Copyright Holder (<hello@aprism.top>).  

3.4 **Attribution for network services.** If You use the Work or a Derivative Work to provide a publicly accessible network service (website, API, SaaS, bot, etc.), whether or not for a fee, You must display, clearly and visibly, on the service's home page, footer, or "About"/"Credits" page: "This project is based on a project by AperturePrism (光圈棱镜): <https://www.aprism.top>", together with a link to this License.

3.5 **Accompanying license.** When Distributing, You must provide recipients with the full text of this License and make them aware of its terms. A Derivative Work may not be relicensed under other terms, and no additional restrictions may be imposed on this License. **When Distributing in binary form, You must also make the complete corresponding source code available by reasonable means** (the same download page, accompanying media, or a publicly accessible repository).

3.6 **No circumvention.** You may not substantially circumvent the restriction on commercial use in Section 2.5 by splitting, wrapping, re-abstracting, hosting through an intermediary layer, or changing the deployment form.

---

### Article 4 — Contributions

4.1 Unless You explicitly state otherwise in writing, any content You **intentionally submit** to the Work — via pull requests, patches, or code included in issues — is licensed under this License to the Copyright Holder and to all recipients, with no additional terms.

4.2 You represent that You hold the necessary rights in what You submit and that Your submission does not infringe the rights of any third party. The Copyright Holder is under no obligation to accept any contribution.

---

### Article 5 — Termination and Reinstatement

5.1 If You breach any term of this License, all rights granted to You under this License **terminate automatically**, without further notice. **However, the patent license granted under Section 2.7 terminates only on the grounds set out in that Section, and not under this Section.**

5.2 **Cure period.** If this is Your first breach and You fully cease the breaching conduct and complete remediation (including taking down the commercial service, completing notices, or obtaining a Commercial License) **within 30 days** of receiving written notice from the Copyright Holder, this License is reinstated as of the date remediation is completed; **however, the Copyright Holder reserves the right to claim fees for unauthorised commercial use that has already occurred.**

5.3 The Copyright Holder may separately reinstate Your rights in writing; reinstatement does not waive its right to pursue liability for breaches that already occurred.

5.4 If this License terminates, the rights of recipients of copies You lawfully Distributed do not terminate, provided those recipients remain compliant with this License themselves.

---

### Article 6 — Disclaimer of Warranty

The Work is provided **"AS IS"**, without warranty of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, title, absence of defects or viruses, and non-infringement of third-party rights. You bear the entire risk of using the Work, including but not limited to data loss, business interruption, equipment damage, and compliance risk.

### Article 7 — Limitation of Liability

To the maximum extent permitted by applicable law, the Copyright Holder and each contributor are **not liable** for any direct, indirect, incidental, special, exemplary, or punitive damages, or for loss of profits, data, or goodwill, arising from the Work or this License, whether based in contract, tort, strict liability, or any other theory, and whether or not advised of the possibility of such damages. Where applicable law does not permit a full exclusion, liability under this Article is limited to the amount You actually paid for the Work (and if nothing was paid, to CNY 0).

### Article 8 — Governing Law and Dispute Resolution

8.1 The validity, interpretation, and performance of this License are governed by the laws of the **People's Republic of China** (excluding conflict-of-law rules).

8.2 Disputes arising from this License shall first be resolved through good-faith negotiation; failing that, either party may bring an action before the **competent people's court at the defendant's domicile or at the place of performance**.

8.3 **The Chinese text of this License is controlling.** Any translation is provided for convenience only; where a translation conflicts with the Chinese text, the Chinese text prevails.

### Article 9 — Versions

9.1 The Copyright Holder may issue new versions of this License from time to time. A new version does not automatically apply to code already released under version 1.0.

9.2 The Copyright Holder reserves the right to license later versions of the Work under a different license; versions already released are unaffected.

9.3 This License may not be modified and then published under the name "AperturePrism License". For custom terms, contact the Copyright Holder for written permission.

9.4 **Severability.** If any provision of this License is held invalid or unenforceable, the remaining provisions remain in full force, and the invalid or unenforceable provision shall be replaced by a valid provision that most closely reflects its original intent.

---

**Using the Work signifies that You have read, understood, and agreed to all terms of this License.**

For commercial licensing, waivers of specific terms, and brand licensing, contact: <hello@aprism.top>


---

## Part Four · APL-1.0-N Non-Commercial Edition

**光圈棱镜许可证（非商业版）**  
Version 1.0 · Codename `APL-1.0-N`  
SPDX identifier: `LicenseRef-AperturePrism-1.0-N`

Copyright (c) 2025-2026 the AperturePrism team and its contributors  
<https://www.aprism.top> · <hello@aprism.top>

> **Language notice.** This English text is a courtesy translation of the Chinese original for reference only. In case of any discrepancy or conflict in meaning, **the Chinese text prevails** (see Article 8.3).

---

### Preamble

Stop the aperture right down and only a single beam remains — but that beam is enough to see by.

This edition is for works we would rather see **read, studied, and cited than redistributed**: design sources, experimental repositories, teaching examples, and things that simply show how we work. You may read it, run it, and modify it for your own machine, and you may talk about it in a classroom; but please do not package it into your product, and do not make money from it.

Want to go commercial? Come and talk to us — there is usually room.

---

### Article 1 — Definitions

1.1 **"This License"** means the full text of version 1.0 of the AperturePrism License — Non-Commercial Edition.

1.2 **"The Work"** means the software, source code, documentation, design assets, and other materials released by the Copyright Holder under this License, in whole or in part.

1.3 **"Copyright Holder"** means the AperturePrism team and each contributor holding copyright in the Work.

1.4 **"You"** means the natural or legal person exercising rights granted by this License, including its employees and contractors.

1.5 **"Modify"** means to add to, delete from, rewrite, refactor, translate, port, reconstruct by decompilation, or otherwise produce a new version of any part of the Work that is not identical as a whole to the original.

1.6 **"Derivative Work"** means any work formed on the basis of all or a substantial part of the Work.

1.7 **"Non-Commercial Purpose"** means use not aimed at obtaining direct or indirect economic benefit, including personal study, academic research, teaching, technical evaluation, security research, personal non-public projects, and modifications made in order to contribute to the Work.

1.8 **"Commercial Purpose"** means any use where obtaining direct or indirect economic benefit is one of its purposes, including but not limited to: sale to third parties; provision of paid services; embedding in hardware or commercial products offered for sale; paid client delivery projects; and use in an enterprise's profit-generating production environment to reduce procurement costs. **Whether a fee is charged directly is not decisive; the test is whether the use serves a profit-oriented business.**

1.9 **"Distribute"** means to make copies of the Work or a Derivative Work available to any third party in any manner, including publication, transmission, app-store listing, mirroring, internal network sharing, and delivery together with hardware, whether or not for a fee.

1.10 **"Official Marks"** means the "AperturePrism", "光圈棱镜", and "APrism" word marks, the recognizable AperturePrism logo, icons, and visual identity elements, and `aprism.top` together with its subdomains.

1.11 **"Affiliate"** means any entity that directly or indirectly controls You, is controlled by You, or is under common control with You; "control" means the power to direct the management and policies of an entity, whether through ownership of a majority of voting securities, a majority of board seats, or otherwise by contract, equity, or other arrangement.

---

### Article 2 — Grant of Rights

Subject to Articles 3 and 4, the Copyright Holder grants You a **worldwide, perpetual, non-exclusive, royalty-free, non-sublicensable, non-transferable** license to:

2.1 copy the Work for **Non-Commercial Purposes**;

2.2 run the Work for **Non-Commercial Purposes**;

2.3 Modify the Work and create Derivative Works, **solely for Your own non-commercial use, and without Distributing them**;

2.4 display the Work or excerpts of it for teaching, academic research, technical evaluation, and security research, and quote reasonable portions of its code (with attribution and source).

2.5 **This edition grants no right to Distribute.** Without prior written permission from the Copyright Holder, You may not in any form make the Work, modified versions, or Derivative Works — verbatim or reworked — available to third parties, whether or not for a fee. If You are a contributor to an open-source project and wish to reuse part of the Work, contact <hello@aprism.top> first.

2.6 **This edition grants no right of commercial use.** Any Commercial Purpose requires a prior written commercial license from the Copyright Holder.

2.7 **Patent grant.** The Copyright Holder grants You a non-exclusive, worldwide, royalty-free license, irrevocable except as stated below, under those patent claims owned by the Copyright Holder that are necessarily infringed by the Work, to make and use the Work, **strictly limited to the non-commercial scope permitted by this License**. If You (or an affiliate of Yours) bring a patent action against the Copyright Holder or any contributor alleging that the Work infringes a patent, all patent licenses granted to You under this License **terminate immediately** as of the date the action is filed.

2.8 This License grants **no** right to any trademark, trade name, service mark, domain name, or Official Mark; see Section 3.3.

---

### Article 3 — Conditions (AperturePrism-Specific Terms)

3.1 **Copyright notices may not be removed.** You may not delete, obscure, alter, or in any way weaken the copyright notices, author attributions, and license notices and links contained in the Work. In source form, retain the notices originally present in each file header.

3.2 **Attribution and modification notice.** When You show, cite, or describe the Work or Your modified version to others (including demonstrations, reports, papers, blogs, and talks), You must:  
 (a) display, in a prominent place, the attribution "AperturePrism (光圈棱镜)" and a link to the origin of the Work;  
 (b) state clearly that the version has been modified, identifying **who modified it, when, and a summary of what was changed**;  
 (c) in no way suggest that Your modified version is published, reviewed, or endorsed by AperturePrism.

3.3 **Reservation of brand and trademarks.** The Official Marks are not licensed under this License. You may factually state that "this project is based on / refers to project XX by AperturePrism"; however, You may not:  
 (a) use the Official Marks as the name, icon, or mark of Your project, work, account, or service;  
 (b) cause others reasonably to believe that Your version is an official version or is officially endorsed;  
 (c) register trademarks, domain names, or accounts identical or confusingly similar to the Official Marks.  
 Except with the prior written permission of the Copyright Holder (<hello@aprism.top>).  

3.4 **Attribution for network services.** If You build a publicly accessible demonstration from the Work (such as a public demo or online evaluation environment), You must display prominently on that page: "This project is based on a project by AperturePrism (光圈棱镜): <https://www.aprism.top>", together with a link to this License; the demonstration may not carry any fee, donation link, or advertising.

3.5 **No circumvention.** You may not substantially circumvent the restrictions on Distribution and commercial use in Sections 2.5 and 2.6 by splitting, wrapping, re-abstracting, outsourcing, using a nominee, or changing the deployment form.

---

### Article 4 — Contributions

4.1 Unless You explicitly state otherwise in writing, any content You **intentionally submit** to the Work — via pull requests, patches, or code included in issues — is licensed to the Copyright Holder under this License, and the Copyright Holder may relicense it under any license, including a commercial one. **This is a material difference from the P/W/S editions; please confirm You accept it before submitting.**

4.2 You represent that You hold the necessary rights in what You submit and that Your submission does not infringe the rights of any third party. The Copyright Holder is under no obligation to accept any contribution.

---

### Article 5 — Termination and Reinstatement

5.1 If You breach any term of this License, all rights granted to You under this License **terminate automatically**, without further notice. **However, the patent license granted under Section 2.7 terminates only on the grounds set out in that Section, and not under this Section.**

5.2 **Cure period.** If this is Your first breach and You fully cease the breaching conduct and complete remediation (including deleting unlawfully Distributed copies, taking services offline, completing notices, or obtaining written permission) **within 30 days** of receiving written notice from the Copyright Holder, this License is reinstated as of the date remediation is completed; **however, the Copyright Holder reserves the right to pursue liability for unauthorised Distribution or commercial use that has already occurred.**

5.3 The Copyright Holder may separately reinstate Your rights in writing; reinstatement does not waive its right to pursue liability for breaches that already occurred.

5.4 This edition grants no right to Distribute, and therefore produces no "downstream recipients remain licensed" effect. Where Distribution is permitted in writing by the Copyright Holder, that written permission controls.

---

### Article 6 — Disclaimer of Warranty

The Work is provided **"AS IS"**, without warranty of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, title, absence of defects or viruses, and non-infringement of third-party rights. You bear the entire risk of using the Work, including but not limited to data loss, business interruption, equipment damage, and compliance risk.

### Article 7 — Limitation of Liability

To the maximum extent permitted by applicable law, the Copyright Holder and each contributor are **not liable** for any direct, indirect, incidental, special, exemplary, or punitive damages, or for loss of profits, data, or goodwill, arising from the Work or this License, whether based in contract, tort, strict liability, or any other theory, and whether or not advised of the possibility of such damages. Where applicable law does not permit a full exclusion, liability under this Article is limited to the amount You actually paid for the Work (and if nothing was paid, to CNY 0).

### Article 8 — Governing Law and Dispute Resolution

8.1 The validity, interpretation, and performance of this License are governed by the laws of the **People's Republic of China** (excluding conflict-of-law rules).

8.2 Disputes arising from this License shall first be resolved through good-faith negotiation; failing that, either party may bring an action before the **competent people's court at the defendant's domicile or at the place of performance**.

8.3 **The Chinese text of this License is controlling.** Any translation is provided for convenience only; where a translation conflicts with the Chinese text, the Chinese text prevails.

### Article 9 — Versions

9.1 The Copyright Holder may issue new versions of this License from time to time. A new version does not automatically apply to code already released under version 1.0.

9.2 The Copyright Holder reserves the right to license later versions of the Work under a different license; versions already released are unaffected.

9.3 This License may not be modified and then published under the name "AperturePrism License". For custom terms, contact the Copyright Holder for written permission.

9.4 **Severability.** If any provision of this License is held invalid or unenforceable, the remaining provisions remain in full force, and the invalid or unenforceable provision shall be replaced by a valid provision that most closely reflects its original intent.

---

**Using the Work signifies that You have read, understood, and agreed to all terms of this License.**

For citation permissions, commercial licensing, and brand licensing, contact: <hello@aprism.top>

---
---

## 版权与使用说明 · Copyright and Usage

© 2025-2026 光圈棱镜 AperturePrism 团队及其贡献者 / the AperturePrism team and its contributors.

本合订版可原样复制、分发用于光圈棱镜 AperturePrism 团队的项目；
但**不得修改条款后仍以「光圈棱镜许可证」名义发布**（见第 9.2 条 / Article 9.2）。
如需定制条款、商业授权或品牌授权，请联系 <hello@aprism.top>。

This consolidated edition may be copied and distributed verbatim for AperturePrism projects,
but **may not be modified and then published under the name "AperturePrism License"**
(see Article 9.2). For custom terms, commercial licensing, or brand licensing, contact <hello@aprism.top>.
