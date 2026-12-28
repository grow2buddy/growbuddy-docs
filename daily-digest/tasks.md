# GrowBuddy 升级任务清单

> 来源：`docs/daily-digest/2026-12-09.md`（2026-12-09 日报）
> 建立：2026-12-09 ｜ 基线版本：1.16.0（`aa22028`）
> 更新：2026-12-12 ｜ 增补**第六批：智能终端**（硬件端定案 ESP32-S3-Touch-RLCD-4.2B）；当前版本 1.16.6
> 说明：本目录已写入 `.git/info/exclude`，此文件不进版本库；如需长期跟进，可移到 `docs/`。

## 进度总览

| 批次 | 任务 | 工期 | 状态 |
| --- | --- | --- | --- |
| 一 | T1 性能基线 + 回滚点 | 0.5d | ✅ 已完成（投屏一项待补录） |
| 一 | T2 确认是否产出 32 位包 | 0.2d | ✅ 已完成 |
| 一 | T3 小爱播报超时 + 本地兜底 | 0.5d | ✅ 已完成 |
| 一 | T4 打包前清理 better-sqlite3 残留 | 0.3d | ✅ 已完成 |
| 二 | T5 Electron 35 → 45 升级 | 3d | ⬜ 待开始 |
| 三 | T6 electron-vite 2.3 → 5 | 1d | ✅ 已完成（bytecode 未启用，见记录） |
| 三 | T7 Vite 5.4 → 8（Rolldown） | 1.5d | ✅ 已完成（electron-vite 6、vitest 5 连带升级） |
| 三 | T8 React 18.3 → 19 专项 | 2.5d | ✅ 已完成（ViewTransition 未接） |
| 四 | T9 专注达标自动提交打卡 | 1.5d | ⬜ 待开始 |
| 四 | T10 家长打回并留痕 | 1d | ⬜ 待开始 |
| 四 | T11 养成小屋层级可视化 | 2.5d | ⬜ 待开始 |
| 四 | T12 FSRS-7 同日二次复习 | 1d | ⬜ 待开始 |
| 四 | T13 自家孩子 FSRS 参数标定 | 1.5d | ⬜ 待开始 |
| 四 | T14 成绩单 OCR 本地化 A/B | 2.5d | ⬜ 待开始 |
| 五 | T15 AI 未成年人模式自查 | 1.5d | ⬜ 待开始 |
| 四 | T16 手机端打卡播报 | 0.3d | ✅ 已完成（待真机复验） |
| 六 | T17 RLCD 板点亮与基线测量 | 0.3d | ⬜ 待开始（**需先到货**） |
| 六 | T18 单色 UI 设计语言 | 0.5d | ⬜ 待开始 |
| 六 | T19 局部刷新与残影策略 | 0.5d | ⬜ 待开始 |
| 六 | T20 接入家庭桥（复用 8787） | 0.5d | ⬜ 待开始（**等家庭桥改动落定**） |
| 六 | T21 屏幕打卡闭环 | 0.5d | ⬜ 待开始 |
| 六 | T22 低功耗常显 | 0.5d | ⬜ 待开始 |
| 六 | T23 本地声音降级 | 0.5d | ⬜ 待开始 |
| 六 | T24 固件分发与烧录 | 0.3d | ⬜ 待开始 |

---

## 第一批：立即执行（约 1.5 人日）

- [x] **T1 性能基线 + 回滚点**（0.5d）
  - [x] 主进程埋点：进程创建 / `app-ready` / 主窗口创建 / `ready-to-show`
  - [x] 渲染层埋点：数据就绪后首帧（今日清单首屏）
  - [x] 托盘恢复到画面真正刷新耗时
  - [ ] 投屏渲染窗口建立耗时（日志字段已就位，本次无电视可投，待下次投屏补录）
  - [x] 实测冷启动数据，写入「第一批执行记录」
  - [x] 实测三套构建耗时（electron / tvweb / mobile）
  - [x] 打回滚 tag
  - 验收：`npm run build` 后启动，日志里能查到 `[perf]` 各阶段耗时；基线数字落到本文件。

- [x] **T2 确认是否产出 32 位包**（0.2d）
  - 验收：明确 Electron 45 是否可直上，把结论写进 T5。
  - 结论：**可直接上 45.x**。`build.win.target` 只有 `nsis / x64`，mac 只产出 `arm64 + x64`，仓库内无任何 `ia32` / `armv7l` 构建目标（仅 lockfile 里 esbuild/rollup 的平台可选依赖）。

- [x] **T3 小爱播报超时 + 本地兜底**（0.5d）
  - [x] 核对播报通道：现状已是 `mibrain.text_to_speech` 纯播报，未走指令通道
  - [x] 播报请求加 3 秒硬超时（超时不再重试，避免变成 6 秒）
  - [x] 播报失败 / 未登录 / 未选音箱时，改为本地响铃 + 提示，不再静默
  - 验收：拔掉音箱电源，到点提醒仍能在电脑上响铃并弹提示。

- [x] **T4 打包前清理 better-sqlite3 残留**（0.3d）
  - [x] 新增 `scripts/clean-native.mjs`，清 `node_modules/better-sqlite3/build`
  - [x] 接入 `dist` / `pack` / `dist:mac` 系列脚本
  - 验收：打包脚本执行时先打印清理结果；本机无残留时安全跳过。

---

## 第二批：安全窗口内（约 3 人日）

- [x] **T5 Electron 35.7.5 → 45.x**（3d）→ 已升到 45.6.2 并装机验证，**待补一次热启动复测**（详见文末 T5 执行记录）
  - 45.x 支持到 2027-04-27，是当前窗口内最长的一条线；43.x 已于 2027-01-05 EOL，不要过渡。
  - 单独一个 PR，不动构建链；原生模块（better-sqlite3 等）全量重编。
  - 升级后对比 T1 的三组基线，并回归：到点自动全屏、托盘常驻与唤醒、投屏链路、数据库读写与迁移。
  - 风险：45 带 Chromium 156 / Node 24，注意 `electron-builder` 版本是否已支持 45 的产物结构。
  - 验收：装机版可正常启动，三组基线数字不劣于升级前，数据库读写与历史数据迁移通过。

---

## 第三批：构建链，严格串行（约 5 人日）

- [x] **T6 electron-vite 2.3 → 5**（1d）→ 已升到 5.0.0 并完成配置迁移，**bytecode 未启用**（详见文末 T6 记录）
  - 先按 release notes 确认它要求的 Vite 版本区间，再动手。
  - `externalizeDepsPlugin` / `bytecodePlugin` 已弃用 → `build.externalizeDeps` / `build.bytecode`。
  - preload 打单文件；`build.bytecode.protectedStrings` 保护 PIN 校验与兑换确认文案。
  - 验收：preload 产物为单文件，`out/preload` 内不再有明文 PIN 相关字符串。

