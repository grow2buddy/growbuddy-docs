# 提案：指尖星球 · 打字远征（第六部史诗）

> 状态：设计提案，未实现。实现完成后迁到 `docs/epic-typing.md`，并按 `docs/epics.md` 的「文档维护」一节登记。
> 逐章玩法见 [玩法与关卡设计稿](epic-typing-levels.md)。

把「练键盘」做成一部史诗：键位 → 字母 → 拼音 → 英语单词 → 成语 → 疑难字 → 限时挑战 → 融合创作。一部史诗承载五类内容，不拆成五部。

## 为什么是一部而不是五部

| 维度 | 拆五部 | 合一部 |
| --- | --- | --- |
| 史诗切换条 | 顶部 10 个 tab，1440 以下必挤 | 6 个 tab，与现有宽度兼容 |
| 每部体量 | 每部 8–10 关，撑不起称号与收集册 | 40 关、8 章，量级同古诗词/硬件 |
| 教学逻辑 | 割裂 | 一条连续能力曲线：位置 → 音符 → 单词 → 词块 → 例外 |
| 代码成本 | 5 份素材、5 套称号 | 1 份 |

五类内容不是五个模块，而是同一条难度曲线上的五段：**手指认位置 → 汉字转音符 → 音符转字母 → 四字词块 → 字形例外**。

## 规模

- 8 章、40 关主线 + 6 关支线，学段裁剪：低年级 12 关、中年级 24 关、高年级 34 关、初中全 40 关。
- 词条规模约 600：单字 300、单词 200、成语 120、拼音音节 60。
- 全部离线内置，随安装包发布，不走网络。

| 章节 | 关数 | 内容 | 主学科 |
| --- | --- | --- | --- |
| 🖐 十指初醒 | 5 | F/J 定位、ASDF·JKL;、上排、下排、数字行 | cs |
| 🔤 字母飞行 | 5 | 字母序列、大小写、Shift、短词 | cs |
| 🈺 拼音之门 | 6 | 声母、韵母、zh/ch/sh、前后鼻音、整体认读、看字打拼音 | chinese |
| 📖 单词星球 | 6 | 三四年级词、易错拼写、短语、整句 | english |
| 🀄 成语方舟 | 6 | 首字母、全拼、看释义、近义辨析、改错 | chinese |
| 🔍 疑难字工坊 | 5 | 形近字、多音字、部件拼合、易错读音 | chinese |
| ⚡ 速度环 | 4 | 限时打词、连击、错字清零 | cs |
| 🌟 一封信 | 3 | 融合章：给家人打一封信（作品关） | chinese |

`primarySubject` 用 `cs`，`subjects` 补 `['chinese', 'english']`。

## 核心决策一：只加一个模板 `typeText`

现有 15 个模板全是「拖、排、配、找、连」，没有输入类。加一个模板，用 `data.type` 分流五种内容，不做五个渲染组件。

```ts
// src/shared/epic.ts 新增
export type EpicTypingKind = 'letters' | 'pinyin' | 'word' | 'idiom' | 'sentence'

export interface EpicTypingItem {
  /** 目标文本，逐字比对 */
  text: string
  /** 提示层：字上拼音 / 中文释义 / 首字母骨架 */
  hint?: string
  /** 多音字与异读覆盖，沿用 poetry 的约定（支持多字词） */
  pinyin?: Record<string, string>
  /** 看图关的图（emoji），只有 call 呈现器用 */
  emoji?: string
  /** 成语原字（puzzle 的砖块要按字点亮） */
  solution?: string
  /** 只展示不判分的近义干扰项 */
  rivals?: string[]
}

export interface EpicTypingData {
  type: EpicTypingKind
  items: EpicTypingItem[]
  /** 舞台呈现器：stack 刻碑 / stream 词流 / call 应答 / puzzle 成语砖 / duet 合奏 / pass 出题 / revisit 错字回访，见设计稿第二节 */
  presenter?: 'stack' | 'stream' | 'call' | 'puzzle' | 'duet' | 'pass' | 'revisit'
  /** 成语关：initials=打首字母，pinyin=打全拼 */
  idiomMode?: 'initials' | 'pinyin'
  /** 是否显示键位提示（低年级默认开；支线「闭眼挑战」关掉） */
  keyboard?: boolean
  /** 零错模式：按错一个键整关退回开头（支线「慢就是快」） */
  strict?: boolean
  /** pass：给家人出题，pick=孩子要勾几题 */
  pass?: { pick: number }
  /** 计数动词：刻（刻碑）/ 打（其余章节） */
  verb?: '刻' | '打'
  /** stream：同时最多几个词在飞、每个词下落用时（毫秒） */
  stream?: { cap: number; fallMs: number }
  /** call：提示阶梯（毫秒），到点依次浮出首字母 / 长度骨架 / 中文释义 */
  ladder?: { first: number; length: number; meaning: number }
}

// EpicGameData 里加一行
typing?: EpicTypingData
```

