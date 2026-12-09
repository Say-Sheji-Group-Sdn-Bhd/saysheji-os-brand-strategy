# 品牌策略 · Brand Strategy
**把 vault 里空着的品牌支柱，一根一根填成你亲口拍板的答案。**
**Turns the empty brand pillars in your vault into answers you ruled on yourself, one pillar at a time.**

> Saysheji Saysheji OS · saysheji-os-brand-strategy

## 中文
### 它帮你做什么
- 先做研究（6Cs 和你自己的创业信念），整理成有日期的证据笔记，放在 `Brand-Research/`。
- 按顺序帮你定六根支柱：Positioning、DNA、Personality、Proposition、Relationship、Sensory-Cues，最后是第七根 Style。
- 每一步都先给你草稿和 2 到 3 个真正不同的方案，每个方案都指得出证据在 vault 哪里，你只负责拍板。
- 做完之后，所有对外的提案、文案、设计都有一套站得住的品牌地基可以读。

### 适合谁 / 不适合谁
- 适合：已经用 Boss PA 主程序建好 vault、品牌支柱还是空的老板。
- 不适合：想马上要一篇文案或一个设计的人；还没有 vault 的人。

### 装之前要有
- 用 Boss PA 主程序（`boss-pa-second-brain`）建好的 vault，里面有 `<Brand>-Brand-Assets/Brand-Strategy/` 的支柱 stub。没有的话它会说明并停下，不会自己乱开资料夹。
- vault 的宪法 `99_Meta/structure-doctrine.md` 第 8 节要有 `brand-research` 这个 family。没有的话它会说缺什么，然后停下，修宪由你决定。

### 怎么装
最简单：打开 Boss PA 训练网站 bosspa.saysheji.my 的「安装」页，复制那段 prompt 贴进 Claude Code。

想自己打指令的话：

```bash
npx skills add -g Say-Sheji-Group-Sdn-Bhd/saysheji-os-brand-strategy
```

### 装好之后怎么开始
在你的 vault 里开一个新的 Claude Code session，说：

```
run the brand intake
```

也可以说「my brand rooms are empty」、「work on my positioning」，或直接点名一根支柱。默认一次 session 只做一根；想一次做几根可以，它会先告诉你代价。

### 它不会做的事
- 不会用「看起来很像」的行业套话把支柱填满。空着是诚实的，空泛的答案不是。
- 没有你在这个 session 里明确说「锁定」，不会写进支柱，也不会改它的 `status:`。不把沉默当同意。
- 不会编造客户原话、评价或数据；草稿里的例句会标明要谁去验证。
- 不会碰第八根 Customer Journey Mapping，也不会改你的 vault 宪法。
- 不会回头改已经存档的研究笔记，那是有日期的证据；之后要改，改的是支柱。

### 更新
跟其他 Boss PA skill 一起，用 boss-pa-update 更新。

技术细节看 `saysheji-os-brand-strategy/references/` · Technical detail: `saysheji-os-brand-strategy/references/`

## English
### What it does for you
- Research first (the 6Cs and your own founder convictions), filed as dated evidence notes in `Brand-Research/`.
- Then six pillars in order: Positioning, DNA, Personality, Proposition, Relationship, Sensory-Cues, and the seventh, Style, last.
- Every step opens with a draft and 2 to 3 genuinely different options, each pointing to where its evidence sits in your vault. You make the call.
- When it is done, every proposal, caption and design you send out has a solid brand foundation to read from.

### Who it is for
- For: owners who already built a vault with the Boss PA core and whose brand pillars are still empty.
- Not for: anyone who needs a caption or a design right now, or anyone without a vault yet.

### Before you install
- A vault built by the Boss PA core (`boss-pa-second-brain`), with the pillar stubs in `<Brand>-Brand-Assets/Brand-Strategy/`. Without them it says so and stops; it never invents a folder.
- Section 8 of the vault's law, `99_Meta/structure-doctrine.md`, must declare a `brand-research` family. If it does not, it names what is missing and stops; changing the law is your call.

### Install
Simplest: open the Install page on the Boss PA training site bosspa.saysheji.my, copy the prompt, and paste it into Claude Code.

If you prefer the command:

```bash
npx skills add -g Say-Sheji-Group-Sdn-Bhd/saysheji-os-brand-strategy
```

### Start using it
Open a new Claude Code session in your vault and say:

```
run the brand intake
```

"my brand rooms are empty", "work on my positioning", or naming one pillar also works. The default is one pillar per session; you can ask for more once it has told you the cost.

### What it never does
- It never fills a pillar with plausible industry filler. An empty pillar is honest; a generic one is not.
- It never writes a pillar or moves its `status:` without your explicit lock in this session. Silence is not a yes.
- It never invents customer quotes, reviews or statistics; example lines in a draft are marked for someone to validate.
- It never touches the eighth stub, Customer Journey Mapping, and never edits your vault's law.
- It never goes back to edit a filed research note. That is dated evidence; revisions change the pillar.

### Updates
Update with boss-pa-update together with your other Boss PA skills.

---
MIT License. Derived from an MIT-licensed original; see LICENSE. © 2026 Say Sheji Group Sdn Bhd for the changes.
Saysheji · 说清楚，做到底。