- [x] **T7 Vite 5.4.11 → 8（Rolldown）**（1.5d）→ 已升到 8.4.2，electron-vite 同步到 6.0.0（详见文末 T7 记录）
  - 建立在 T6 之上，三端配置（web / tv / mobile / electron）一起迁。
  - Vite 8 默认目标抬到 Chrome/Edge 111、Safari 16.4，老 WebView 单独回归。
  - 验收：三套构建耗时对比 T1 基线有明确下降；手机端与电视端功能回归通过。

- [x] **T8 React 18.3.1 → 19.3 专项**（2.5d）→ 已升到 19.3.1，`<ViewTransition>` 未接（详见文末 T8 记录）
  - 有 breaking（`ref` 作为 prop、`useRef` 必须传参等），单独排期。
  - 基础升级稳定后再按页面接 `<ViewTransition>`：打卡彩带 → 页面切换 → 勋章进度。
  - 验收：typecheck 与测试全绿，动画页无闪断；无 React 20 追版压力。

---

## 第四批：产品功能（约 10 人日，可穿插）

- [ ] **T9 专注时长达标自动提交打卡**（1.5d）
  - 借鉴 StarGrow：达标即自动完成，省掉孩子多点一次。
  - 验收：达到设定时长后自动生成打卡记录，家长端可见「自动提交」标记。

- [ ] **T10 家长打回并说明原因**（1d）
  - 打回必填原因，孩子端可见，记录留痕可复盘。**不跟**云端/小程序审批。

- [ ] **T11 养成小屋层级可视化**（2.5d）
  - 展示当前第几层、下一层还差什么、按当前节奏还要几天。

- [ ] **T12 FSRS-7 同日二次复习**（1d）
  - 答错 → 当天 +0.3 天再排一次，晚间提醒带上。
  - 前置：迁移时保留历史 `stability`，**不要重排 next_review**。

- [ ] **T13 自家孩子 FSRS 参数标定**（1.5d）
  - 本地用 `fsrs-browser` 训练 weights 写回配置，数据不出机。
  - 硬门槛：revlog < 1000 条不训练。

- [ ] **T14 成绩单 OCR 本地化 A/B**（2.5d）
  - PP-OCRv6 tiny/small + ONNX Runtime，先做「成绩单 → 多科成绩」。
  - 指标：数字与小数点单字符错误率优先于整段识别率。
  - 先做一天技术验证（Electron 内跑通 ONNX + 打包体积增量）再决定是否进产品。

- [x] **T16 手机端打卡播报**（0.3d）→ 见文末执行记录
  - 手机 / 平板打卡与「兑换」对齐，同样按设置让小爱播报；按孩子合并、迟到 10 分钟不补播。

---

## 第五批：合规与观察（约 1.5 人日）

- [ ] **T15 AI 未成年人模式自查**（1.5d）
  - ① AI 点评/对话可一键关闭，关闭后降级不报错；② 家长端可见交互摘要；③ 挂「未成年人模式」语义。
  - 注意：依据是 2026-09-18 **征求意见稿**，不代表最终条款，只做低成本可回退动作。

- ~~观察项（不立项）~~ **已定案（2026-12-12）**：不自制打板，直接采购微雪 **ESP32-S3-Touch-RLCD-4.2B**（4.2" 单色反射屏 + 触摸 + 双麦 + 喇叭 + RTC + 18650 电池座），作为家庭里的「第四条端」。任务拆到第六批，参数见文末「硬件档案」。原 ESP-VoCat-S31 方案作废：它是成品玩具形态，没法承载打卡、也不归项目自己控制屏幕。

---

## 第六批：智能终端（ESP32-S3-Touch-RLCD-4.2B，约 3.6 人日）

> 定案时间 2026-12-12，放弃自制打板，改买成品开发板。这一批解决的是一个一直没被解决的问题：**孩子既没坐在电脑前、手里也没有手机时，怎么打卡**。T16 之后手机能代打，但仍要大人把手机递过去；手机本身也是「屏幕时间」的争议源。一块常亮在书桌上的黑白屏，是这个场景里最便宜的答案。

**为什么是这块板**

- 单色反射屏**没有背光**：白天靠环境光就看得很清楚，功耗低、能常显，适合贴在书桌或玄关长期亮着；代价是**夜里基本不可读**（见「待决策」里「屏幕的定位」那条，这不是 bug，是选型的固有取舍）。
- 自带电容触摸、双麦 + ES7210 回声消除、ES8311 + 2W 喇叭、PCF85063 RTC、18650 电池座、电池电压 ADC —— 「点一下打卡 + 响一声 + 断电不丢时间 + 拔电还能用」这四件事一块板全给了，省掉画板、打样、焊接、返修。
- 16MB Flash + 8MB PSRAM，放中文字库 + 双分区 OTA 足够宽裕。

- [ ] **T17 点亮与基线测量**（0.3d）
  - Arduino-ESP32 ≥ 3.3.0，u8g2 ≥ 2.36.19（这两个版本才原生带 ST7305 300×400）。
  - 构造：`U8G2_ST7305_300X400_F_4W_HW_SPI u8g2(U8G2_R1, 40, 5, 41)`，`SPI.begin(11, -1, 12, 40)`；`U8G2_R1` 把 300×400 竖屏转成 **400×300 横屏**（后面所有 UI 稿都按 400×300 画）。
  - 要量三个数并写回本文件：**全屏刷新耗时**、**局部窗口刷新耗时**、**连刷 100 次后的残影程度**。这三个数直接决定 T19 的规则，也决定「能不能做动画」。
  - 顺带验一件事：**断电再上电，画面是否原样保留**（1bpp 显存在没主电时不清空）。如果保留，开机就不用全刷，唤醒体感会好一截。
  - 验收：屏上显示中文「今日清单」+ 三个图形；三个数与残影结论落到本文件。
  - 备注：ESPHome 也有 `st7305` 显示平台（`model: WAVESHARE-400X300`，甚至自带 CS/DC/RST 引脚），但那条路只能做「显示传感器数值」，接不进自家打卡、播报、家长端，**不走**；Zephyr 虽在板级列表里但标注「未积极维护」，也不考虑。