配套两个枚举扩展：

- `EpicTemplateId` 加 `'typeText'`
- `EpicWinType` 加 `'allTyped'`（items 全部打对一遍即通关）

分发只需要在 `games.tsx` 的 `EpicGame` switch 里加一个 case，与其余模板完全同构。

## 核心决策二：拼音关不接输入法

这是整个方案里最容易踩的坑。练拼音有两种完全不同的能力：

1. **拼音拼写**：看「中」打 `zhong`，考的是声母韵母、前后鼻音、声调。
2. **中文输入法打字**：看「中」用搜狗打出「中」，考的是输入法操作。

第 2 种在 Electron / Capacitor / 各家 IME 上的 `composition` 行为不一致，判定不可靠，且它练的不是语文能力。**一期只做第 1 种**，输入的是拉丁字母，自己判定。

实现上也不要放 `<input>`：

```tsx
<div tabIndex={0} className="typing-stage"
     onKeyDown={(e) => { if (e.repeat) return; push(e.key) }}>
```

DOM 里不放输入框，IME 就无从介入。另外**必须用 `event.key` 而不是 `event.code`**，否则 AZERTY、Dvorak 用户看到的提示键位和实际按的键对不上。

声调判定放宽：`zhōng`、`zhong1`、`zhong` 三写法都接受，归一到无声调再比，声调只作为加分项展示，不判错。

## 核心决策三：疑难字不打字

生僻字、易错字（「己/已/巳」「辩/辨/辫」）孩子根本打不出来——卡点在输入法，不在字形。这类内容应走**拼部件**，复用现有 `assemble` 的思路：拖偏旁部首拼成字，拼对了再跟读一遍，最后可选打一遍这个字的拼音。

判定上它落在既有模板里，不需要新代码。**这条是「疑难字」能不能做成的分水岭**：硬塞进打字模板，孩子会在第四关就放弃。

## 核心决策四：可自动判定，免家长点亮

古诗已经开了先例（`EpicTellTask.auto: 'recite'`），打字比背诵更容易机器验证，没有必要让家长再点一次「听到了 · 点亮」。

改法很小：

```ts
// src/shared/epic.ts
auto?: 'recite' | 'verify'
```

```ts
// src/renderer/src/lib/epics/progress.ts 约 462 行
const autoConfirm = (recitePassed || input.verify?.pass === true) && !alreadyConfirmed
// 紧随其后 tell 分支里的 auto: 'recite' 改成 auto: recitePassed ? 'recite' : 'verify'
```

`CompleteStageInput` 加 `verify?: { pass: boolean }`，打字关固定传 `{ pass: true }`。好处是 TV 端的「待确认」队列不会被打字关塞满。

## 核心决策五：一期不新建表

`epic_stage_records.recite` 的先例说明「JSON 列加字段不用迁移」，打字照做：

```ts
// src/shared/typing.ts
export interface EpicTypingRecord {
  pass: boolean
  wpm: number
  accuracy: number
  durationMs: number
  /** 打错过的字/词，按出现顺序去重 */
  misses: { text: string; typed: string; at: number }[]
  /** 最容易出错的 5 个键 */
  slowKeys?: string[]
}
```