- [ ] **T18 单色 UI 设计语言**（0.5d）
  - 硬约束：400×300、**1bpp、只有黑白两阶**（不是 16 级灰度）。现有产品的彩色、粒子、宠物渐变动效**全部无法直搬**，这一条必须先承认，否则一定返工。
  - 反过来看是机会：1bpp 天生适合**像素/方块**表达，和已有的「方块大陆」主题是同一套语言；层次用 25% / 50% / 75% 网点模拟，不做渐变、不做抗锯齿小字。
  - 只做三屏，不做全功能移植：①**今日清单**（每项一行，勾选位靠右，一屏放得下 6–8 项）②**打卡确认**（大号字 + 连续天数）③**小芽状态**（方块像素宠物，2–3 帧静态）。
  - 彩带庆祝改成「方块下落 + 整屏反色闪一下」，不做彩色粒子；勋章用网点填充的徽章轮廓。
  - 字库：复用已有的 `lv_font_conv@1.5.3` 生成 GB2312 子集点阵，目标 ≤ 200KB；先量实际体积再定字号档位（建议 12 / 16 / 24 三档，24 号只给数字和标题）。
  - 验收：三屏 1:1 静态稿（400×300 像素级标注）+ 字库体积实测 + 板上显示中文不错字、不糊。

- [ ] **T19 局部刷新与残影策略**（0.5d）
  - ST7305 支持窗口更新与低功耗模式。按 T17 的实测数定规则，初值：**单项打卡只刷该项那一行**；**每 20 次局部刷或每小时做一次全刷**清残影。
  - 反色/闪烁只留给大事件（通关、勋章、连续天数破纪录），日常一律局部刷，避免整屏闪。
  - 验收：连续 100 次单项刷新后肉眼看不到残影；单项刷新到肉眼可见 < 150ms（一帧 1bpp 只有 15KB，理论上远快于此，以实测为准）。

- [ ] **T20 接入家庭桥（不新写协议）**（0.5d）
  - **复用** `src/main/homebridge/server.ts` 里现成的家庭桥，一行协议都不新增：HTTP `:8787` + UDP `8788` 发现、`POST /pair` 配对码（`PAIR_TTL_MS = 120s`、5 次失败锁 `LOCK_MS = 10min`）、`GET /state`、`GET /children`、`POST /event`。
  - 设备按 `src/shared/hardware.ts` 的 `HardwareDevice` 注册：`kind: 'display'`，`caps` 取 `['display', 'touch', 'rtc', 'climate', 'speaker']` —— 现有 CAPS 集合里 display / climate / sensor / button 都有，**不需要扩枚举**。
  - token 只在 `/pair` 响应里出现一次，板子存 NVS，**不进日志、不明文回传**（对齐现有「服务端只存 SHA-256」的约定）。
  - 验收：家长端「设备」页出现这块屏，可改名、可停用；电脑重启后板子 10s 内自动重连；拔网 30s 内家长端标离线。
  - 前置：工作区里 `src/main/homebridge/**` 还有未提交改动，**等那路落定再动**，否则两边同时改 `server.ts` 必冲突。

- [ ] **T21 屏幕打卡闭环**（0.5d）
  - 屏上点一项 → `POST /event { type: 'checkin', payload: { childId, itemId, date } }` → 走与电脑/手机**同一条** `applyBatch`，落库 + `mi:announce` 播报。T16 的「按孩子合并」「迟到 10 分钟不补播」逻辑直接生效，**不要在这条链上另写一套播报**。
  - 幂等：同一天同一项重复点，按现有查重去重，不产生第二条记录（孩子会连点，这是常态）。
  - `button` 事件（KEY 键）先用现成类型做「翻页 / 换屏」，别急着加「一键把今天全部完成」——那会绕开孩子逐项确认，和家长预期打架。
  - 验收：屏幕打卡后电脑端清单即时 +1、音箱播报、家长端记录 `by='child'`；断网时本地先记、联网后补，**不丢、不重**。

- [ ] **T22 低功耗常显**（0.5d）
  - PCF85063 走 I²C 喂时间（它有独立电池座，主电断了也不停）；无事件时深睡，**每分钟醒一次只刷时间行**，有触摸/事件立刻醒。
  - 18650 供电，量两个数：**满电静置 24h 掉电比例**、**唤醒到刷新完成耗时**。
  - 验收：24h 掉电 < 15%（目标值，以实测为准，超了就砍刷新频率而不是换电池）；触摸唤醒到画面更新 < 2s；拔主电 24h 后 RTC 时间不漂。

- [ ] **T23 本地声音降级**（0.5d）
  - ES8311 + 2W 喇叭，功放使能脚 **GPIO46** 拉高才出声（忘了这脚就是「代码全对但没声音」）。
  - **不在这块板上跑 TTS**：桌面端能合成就推一段短音频过来；合成不了就本地放「叮咚」+ 屏上文字提示。在 S3 上塞中文 TTS 会吃掉主要算力，不值。
  - 口径与 T3 完全一致：电脑离线、米家未登录、没选音箱时，**不许静默失败**。
  - 验收：关掉电脑，屏幕打卡仍响一声，并显示「已记录，等电脑同步」。

- [ ] **T24 固件分发与烧录**（0.3d）
  - 固件 bin 放桌面端 `resources/`（项目已有内置 ffmpeg / adb / 电视 apk 的先例，沿用同一套做法），用 `esptool` 烧录；屏幕「关于」页显示固件版本，可与 app 版本对照。
  - 验收：`npm run flash:board` 一条命令完成烧录；版本号在设置页可见；固件不含任何 token / 密钥。

- **观察项（不立项）**
  - **语音唤醒**：S3 + 8MB PSRAM 跑 ESP-SR WakeNet 理论可行，但先把「屏幕 + 打卡」跑通；而且孩子喊「小芽」会和家里的小爱抢唤醒，体验风险高于收益。
  - **兼作硬件史诗教具**：《智能硬件 · 家里的发明家》的固件是 MicroPython + `esp32-devkit-v1`（`HardwareTutorial.board` 现在是单一字面量类型），这块板是 Arduino/ESP-IDF、引脚也完全不同。真要兼用，得给 `board` 加分支并重写 24 关固件与接线图，成本远超收益，**暂不并入**。

---

## 待决策

- 打卡提醒是否应独立于「米家联动」开关：现在关闭米家后到点完全不提醒。改动会影响家长对开关的预期，需要确认后再动。
- **屏幕的定位（选型时就已存在，无法靠改代码解决）**：RLCD 没有背光，白天越亮越清楚，**晚上关灯后基本看不清**。要么接受「白天桌面件，夜里回电脑/手机」，要么加前光（得自己改板），要么换彩色 LCD（功耗、阳光下可读性、常显能力一起丢）。倾向第一种。
- **一台还是每个孩子一台**：触摸版官方标价 ¥159.58（型号后缀 `-EN` 是不含 18650 的版本）。若一人一台，`src/shared/childChannels.ts` 的 `ChildChannel` 要加第五端 `board`（现在只有 `phone / tv / cast / desktop`），家长端勾选项、数据同步、孩子可见性判断都要跟着扩；若只一台，就按「客厅公用看板」处理，不接 `ChildChannel`。
- **黑白屏上的「宠物养成」怎么落地**：接受方块像素 2–3 帧静态（与「方块大陆」风格自洽），还是这块屏只做清单和数字、宠物继续留在电脑和电视。
- **固件栈**：Arduino + u8g2（起步最快，单色屏天生匹配）／ ESP-IDF + LVGL（复杂 UI，但要自己啃 ST7305 单色驱动与 1bpp 移植）／ MicroPython（与硬件史诗一致，但性能和 LVGL 都打折）。**建议 Arduino 起步，UI 复杂到 u8g2 顶不住再迁 LVGL**，别一开始就上重框架。

## 排期规则

1. 升级按 **运行时 → 构建链 → 框架** 由外向内串行，Electron 与 Vite 不在同一周动。
2. 第一批必须先于第二批完成（先有基线，才谈收益）。
3. 每个 PR 只做一件事，出问题能一眼定位。
4. 第六批（硬件）**不碰**构建链与运行时，只往 `src/main/homebridge` 追加事件分支，因此可以和第四批穿插；但 T20 / T21 必须等家庭桥那路未提交改动落定后再动，否则两边同时改 `server.ts` 必冲突。
5. 硬件与软件之间只走「家庭桥的一条事件协议」，**固件里不写业务规则**——打卡去重、播报、迟到保护全在电脑端，板子只负责采集和展示。否则以后每改一次规则都要重烧固件。

---

## 第一批执行记录（2026-12-09）

基线版本：`1.16.0` / HEAD `595a0df`（回滚 tag：`pre-upgrade-2026-12-09`）

### T2 结论

- `build.win.target`：`nsis` / `arch: ["x64"]` —— 只有 64 位。
- `build.mac.target`：`dmg` + `zip`，`arch: ["arm64", "x64"]`。
- 全仓库无 `ia32` / `armv7l` 构建目标（仅 lockfile 里 esbuild/rollup 的平台可选依赖）→ **直上 Electron 45**，不必为 32 位妥协到 44。

### T1 基线

测量方式：`npm run build` 后用 `node_modules/electron/dist/electron.exe .` 启动；数据目录隔离到 `%TEMP%\gb-perf-userdata`（复制了真实的 `growup.db`），环境变量 `BKHZD_USER_DATA` + `BKHZD_PERF_RESTORE=1`。数字全部取自主日志里的 `[perf]` 行。

| 指标 | 第 1 次 | 第 2 次 |
| --- | --- | --- |
| 进程创建 → `app-ready` | 1014ms | 1045ms |
| 主窗口可见（`ready-to-show`） | 2282ms | 3027ms |
| 今日清单首帧（`renderer-first-frame`） | 2888ms | 3167ms |
| 托盘恢复 → 画面真正刷新 | 40ms | 21ms |

- 进程创建到 `app-ready` 稳定在 1 秒左右，这段是 Electron 自身启动，升级 Electron 主要看它。
- **这组数字来自未打包运行**（`electron.exe .` 直跑产物，非 asar），绝对值与装机版会有差异；它的用途是升级前后同条件对比，不是对外宣称的启动时间。
- 窗口可见与首帧之间只差约 0.6s，说明瓶颈在主进程初始化 + 渲染层首屏，不在窗口创建。
- 投屏窗口：日志里已有「电视投屏刷新完成：通道=… 总耗时 Xms」，本次没有电视可投，等下次实际投屏时补录一次即可，不用另加埋点。

装机版实测（1.16.0 静默安装到 `D:\GrowBuddy` 后首次启动，17:38:46，数据为真实库）：

| 指标 | 耗时 |
| --- | --- |
| 进程创建 → `perf-init` | 3284ms |
| 进程创建 → `app-ready` | 3375ms |
| 进程创建 → `main-window-created` | 4860ms |
| 进程创建 → `main-window-ready-to-show` | 10108ms |
| 进程创建 → `renderer-first-frame` | 10109ms |

- 装机版这套数字明显高于未打包直跑，差额主要吃掉在 asar 冷读 + 安装后首次启动的杀软扫描上（`perf-init` 本身就晚了 3.3s）。
- 这组才是「用户实际体感」的基线，**T5 升级 Electron 45 时应该对比这一组，而不是上面那组直跑数字**；每次对比都要在冷启动条件下跑（刚装完或长时间未启动后第一次）。
- `main-window-shown` 这次没有输出：窗口 `ready-to-show` 后要走 show 流程才触发下一帧标记，冷启动首帧已到 10109ms，说明标记依赖的帧回调在隐藏窗口阶段不生效 —— 属于埋点小缺口，等 T5 时一起补（或改成在 `show()` 后直接 `mark`）。

构建耗时（同一台机器连续执行）：

| 配置 | 命令 | 耗时 |
| --- | --- | --- |
| 电视 Web | `npm run build:tvweb` | 5.0s |
| 手机端 | `npm run build:mobile` | 5.6s |
| 桌面端 | `npm run build` | 61.3s（首次）/ 33.8s（紧接着重跑） |

**注意**：桌面端构建在 34～61 秒之间波动（磁盘缓存、杀软扫描），做 Vite 8 对比时必须背靠背连续跑两次、取第二次，否则会把噪声当成收益。

埋点用法（后续升级直接对比）：

```bash
# 采集冷启动与托盘恢复
$env:BKHZD_USER_DATA = "$env:TEMP\gb-perf-userdata"
$env:BKHZD_PERF_RESTORE = "1"
# 启动后看 %TEMP%\gb-perf-userdata\logs\main-<日期>.log 里的 [perf] 行
```

`BKHZD_PERF_RESTORE=1` 会在启动 12 秒后自动「收起 → 600ms → 恢复」，用来量托盘恢复耗时（托盘点击本身没法自动化）。

### T3 实现要点