- 写入 `epic_stage_records.typing`（照 `recite` 的写法，`completeStageInData` 里多一行 `typing: input.typing ?? previous?.typing`）。
- **二期的错字闭环**再打通复习：把 `misses` 里的字词作为知识点走 `src/shared/study-knowledge.ts` 的入库 + `ts-fsrs` 调度，自动进「学情」热力与到期复习。一期先不做，避免一次改动同时碰三张表。

判定逻辑必须集中在一处，照 `src/shared/speech.ts` 的做法：常量、`gradeChar`、`normalizePinyin`、`computeStats` 全在同一文件，配套 `typing.test.ts`。**不要把判定散在组件里**——古诗那块已经证明集中之后改口径只改一个常量。

## 给孩子看的反馈：不比速度

项目整体是低压力风格（摆错不扣分、没有红叉）。打字关同样：

- 打对：字变成墨色并轻轻上浮；打错：字抖一下，不判死，允许原地重打。
- 结算页只给两句人话：「这一关你打对了 42 个字」「有 3 个字想再练一次：己 · 辩 · 戍」。
- **WPM 只给家长看**（写进 `typing` 记录、家长中心可查），不给孩子排名、不做全球榜。孩子端一出现速度数字，练习就会变成竞赛。

## 内容来源与版权

`EpicPack` 本来就有 `license` 与 `sources` 字段，就是为这件事准备的，务必填。

| 内容 | 来源 | 说明 |
| --- | --- | --- |
| 单字与字表 | 《义务教育语文课程常用字表》3500 | 教育部公开文件，可作分级依据 |
| 拼音 | `pinyin-pro` + `overrides` | 多音字沿用 `packs/poetry.ts` 的写法，不另造一套 |
| 成语 | 教材内成语 + 自写释义 | 不抄词典原文，120 条自写即可撑 6 关 |
| 英语单词 | 公开词频表或家长导入 | 人教版词表有版权风险，不要直接内置 |
| 最好的来源 | 孩子自己录过的作业知识点 | 零版权风险、相关度最高，见下方 M3 |

## 可借鉴的开源项目与边界

一句话：**只有「键盘小岛」的 MIT 代码能真正拿来用，其余全是借思路，且最值钱的两条借鉴是 gtypist 的课程约束和 Monkeytype 的统计口径。**

| 项目 | 协议 | 借鉴什么 | 落到哪 |
| --- | --- | --- | --- |
| 键盘小岛 `shaom/keyboard-island` | MIT（第一方代码） | 无倒计时、错不判死、关卡按 F/J → 上下排 → 数字 → Shift → 短句递进、收集驱动动机 | 8 章前两章的编排；`TypingGame.tsx` 的容错交互 |
| Monkeytype | GPL-3.0 | 统计口径（net wpm = 正确字符 ÷ 5 ÷ 分钟、accuracy = 正确键 ÷ 总键）、逐字三态着色、错误字符保留不自动跳过、键位错误热区 | `src/shared/typing.ts` 的 `computeStats`、`slowKeys` |
| GNU Typist（gtypist） | GPL-3.0 | **「未学键不出现在题目里」的课程约束** | 写成内容结构测试，见下 |
| Tux Typing | GPL | 掉落式表现、难度 preset 分档 | ⚡ 速度环的表现层（可选） |
| Qwerty Learner | GPL-3.0 | 词库分层（年级/教材/专业）、释义+音标+发音的卡片组合、跟打 / 听写 / 默写三种出题 | `EpicTypingItem.hint` 字段设计；📖 单词星球的三种子模式 |
| GitType | 需核对 LICENSE | 用「真实文本源」当题库，按 token 分块推进 | M3 的「作业知识点 → 自定义词表」；长句按句段推进 |
| Typespeed / TypingMania | GPL / 未核 | 跟节拍打字、按节奏推进 | 直接复用现有 `rhythmTap` 模板与 `bpm` 字段，不新增模板 |
| Couik / TypeRacer 类 | — | 联机竞速 | **不做**，见下 |

### 最值钱的一条：把 gtypist 的课程约束变成测试

gtypist 的课程编排有个硬规矩——每个 drill 只引入 1–2 个新键，其余全部用已学键组词。这条规则可以直接变成断言，让内容不再靠人自觉：

```ts
// packs/typing.test.ts
// 第 n 关的 items 里不允许出现前 n 关尚未教过的键
const taught = new Set<string>()
for (const stage of stagesInOrder) {
  for (const item of stage.game.data.typing.items) {
    for (const ch of item.text.toLowerCase()) {
      if (ch === ' ') continue
      expect(taught.has(ch), `${stage.id} 出现了未学键 ${ch}`).toBe(true)
    }
  }
  for (const key of keysIntroducedBy(stage)) taught.add(key)
}
```

有了这条，8 章 40 关的键位曲线就不会因为后补内容而崩，也让「学段裁剪」有依据——低年级只跑到已教键覆盖的关卡。

### 统计口径要照 Monkeytype，不要自创

最容易做错的是「打了又删」灌水。Monkeytype 的口径是：分母是**总击键数**（含错误与退格），分子是**最终正确的字符数**，所以狂删重打不会让成绩变好。`typing.ts` 里必须按这个算：

```
accuracy = 正确字符数 / 总击键数
wpm      = 正确字符数 / 5 / 分钟数
```

对儿童场景只展示「打对 N 个字」，wpm 与 accuracy 只进记录和家长侧。

### 明确不要借鉴的四件事

1. **联机竞速 / 全球榜单**（Couik、TypeRacer 路线）：兄弟俩在同一个家里，排行榜会立刻变成互相攀比；且要加服务端接口与新表。
2. **导入音乐当题库**（TypingMania 路线）：音乐版权是雷区，家庭产品不该碰。
3. **GPL 代码**：Monkeytype、Qwerty Learner、gtypist、Tux Typing 全是 copyleft，抄进闭源 Electron 应用会把整个渲染层拖下水。只借交互与算法思路，代码重写。
4. **倒计时压迫**：除 ⚡ 速度环外，主线关卡一律不限时。

### 拿创意 vs 拿资产：一条能落地的分界线

玩法、规则、交互流程属于「思想」，著作权不保护，可以放心照搬；实现它们的东西属于「表达」，一律自己重做。操作口诀：**照搬动词，重建名词。**

| 可以拿（思想 / 规则） | 不能拿（表达 / 资产） |
| --- | --- |
| 词从天上掉下来，打掉得分 | 它的贴图、音效、像素角色 |
| 错误字符保留不自动跳过，允许原地重打 | 它的界面皮肤、配色方案、logo |
| 统计口径：总击键为分母 | 它的代码（GPL / 未开源） |
| 课程递进：每关只引 2 个新键 | 它写好的 96 关文案与关卡编排表 |
| 「跟打 / 听写 / 默写」三种出题模式 | 它的词库、音标数据、释义文本 |
| 60 秒、wpm、准确率这些数值 | 它的项目名、称号名、角色名 |

三个容易误判的坑：

1. **GPL 项目的内置数据也受 GPL 覆盖**。monkeytype 仓库里的词表、qwerty-learner 的词库与音标都随代码一起授权，且后者可能还叠了第三方词典的权利。「只抄词库不抄代码」在法律上不成立。词表一律按课标或公开词频自己生成。
2. **形象比关卡更敏感**。Tux 企鹅是 Larry Ewing 的作品且与 Linux 商标关联，儿童应用里不要出现；键盘小岛的小主角「豆豆」也不能借用——项目里已有「小芽」，用自家的。
3. **复刻画面比复刻玩法危险得多**。玩法照搬没人管，界面一像素级照抄就可能落入美术作品侵权或不正当竞争。

唯一能连资产一起拿的是键盘小岛（MIT）：保留版权声明与许可全文、注明来源即可，但它本身是原生 JS + Web Audio，与 React 结构不合，实际价值只在交互节奏。

### 登记方式

照 `packs/python.ts` 与 `packs/star.ts` 的既有写法填，不要留空：