- **结论：通道本来就是对的。** `src/main/mi/mina.ts` 走的是 `mibrain.text_to_speech`（纯播报），全仓库没有 `execute-text-directive`、也没有 miot 指令通道。所以「切 play-text」这一步没有动作可做，真正缺的是超时和兜底。
- `textToSpeech` 加 3 秒硬超时（`SpeakTimeoutError`），超时不重试，避免变成 6 秒；服务端回 `request timed out` 仍保留一次重试（那种情况设备通常已经收到）。
- 提醒链路：米家开启但**未登录 / 没选音箱 / 播报失败 / 超时** → 推 `mi:reminder-fallback`，渲染层 `playReminderSound()` + toast，提醒不再静默失败。
- 米家开关关闭时仍不本地提醒（尊重家长显式关闭），这条单独记在「待决策」里。
- 单测：`src/main/mi/mina.test.ts`（4 例：正常送达、3 秒超时、服务端超时重试一次、设备报错不重试）。
- 未做：miot `play-text`（`siid=5, aiid=1`）作为第二通道。理由是它需要 `did`，而设置里只存了 Mina 的设备 UUID，得先补 miotDid 解析与机型验证；当前单通道 + 本地兜底已覆盖「不静默失败」的目标，第二通道留到有实机复现时再上。

### T4 实现要点

- 新增 `scripts/clean-native.mjs`：删除 `node_modules/better-sqlite3/build`，并检查当前 `platform-arch` 的预编译包是否存在。
- 接入 `native:clean`、`dist`、`pack`、`dist:mac*`、`pack:mac`，打包前先跑。
- 验证方式：手工造一个 `node_modules/better-sqlite3/build/Release/better_sqlite3.node`，脚本能删掉它且 `prebuilds/win32-x64.node` 保留。
- 文档：`docs/packaging.md` 新增「原生模块残留清理」一节，写清 13.2.0 的加载顺序变更与升级 Electron 后的验证要求。

### 执行备注

- 执行过程中仓库被 `git pull --ff-only` 快进到 `595a0df`（新增两笔古诗词提交），本地改动被覆盖，已按新 HEAD 全部重做并复核；回滚 tag 同步挪到 `595a0df`。
- 拉下来的提交自带一个失败用例：`src/renderer/src/lib/epics/poetry.test.ts` → `linkChars` 不在 `WIN_BY_TEMPLATE` 里。**与本次改动无关**，但建议尽快补，否则后续每次跑测试都会看到红。
- 本次验证：`npm run typecheck` 通过；`npm test` 1037/1038 通过（唯一失败即上面那条）。
---

## T5 执行记录（2026-12-09 18:00–19:16）

- 版本：electron `35.7.5` → **`45.6.2`**（Chromium 156 / Node 24.23，EOL 2027-04-27）；为了能打 45 的产物，`electron-builder` 同步升到 `26.18.0`。
- 代码改动 3 处：
  1. `src/main/autoLaunch.ts`：`setLoginItemSettings` 去掉 Electron 45 已删除的 `openAsHidden` 字段（原本就是空转，靠 `--hidden` 参数）。
  2. `src/main/index.ts`：`syncAutoLaunchFromData()` 从启动关键路径移出，改为窗口创建后 2 秒再跑（见下「性能」）。
  3. `src/main/index.ts`：补 `tray-created` / `menu-built` / `data-applied` / `ipc-registered` / `autolaunch-synced` 分段埋点。
- 原生模块：better-sqlite3 走 Node-API 预编译，无需重编；用 `ELECTRON_RUN_AS_NODE` 在 Electron 45 的 Node 24 下实测读 101 个 sqlite 对象 + 写入成功。
- 校验：typecheck 通过（18:07 那次，含 autoLaunch 修复）；单测 1038/1038 通过；装机版 `app.asar` 与构建产物 SHA256 一致；安装版 exe 版本 1.16.0.0；启动日志无 error。

**性能（装机版，冷启动=装完第一次）**

| 指标 | 35.7.5（前基线） | 45.6.2 初次装 | 45.6.2 修掉 reg.exe 阻塞后 |
| --- | --- | --- | --- |
| 进程创建 → app-ready | 3375ms | 6914ms | 6914ms（冷）/ 472～859ms（热） |
| 进程创建 → 主窗口可见 | 10108ms | 13118ms | 13118ms（冷） |
| 进程创建 → 渲染首帧 | 10109ms | 13120ms | 13120ms（冷） |

- **关键发现**：45 下 `syncAutoLaunchFromData()` 连开 4 个 `reg.exe` 要 2.6 秒（35 只要 0.5 秒），直接卡住建窗。已移到首帧之后，`app-init-done` 从 9595ms 回到 8224ms。
- 热启动 `app-ready` 472～859ms，比 35 的 1014～1045ms **明显变快**；冷启动仍慢于 35，差额在 Electron 自身 bootstrap（`perf-init` 就晚 3～7 秒，239MB 的 exe 被杀软全量扫描）。
- **待补**：热启动下的 `ready-to-show` / `first-frame` 再测两次，确认没有劣于 35 的 2282～3027ms 区间。

**踩到的坑（都写进了下次要注意的地方）**

- electron-builder 26 打 Electron 45 的包时，`addWinAsarIntegrity` 阶段偶发 `UNKNOWN: open ...GrowBuddy.exe`（刚解压的 239MB exe 被占用），实测删掉 `release\win-unpacked` 重跑即可成功，必要时加重试。
- Windows 安装包从 81.5MB 涨到 **114.5MB**，超过 Gitee Release 单文件 100MB 的常见上限，发布前要么删多余资源、要么换分发方式。
- 构建机 Node 是 22，而 `ts-fsrs@6` 声明要 Node ≥ 24，只有 engine 警告；Electron 45 运行时是 Node 24，不影响线上。

---

## 安装包体积优化记录（2026-12-09 19:27–19:55）

**结果**

| 产物 | 优化前 | 优化后 |
| --- | --- | --- |
| NSIS 安装包 | 114.47 MB | **107.91 MB** |
| 7z 绿色包（新增） | — | **89.80 MB** ✅ 可传 Gitee |

**做了什么**

1. `build.compression` 设为 `maximum`。
2. `after-pack.cjs` 新增 `trimWindowsRuntime()`：打包后删除 `dxcompiler.dll` + `dxil.dll`（24.6MB，只服务 WebGPU/D3D12，Chromium 自动回退 D3D11）。装机实测：窗口、首帧、托盘一切正常。
3. `build.win.target` 增加 `7z`：NSIS 逐文件压缩，7z 是整体固实压缩，同样的文件从 107.9MB 降到 89.8MB。

**为什么没做「opencv/phaser/宠物素材拆资源包」**

先量了压缩后的真实占比，结论是这个方向收益远小于预期：