```ts
license: '原创内容；玩法灵感参考 gtypist（GPL，仅借鉴思路，未使用其代码）与 Monkeytype（GPL-3.0，仅借鉴统计口径）',
sources: [
  { name: '键盘小岛 keyboard-island', license: 'MIT', url: 'https://github.com/shaom/keyboard-island' },
  { name: 'GNU Typist', license: 'GPL-3.0（仅思路）', url: 'https://www.gnu.org/software/gtypist/' }
]
```

内容包每个文件顶部再用一行注释标清灵感出处（`// 灵感来源：gtypist 课程递进；未使用其代码`），后续审计能顺着注释查。

`EpicPack.license` 与 `sources` 字段按上表如实登记，尤其键盘小岛要写明 MIT 与来源仓库。

## 代码落点

| 改动 | 文件 |
| --- | --- |
| 模板/通关类型/数据结构/`auto` 扩展 | `src/shared/epic.ts` |
| 判定唯一实现 + 单测 | `src/shared/typing.ts`、`typing.test.ts`（新建） |
| 打字关卡组件 + 键位提示 | `src/renderer/src/components/epic/TypingGame.tsx`（新建） |
| 模板分发 | `src/renderer/src/components/epic/games.tsx`（`EpicGame` 加 case） |
| 内容包 | `src/renderer/src/lib/epics/packs/typing.ts`（新建，超 1500 行再拆目录） |
| 注册 | `src/renderer/src/lib/epics/index.ts` 的 `EPIC_PACKS` |
| 自动判定 | `src/renderer/src/lib/epics/progress.ts`（`CompleteStageInput`、`completeStageInData`） |
| 样式 | `src/renderer/src/styles/56-epic-typing.css` + `styles.css` 里 `@import` |
| 内容结构测试 | `src/renderer/src/lib/epics/packs/typing.test.ts`（新建） |

`EpicsPage`、`BadgeWall`、`ParentPanel` 全部遍历 `EPIC_PACKS`，注册即生效，不用改 UI。

内容结构测试建议至少挡四件事：每关 `items` 非空、`text` 与 `type` 自洽（pinyin 关不能有汉字、letters 关不能有空格）、拼音关每个字都能由 `pinyin-pro` 生成读音、`stage.id` 全局唯一。

## 三个真实回归点

1. **史诗切换条**：从 5 个 tab 变 6 个，1440 / 1024 / 900 三档宽度要过一遍，参照 `e2e/study-layout.e2e.test.ts` 的做法补一个 epic 版截图回归。
2. **TV 看板**：`每人最多展示 2 部，未通关的优先`。新史诗一开营就会挤掉老史诗那一行，属于预期行为，但要让家长看得懂；建议投屏文案带殿堂感，不要只显示进度条。
3. **勋章墙**：`BadgeWall` 按 pack 分组，会多出整整一组，检查分组标题与网格高度不要撑破。

## 里程碑

| 期 | 内容 | 验收 |
| --- | --- | --- |
| M1 | `shared/typing.ts` + `typeText`（letters / pinyin / word 三子型）+ 2 章 10 关 + 自动判定 + 单测 | 自己能连打 10 关不别扭；`npm run verify` 通过 |
| M2 | 成语、疑难字（拼部件复用 `assemble`）6 章 + 称号 + 收集册 + 结算页 | 40 关内容结构测试通过；孩子实打一轮 |
| M3 | 速度环、错字进 FSRS、家长自定义词表（从作业知识点导入）、e2e、演示视频 | `npm run demo:epic` 出片；`release:check` 通过 |

一期就能发版验证手感，不必等内容全齐——古诗词当初也是 31 关手写 + 诗库分批补的。

## 待定

- 版本号与是否单独发一篇「新史诗上线」的更新日志。
- 皮肤：建议新增 `grid`（键帽格栅风），也可先复用 `city`，等 M2 再换皮。
- 手机 / 平板端：当前移动端没有史诗壳（只有「古诗背诵」独立页），打字关一期只做桌面；要上移动端需先补史诗壳与自定义软键盘，成本另算。
- TV 端不参与打字（遥控器），自动判定后也不会进待确认队列，无需改动。