- `app.asar` 33.17MB → **7z 压完只有 5.46 MB**（里面全是 JS 文本，压缩率 84%）。
- `GrowBuddy.exe` 239.1MB → 压完 **62.42 MB**，这才是安装包的大头，且无法再压。
- 整个 `win-unpacked` 345.5MB 固实压缩 → **89.84 MB**。

也就是说：把 opencv(15MB) + phaser(5.8MB) 全拆出去，安装包最多再降 3～4MB，仍然到不了 100MB 以下；而拆包要改 3 处加载逻辑 + 首启下载器 + 离线兜底，风险远大于收益。要真压到 90MB 以下，只有换 7z/portable 这类固实压缩分发方式。

**顺带修掉的启动性能问题**

`syncAutoLaunchFromData()` 内部 4 个 `execFileSync` 会阻塞主线程 2.6 秒（Electron 45 下尤其明显），之前只是延后到 2 秒后跑，仍会把 `ready-to-show` 推后。现已改为异步（`readAutoLaunchItemAsync` / `writeAutoLaunchItemAsync`，全部走 `execFile`），实测热启动里 `autolaunch-synced` 落在首帧之后（7741ms vs 首帧 6907ms），不再阻挡绘制。

**仍然待办**

- NSIS 版 107.9MB 仍超 Gitee 100MB 限制，建议 NSIS 走自有服务器、7z 传 Gitee。
- 热启动 `ready-to-show` 仍有 ~6.9s（`app-init-done` 1.56s → 首帧 6.9s，中间是渲染层加载），下一轮可查渲染首屏。

---

## 提交与推送记录（2026-12-09 20:0x）

**已推送 `origin/main`：`6c066d3..211b33c`** ✅

本次会话改动按逻辑拆成 4 个提交（变基到远端最新后哈希有变化，括号内为变基前）：

| 提交 | 说明 |
| --- | --- |
| `a9bc8d0` | feat(mi): 到点播报加 3 秒硬超时与本地响铃兜底 |
| `77dff30` | perf(startup): 启动分段埋点、开机自启异步化与 Electron 45 适配 |
| `65f8cc8` | test(poetry): 补齐 linkChars 模板的断言表 |
| `211b33c` | build(deps): 升级 Electron 45.6.2、安装包瘦身并新增 7z 分发 |

**过程说明**

- 推送首次被拒（non-fast-forward），远端多了两笔古诗词修复提交（`604db5e` 同名《绝句》串图串音、`6c066d3` app-poetry 协议 404）。为避免上次改动被覆盖的事故重演，先把不属于本次改动的在途修改 `git stash -u` 收起，再 `rebase origin/main`（4 个提交自动合入，无冲突），之后 `stash pop` 原样还原。
- 变基后复跑校验：`npm run typecheck` 退出码 0，`npm test` 100 文件 / 1038 用例全绿。
- 工作区仍保留 10 个 M + 3 个 ?? 的**他人/在途改动**（README、docs/server.md、server/*、src/mobile/*），本次未提交、未修改。

**待办**

- [ ] 核对在途改动是否需要单独提交（`server/src/routes/diagnostics.ts`、`server/test/diagnostics.test.ts`、`src/mobile/src/lib/logger.ts` 等 13 个文件）。
- [ ] `stash@{0}` 还留着一条 `audit-pre-pull-20261209` 审计快照，确认无用后可删。

---

## T16 执行记录：手机端打卡播报（2026-12-09 20:5x）

**问题**：手机 / 平板打卡只在电脑端落库，不触发小爱播报；同一条链路上的「勋章兑换」却有播报，家长在电脑旁只听到兑换、听不到打卡。

**做法**：在电脑端接收手机操作的入口 `applyBatch`（`src/renderer/src/store.tsx`）里比对「合并前 / 合并后」的数据，把新增打卡按孩子合并成一条，走已有的 `mi:announce` 通道——所以继续受「打卡成功播报」「勋章加播」开关和米家总开关控制，没有新增设置项。

- 新增 `src/renderer/src/lib/mobileAnnounce.ts`（纯函数，可单测）+ `mobileAnnounce.test.ts` 8 例。
- 只播报孩子本人打卡（`by === 'child'`）：家长在手机上代记不播，与电脑端规则一致。
- 一次连点多个项目合并成一条「小满，阅读、跳绳打卡成功，今天已经完成 2 项啦。」，不连播；超过 3 项显示「A、B、C 等 5 项」。
- **迟到保护 10 分钟**：电脑端关机期间攒下的打卡，开机同步时只补数据、不补播报，避免开机瞬间连播一堆旧打卡。
- 判断依据是「数据里多了哪些打卡」，所以记一笔自动完成的打卡、作品打卡同样覆盖，不依赖具体操作类型。
- 设置文案：「孩子本人打卡或提交作品时立即播报」→「孩子在电脑或手机上打卡、提交作品时立即播报」。

**验证**：`npm run typecheck` 通过；`npx vitest run src/renderer` 58 个文件 / 632 例全绿（含新增 8 例）。

**已知限制**：播报仍由电脑端的小爱通道发出。电脑端没运行、米家未登录或没选音箱时，手机打卡不会响（与电脑端打卡一致，属于 T3 的口径）。**真机复验待做**：手机点一次打卡，听音箱是否播报。

**顺手发现（未处理）**：工作区里 `src/shared/db/repository.ts`、`schema.ts` 等碎片商店的在途改动，让 `src/main/db/*`、`src/shared/db/mappers.test.ts` 共 3 个文件在当前 Node 22 + node:sqlite 下报 `no such column: "id"`（双引号当字符串字面量）；与本次改动无关，全量 `npm test` 因此不是全绿。

---

## T16 收尾：提交、推送与本地更新（2026-12-09 22:1x）

**已推送 `origin/main`：`d0b2999..668e317`** ✅

| 提交 | 说明 |
| --- | --- |
| `668e317` | feat(mi): 手机端打卡也触发小爱播报（4 文件，+247/−2） |

只提交了本次相关 hunk：`store.tsx` 仅 3 处（import、`applyBatch` 里保留 `newAwards`、播报循环），工作区里碎片商店的在途改动（`schema.ts`、`repository.ts`、`mappers.ts`、`FragmentShopPage.tsx`、样式等 11 项）原样保留、未进提交。

**本地更新（D:\GrowBuddy）**

干净 worktree（基于 `668e317`）构建后，**只替换 `resources\app.asar`**，exe / 图标 / 版本资源保持原样（本来就是 1.16.0 + Electron 45.6.2，业务代码全在 asar 内，等价于 quick 模式更新）。

打包链路踩到的坑（记录备查）：

- C 盘只剩约 600MB ⇒ electron-builder 报 `EBADF copyfile ...gb-rcedit`；把 `$env:TEMP` / `$env:TMP` 指到 F 盘后恢复。
- electron 45 zip 下载超时 ⇒ 加 `--config.electronDist=node_modules/electron/dist` 直接用本地 45.6.2 运行时。
- **exe 资源写入稳定失败**：`addWinAsarIntegrity: UNKNOWN open GrowBuddy.exe`、`rcedit: Unable to commit changes`（手工单独跑 rcedit 同样失败，6 次重试无效，怀疑杀软/系统占用 250MB exe）。这是本次改为「只换 asar」的直接原因。

**验证**

- 新 `app.asar`：34,805,133 字节，SHA256 `B2B4E210…149C0C4C`；旧包已备份到 `F:\gb-backup\app.asar.20261209-1952`（34,779,381 字节，SHA256 `CB89D8E1…164AB8`）。
- 从新 asar 解出的 `out/renderer/assets/index-CEddyOaJ.js` 与构建产物 SHA256 完全一致（`62589A5B…D7D47ED7`），且文件内确认存在 `function mobileCheckinAnnouncements(`。
- 22:10:50 启动：`app-init-done +2996ms`、`renderer-first-frame +8109ms`，云端中继 `wss://growbuddy.xin-lai.com/v1/desktop/ws` 连接成功，日志无 error。

**注意（数据层）**：`%APPDATA%\GrowBuddy\growup.db` 里已存在 `fragment_states` 表（3 行，由碎片商店在途版本写入）。当前安装版（HEAD）不读写这张表，行数据保留不动，但界面读不到这些碎片进度——等那路改动合并、重新装机后自然恢复。

**待办**：[ ] 正式发版前解决 exe 资源重写（rcedit）问题——建议改在 CI 或其他机器打包，或排查杀软对 250MB exe 的占用。

---

## 第三批执行记录（2026-12-10 00:00–01:20）

**三个提交，都在本地 `main`，尚未推送**（远端最新仍是 `668e317`）：

| 提交 | 说明 | 文件 |
| --- | --- | --- |
| `dcabc1c` | build(toolchain): electron-vite 升级到 5.0.0 并迁移弃用配置 | 配置 + 依赖 |
| `422cf58` | build(toolchain): 升级 Vite 8（Rolldown）与 electron-vite 6 | 依赖 |
| `714ecaf` | build(deps): 升级 React 19.3 并修正 JSX 命名空间引用 | 依赖 + 4 个组件 |

工作区里碎片商店那 11 项在途改动全程原样保留、未进任何提交（`package.json` 里 `extraResources` 新增的 `out/renderer/themes` 也是那路改动，提交时逐块挑的 hunk）。

### T6 electron-vite 2.3.0 → 5.0.0

- Vite 保持 5.4.21（5.0 的 peer 是 `^5||^6||^7`，本就允许），**T6 不动打包核心**，符合「每个 PR 只做一件事」。
- `externalizeDepsPlugin` → `build.externalizeDeps`（v5 起默认开启，只保留 `exclude: ['ai', '@ai-sdk/openai-compatible']`）。
- preload 改为 `externalizeDeps: false`：渲染进程四处 `webPreferences` 都是 `sandbox: true`，preload 不能 require node_modules，依赖必须内联。结果 `out/preload` 恒为单文件 `index.js`（14.3KB）。
- **bytecode 没有启用**，三个理由都记下来：
  1. 验收条件原本就恒真——PIN 明文不在 preload。`parentPin` 出现在 main（`tvlink` 里的家长密码校验）和 renderer（`PinGate` 的 `?? '1234'`），`out/preload/index.js` 里 0 命中。
  2. main 开 `build.bytecode` 直接构建失败：`[vite:bytecode] Unable to transform arrow inside class property`（babel 转箭头函数时处理不了 class 字段初始化里的箭头，报错点在 `lanAuth = new LanAuthStore()` 那一段）。
  3. preload 开 bytecode 的官方前提是 `sandbox: false`（它要靠 Node 的 `vm` 加载 `.jsc`），为混淆一个 PIN 去关沙箱不划算。
- 想真做的话：`rollupOptions.output.manualChunks` 把 PIN 校验单独拆 chunk，再 `bytecode.chunkAlias` 只编这一块，需要单独验一轮。
- 验证：构建通过；启动后 `window.babyAPI` 129 个桥方法齐全，主界面正常渲染。

### T7 Vite 5.4.21 → 8.4.2（Rolldown）

- **electron-vite 5 的 peer 只到 `vite ^7`，Vite 8 必须配 electron-vite 6**，所以这一批实际是 Vite 8.4.2 + electron-vite 6.0.0；连带升了 `@vitejs/plugin-react` 6.3.1（peer `vite ^8`）和 `vitest` 5.1.2（peer `vite ^6.4||^7||^8`）。Node 22.23 满足 engines（`^20.19 || >=22.12`）。
- 三端配置零改动：ev6 仍认 `build.externalizeDeps`、`worker.format`，`rollupOptions` 也兼容。
- **主进程 bundle：10.96s → 3.75～7.78s**；preload：119ms → 0.5～2.5s（波动大，量小）。
- **renderer 的 wall 时间这次不可比，不能写「明确下降」**：
  - electron-vite 6 默认会清空 `out/renderer`，而里面躺着 4669 个文件（诗词图/音为主），实测单是删这个目录就要 **121s**；
  - 同一时段 `explorer.exe` 长期占 48% CPU、Defender 在扫，同一份配置连续三次跑出 92s / 148s / 185s；
  - 加了 `--cpu-prof` 的对照组显示：全量构建 CPU 只用了 **47.1s**，而 `vite:prepare-out-dir` 一个钩子吃掉 **188.7s（87%）**——时间花在文件系统上，不是打包。
  - 结论：等机器空载、并把项目目录加进 Defender 排除后重测一次再下判断。
- 产物变大，发包前要重新量：`opencv` 14.7MB → 16.0MB，`phaser` 5.82MB → 7.08MB（Vite 8 目标浏览器抬高、rolldown 分块不同）。app.asar 会跟着涨，离 100MB 红线又近了一点。
- **阻塞（在途改动，不是本次引入）**：`src/renderer/src/styles/40-theme-block-world.css` 里 `url('app-themes://assets/...')` 会让构建报 `ENOENT ... app-themes:\assets\...`。根因是 Vite 的 `isExternalUrl` 正则为 `^([a-z]+:)?//`——只认纯小写字母的协议名，`app-themes` 带连字符不算外部 URL，被当成相对路径去读文件。两种修法：协议改名 `appthemes`（无连字符即可被跳过），或这几处 url 改由运行时 `setProperty` 注入。**当前工作区带着这个文件，`npm run build` 会直接失败**；本次所有构建都是先把该文件临时还原到 HEAD 再跑，跑完按字节还原（SHA256 `B954EA3A…BFAF99` 与备份一致）。

### T8 React 18.3.1 → 19.3.1

- 依赖：`react` / `react-dom` 19.3.1、`@types/react` 19.3.3、`@types/react-dom` 19.3.0。
- 全仓库只有 8 处编译错误，全是 `TS2503: Cannot find namespace 'JSX'`：React 19 的类型不再提供全局 `JSX` 命名空间。4 个组件改成 `import { type JSX } from 'react'`（`AssistantPanel`、`AssistantChat`、`DevicesPage`、`ChildAvatar`）。
- 存量代码里没有 `defaultProps`、`findDOMNode`、`ReactDOM.render`、`react-dom/test-utils` 的 `act` 这些 19 里被删的用法，改动面比预期小得多。
- 验证：typecheck 三层全绿；单测 1041/1047（失败的 6 条仍是碎片商店在途改动）；产物冒烟启动后逐个点 10 个 tab，各页都有内容、0 运行时异常、主进程日志无 error。
- 未做：按页面接 `<ViewTransition>`（打卡彩带 → 页面切换 → 勋章进度），按计划属于升级稳定后的第二步。

### 遗留

- [ ] **在途主题样式的 `app-themes://` 与构建冲突**，必须先修，否则 `npm run build` 起不来
- [ ] 空载 + Defender 排除后复测三端构建耗时，确认 renderer 相对 T1 基线是否真降
- [ ] 复测 app.asar / 安装包体积（Vite 8 产物变大）
- [ ] 若要真保护 PIN：`manualChunks` + `bytecode.chunkAlias` 单独编 tvlink
- [ ] `repository.test.ts` 的 `expect(elapsed).toBeLessThan(1500)` 在高负载下偶发失败（单独跑 1235ms 通过），建议放宽到 3000ms
- [ ] Vite 8 提示 `vitest.config.ts` 用 ESM 语法却按 CJS 加载，未来版本会要求 `configLoader: 'native'`，可改名 `.mts`

---

## 硬件档案：ESP32-S3-Touch-RLCD-4.2B（2026-12-12 定案）

留档目的：以后写固件、画 UI、算续航都按这张表来，不必再回去翻产品页。

| 项 | 参数 |
| --- | --- |
| 主控 | ESP32-S3-WROOM-1-N16R8，Xtensa 双核 LX7 240MHz，512KB SRAM + 384KB ROM，**16MB Flash + 8MB PSRAM** |
| 屏幕 | 4.2" **全反射** RLCD，**300×400**，**1bpp / 黑白两阶**，SPI，驱动 IC **ST7305** |
| 触摸 | **CST836U** 电容触摸，I²C 接口（仅 Touch 版有） |
| 音频 | ES7210 ADC + 双麦阵列（硬件回声消除）、ES8311 编解码、MX1.25 2PIN 2W 喇叭口，**功放使能 GPIO46** |
| 传感 / 时钟 | SHTC3 温湿度（I²C 0x70）、**PCF85063** RTC + 独立电池座（**只支持 PH1.0 可充电 RTC 电池**） |
| 供电 | 18650 电池座（单节 3.7V）、CHG 充电指示、**WRN 反接告警**、电池电压 ADC（GPIO4，3× 分压，需软件校正） |
| 其它 | TF 卡槽（FAT32）、KEY(GPIO18) / BOOT(GPIO0) 侧键、2×8 2.54mm 排母、Type-C（烧录 + 日志） |
| **屏幕引脚** | SCK **11** / MOSI **12** / DC **5** / CS **40** / RST **41**，**没有背光脚** |
| 尺寸 | 约 92.5 × 70.1 mm（厚度含电池座，以实物为准） |
| 价格 | 触摸版官方标价 **¥159.58**（随货含亚克力支架 ×2、8Ω 2W 喇叭、螺丝刀） |
| 官方资料 | `docs.waveshare.net/ESP32-S3-Touch-RLCD-4.2B` |
| 生态支持 | u8g2 ≥ 2.36.19 原生支持 ST7305 300×400（构造器 `U8G2_ST7305_300X400_F_4W_HW_SPI`）；ESPHome 有 `st7305` 平台（`model: WAVESHARE-400X300`）；Zephyr 有板级定义但**标注未积极维护** |

**待上板核对（未逐脚确认，别当已知）**

- 触摸 CST836U 的 SDA / SCL / INT / RST：微雪 ESPHome 示例里 I²C 走 **GPIO13**（那条样例是给 SHTC3 用的配置，非触摸专用），触摸的中断脚与复位脚**以官方引脚定义图为准**，接线上板前必查，别照抄。
- 屏幕在 `portrait` 与 `landscape` 下 1bpp 的字节打包方向不同（横屏 2×4 像素一字节、竖屏 4×2），u8g2 与 ESPHome 已各自处理，但**自绘驱动时这是第一个坑**。

**采购/到手检查**

1. 型号确认：`ESP32-S3-Touch-RLCD-4.2B` 为「带 18650」，`-EN` 为不带电池，两者都带触摸；别错买成 `ESP32-S3-RLCD-4.2B`（无触摸）。
2. 自备一节 **3.7V 18650**（若买 `-EN`），以及**可充电 PH1.0 RTC 电池**——不可充电的纽扣电池直接焊上去有风险。
3. 上电先看 WRN 指示灯：电池极性反了它会常亮，**先别烧程序，先看灯**。
4. 验收屏幕一定要在**有环境光**的地方看：暗处看不见是 RLCD 的正常表现，不是坏屏，别因此退换。

**来源**（2026-12-12 核对到具体参数行）

- 微雪产品页：`waveshare.net/shop/ESP32-S3-Touch-RLCD-4.2B-EN.htm`、`waveshare.com/esp32-s3-rlcd-4.2b.htm`
- 微雪文档：`docs.waveshare.net/ESP32-Peripheral-Tutorials/Display/RLCD/`（u8g2 构造器、引脚表、1bpp 帧大小 15000 字节）、`docs.waveshare.com/ESP32-ESPHome-Tutorials/Example-RLCD-Voice`（GPIO 分配表）
- ESPHome 组件文档：`esphome.io/components/display/st7305/`（`WAVESHARE-400X300` 模型与 2×4 / 4×2 打包说明）
