# 🧊 智能冰箱厨师 · FridgeChef

![React 19](https://img.shields.io/badge/React-19-61dafb?logo=react&logoColor=white)
![TypeScript 6](https://img.shields.io/badge/TypeScript-6-3178c6?logo=typescript&logoColor=white)
![Vite 8](https://img.shields.io/badge/Vite-8-646cff?logo=vite&logoColor=white)
![Tailwind CSS 4](https://img.shields.io/badge/Tailwind-4-06b6d4?logo=tailwindcss&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-offline--first-10b981)
![Android](https://img.shields.io/badge/Android-Capacitor%208-3ddc84?logo=android&logoColor=white)
![License MIT](https://img.shields.io/badge/license-MIT-10b981)

> **把冰箱里的食材，变成今晚的一桌菜。**
> 一个会「看库存、记保质期、按体检指标点菜、记一日三餐、算营养」的中文智能冰箱管家 —— 支持一句话录入食材，能装成 PWA，也能打包成 Android App。

---

## 📖 简介

**FridgeChef（智能冰箱厨师）** 是一个面向中文家庭场景的冰箱管理与饮食助手。它把「冰箱里有什么」结构化下来，再围绕这份库存，把一天的饮食串成一条闭环：

```
冰箱库存  →  菜谱匹配  →  这餐吃什么（点餐）  →  吃完记日记
    ↑                                                ↓
购物清单  ←  缺料一键加入  ←  营养缺口  ←  体重 / 体检指标曲线
```

与常见的菜谱 App 不同，它的核心不是「菜谱库有多大」，而是**库存与身体指标驱动的决策**：

- 内置 **160 道** 中文家常菜谱，每道都带食材、步骤与营养数据；营养值按《中国食物成分表》第 6 版重算，含钠 / 钾 / 磷 / 嘌呤 / GI 与**每人份**数值
- 录入食材时自动补全**保存方式与保质期**（内置 **199 条**保鲜知识），临期食材在菜谱推荐中被**优先消耗**
- 支持**一句话智能录入**：「今天买了三根黄瓜两盒牛奶还有一斤半排骨」，自动逐项识别意图（采购 / 消耗 / 删除）并抽取结构化食材
- 体检数据（血压 / 血糖 / 血脂 / 尿酸 / eGFR）会转成**确定性的饮食约束**：超标的菜直接不推荐，肾功能异常时明确不给建议，而不是「看着像健康」地乱推；ALT 异常只提示就医
- **餐餐日记 + 体重/指标曲线**：吃了什么、这天心情如何、这周体重和尿酸往哪走，都在同一个 App 里
- 不需要自建后端：静态托管 + 两个 Serverless Functions 就能上线；未登录时数据存在浏览器本地，登录后冰箱库存与健康档案同步到 Supabase

> 项目起源于一个很具体的问题：散装蔬菜、肉类没有条形码，手动录入又慢又烦。所以「一句话录入」和「临期优先」是这套系统的第一等公民。

---

## ✨ 功能特性

### 🧊 冰箱管理
- 按 **9 大分类**（蔬菜 / 肉类 / 海鲜 / 豆制品 / 蛋奶 / 主食 / 水果 / 调料 / 其他）分组展示库存
- 添加、编辑、删除食材；数量支持 `+ / −` 快捷增减（自动识别单位步长，如 `500g` 按 50g 递增）
- **保质期与临期提醒**：可选到期日 + 提前 1/2/3/5/7 天提醒，临期与过期食材高亮标注
- **食材名自动归一**：内置 211 条别名词表，「西红柿 / 蕃茄 / 洋柿子」统一收敛为「番茄」，保证与菜谱对得上
- **保存知识库**：新增食材时按名自动带出保存方式（冷藏 / 冷冻 / 常温 / 阴凉干燥）与建议保质期
- 冰箱页顶部的吉祥物会根据库存状态换表情和文案

### ✍️ 智能录入（LLM 逐项意图抽取）
- 冰箱页点「✍️ 智能录入」，在文本框里写下冰箱里的变化 —— 可以直接打字，也可以点输入法键盘上的 🎤 用**系统自带语音听写**把文字说进去（应用内不再单独申请麦克风权限）
- 一次调用同时完成**逐项意图识别**与**实体抽取**，一段话里可以混着说：
  - `purchase` 采购入库 —— 「买了两斤猪肉和三个西红柿」
  - `consume` 消耗扣减 —— 「用了两个鸡蛋」「猪肉切了一半」
  - `delete` 删除 —— 「把牛奶删掉」
- 数量与单位智能归一：范围取中值（「两三个」→ 2.5），相对量（「一半」→ 比例 0.5），重量单位互转（斤 / 两 / 克 / kg）
- 没提数量也有兜底：采购默认 `1`，消耗给 `0` 并在确认卡片上提示你补填
- **确认卡片二次校对**：分析结果先预览，逐行可改意图 / 名称 / 数量 / 单位 / 分类 / 保质期 / 要扣减或删除的库存条目，点「确认应用」才真正写库
- 每一行都给出**效果预览**（并入 / 新增 / 扣减到多少 / 删除哪一条）；只要有一行还不能应用，「确认应用」按钮就是禁用的
- 采购命中同名同单位库存时并入既有条目，且**只补空缺的保质期，绝不覆盖你已设的值**

### 🍳 菜谱与「今晚吃什么」
- 160 道菜谱，支持菜名 / 食材 / 标签 / 描述多字段搜索与标签筛选
- **模糊匹配算法**：精确匹配 > 去括号匹配 > 包含匹配 > 去量词匹配，逐条计算匹配度
- 排序优先级：**临期食材覆盖数 → 加权匹配分 → 匹配食材总数**
- **「今晚吃什么」智能推荐**：把本地已排好序的候选交给 DeepSeek 挑 3 道并给出理由（匹配了哪些、还缺什么）
- **服务端白名单校验**：LLM 返回的菜谱 ID 必须落在客户端送来的候选列表内，从机制上杜绝「编造菜谱」
- **离线自动降级**：接口不可用时无缝回退到本地匹配结果，不会停在转圈或报错态
- 菜谱详情弹窗展示所需食材（标注 ✓ 已有 / ✗ 缺少）、分步做法与营养数据

### 🍽 点餐：这餐吃什么
- 按 **早餐 / 午餐 / 晚餐 / 加餐** 分别给推荐，默认按当前时间自动猜餐次
- **心情参与推荐**：😴 疲惫优先 25 分钟内出锅的汤 / 粥 / 蒸菜；😢 低落推荐热乎的；😤 烦躁优先免切菜、一锅出；😄 开心可以挑战硬菜
- **推荐排序**：库存匹配率 + 缺料数量（≤2 种优先，库存少时放宽到 3 种，厨房常备调料不算缺料）+ 健康目标（减脂看每人份热量、增肌看蛋白）+ 2 天内临期食材，每道菜都附推荐理由
- 「这餐想吃什么」可以直接写；保存后会一起记进当天的饮食日记
- **体检指标前置过滤**：按你的指标剔除超标的菜（每餐钠 / 碳水 / 嘌呤 + 禁忌标签），被降权的菜会标注原因；点「看依据」可展开对应的膳食指南条目
- **点菜单**：逐道加入 / 移出，实时统计共几道、约多少千卡，可一键保存到日记与历史记录
- 菜单里还缺的食材会列出来，**一键加入购物清单**（带用量与「哪道菜需要」）
- 支持「全部推荐 / 现在就能做 / 差 1 样」三种筛选与分页

### 💪 健康档案与体检约束
- 健康档案：身高 / 体重 / 年龄 / 性别 / 目标（减脂·增肌·维持·健康）/ 活动量 / 饮食忌口
- 基于 **Mifflin-St Jeor** 公式计算基础代谢（BMR）、每日消耗（TDEE）与目标摄入热量
- 训练计划：训练类型 + 按周选择训练日，首页实时显示「今天是训练日 / 休息日」
- **体检数据（10 项）**：收缩压 / 舒张压 / 空腹血糖 / 糖化血红蛋白 / LDL-C / 甘油三酯 / 尿酸 / 肌酐 / eGFR / ALT
- 可直接粘贴体检 App 里的报告文字，**正则抽取指标 → 回填 → 逐项核对**后才参与计算（不做图片 OCR：化验单的单位与小数点读错一次，后面的饮食约束就全错了）
- 约束全部由**确定性规则**判定（不经过模型），按**每人份**而不是整盘：
  - 血压 ≥ 140/90 → 每餐钠 ≤ 700mg；130/85 ~ 140/90 → ≤ 900mg
  - 空腹血糖 ≥ 7.0 或 HbA1c ≥ 6.5 → 每餐碳水 ≤ 60g；临界值 → ≤ 75g
  - 尿酸 ≥ 480 → 每餐嘌呤 ≤ 150mg；420 ~ 480 → ≤ 200mg
  - LDL-C ≥ 3.4 / 甘油三酯 ≥ 1.7 → 避开油炸与肥肉
  - **eGFR < 60 → 不给菜谱推荐**，提示就医或找临床营养师（钾/磷/蛋白限制个体差异太大，宁可不说）
  - ALT ≥ 80 → 提示就医，但不生成饮食约束
- 单道菜超过上限 2 倍 → 不推荐；0.8 ~ 2 倍 → 仍可吃，降权并标注
- **「为什么这样建议」**：内置 20 条膳食指南要点，用本地关键词检索（不引入向量库，离线可用、可解释）

### 📈 体重与指标曲线
- 体重、尿酸、收缩压 / 舒张压、空腹血糖、HbA1c、LDL-C、甘油三酯、肌酐、eGFR、ALT 共 11 条曲线
- 纯 SVG 折线 + 面积渐变，不引图表库；至少两条记录才出图，按日期串联
- 只有在体检卡片上点「保存」才写入当天记录，避免边填边存造成脏数据

### 🍽 餐餐日记
- **月历视图**：有记录的日期打点，点任意日期回看
- 每餐记录：餐次、心情（6 种）、想吃什么、实际吃了什么、一句话备注、**餐盘照片**
- 照片在本地压到约 800px / JPEG 0.72 后再存，避免撑爆 localStorage
- 当天概览：三餐心情一览、体重（与上一条记录对比）、关键指标变化
- 可一键把「今日菜单」写进「吃了什么」；已保存的菜单按日期归档进历史
- 旧版「一天一条心情」的数据会自动迁移成当天午餐记录

### 🥗 营养分析 & 🛒 购物清单
- 按食材分类估算总热量、蛋白质、碳水、脂肪、膳食纤维与维生素 / 矿物质覆盖
- 展示 9 类食材的种类覆盖情况，直观看出饮食结构缺口
- 基于营养缺口生成购物建议，按 **优先 / 建议 / 可选** 三档标注推荐理由，可勾选完成
- 点餐缺的料会单独成组，显示「已买 X/Y」，支持清空

### 📱 多端与离线
- **PWA**：Service Worker 预缓存静态资源，可添加到手机主屏离线使用
- **Android App**：Capacitor 打包，复用同一套 Web 产物
- **账户同步**：Supabase 邮箱注册 / 登录 + Row Level Security；未登录可「跳过登录，离线使用」
- **优雅降级**：Supabase 客户端创建失败或网络异常时自动走离线 mock，本地功能完整可用

---

### 三条关键链路

**智能录入**

```
在冰箱页点「✍️ 智能录入」→ 文本框（打字，或用输入法自带的语音听写）
        → POST /api/llm  { text }
        → DeepSeek 逐项意图 + 实体抽取 (JSON)
        → 确认卡片（逐行可编辑 / 可删行）
        → 确认应用
        → 写库（归一化 + 保质期补全）
```

**点餐与体检约束**

```
健康档案 + 体检指标
        → deriveConstraints()：每餐钠 / 碳水 / 嘌呤上限 + 禁忌标签
        → checkRecipe()：逐道判 ok / warn / block（按每人份）
        → 点餐列表（心情策略 + 库存匹配度排序）
        → 加入菜单 → 缺料进购物清单 / 保存到日记
        → 本地指南检索（retrieveGuidelines）解释「为什么」
```

**数据流**

```
用户操作 → React state → localStorage（立即写入）
                      → Supabase（防抖 1s upsert，仅冰箱 / 健康档案 / 旧版心情字段）
```

> 未登录：仅 localStorage。登录后：拉取云端覆盖本地，之后双写；登出回退本地模式。同步策略为「最后写入胜出」。
>
> 注意：饮食日记、体重/指标记录、点菜单与购物清单目前**只在本机**，不参与云同步（见「已知局限」）。

---

## 🧰 技术栈

| 分类 | 技术 | 说明 |
|------|------|------|
| UI | React 19 | 函数组件 + Hooks，无路由（Tab state 切换） |
| 语言 | TypeScript 6 | `strict` 风格，禁止 `any`（Supabase session 例外） |
| 构建 | Vite 8 | HMR + 快速生产构建；开发期 `/api` 代理到 8888 |
| 样式 | Tailwind CSS 4 | 原子类 + 项目 CSS 变量主题（主色 `#10b981`） |
| 离线 | vite-plugin-pwa 1 | Workbox 预缓存 + Web Manifest |
| 移动端 | Capacitor 8 | Android WebView 封装 |
| 后端服务 | Supabase 2 | 邮箱认证 + `user_data` 表 + RLS |
| LLM | DeepSeek | `deepseek-flash`，负责逐项意图抽取与菜谱推荐 |
| Serverless | Netlify Functions | esbuild 打包 Node 函数（`llm` / `recipe`） |
| 数据加工 | Python | `scripts/rebuild_nutrition.py` 按成分表重算菜谱营养 |
| 代码检查 | Oxlint 1 | React / TypeScript / Oxc 规则 |

---

## 🧠 数据从哪来（全部随应用打包，离线可用）

| 文件 | 内容 | 数量 |
|------|------|------|
| `src/data/recipes.ts` | 菜谱：食材、步骤、标签、营养 | 160 道 |
| `src/data/ingredientNutrition.json` | 常见食材每 100g 的热量、蛋白、碳水、脂肪、纤维、钠、钾、磷、嘌呤、GI | 228 种 |
| `src/data/recipeNutrition.ts` | 按「食材克重 × 成分表」计算的整盘与**每人份**营养（脚本生成，勿手改） | 160 道 |
| `src/data/foodKnowledge.ts` | 保存方式、建议保质期、归一化与到期日助手 | 199 条 |
| `src/data/ingredientAliases.ts` | 食材别名 → 标准名（西红柿 → 番茄） | 211 条 |
| `src/data/dietGuidelines.ts` | 膳食指南要点（本地 RAG 语料） | 20 条 |

> 成分表数据为公开常见值（约值），上线前应人工抽检；指南语料是**要点摘述**而非逐字原文，替换前请对照官方 PDF 核对。
> 所有营养数字都是估算，用于趋势与筛选参考，不构成医学或营养学建议。

---

## 📁 项目结构

```
fridge-chef/
├── src/
│   ├── App.tsx                    # 主应用：认证门禁 + Tab 路由 + 全局状态 + 匹配/营养计算
│   ├── main.tsx                   # React 挂载入口
│   ├── index.css                  # 全局样式 + Tailwind 主题变量 + 餐盘相框
│   ├── types.ts                   # 全局类型（Ingredient / Recipe / HealthProfile / MealLog / HealthMetrics …）
│   ├── env.d.ts                   # 构建期注入的全局常量类型
│   ├── components/
│   │   ├── Auth.tsx               # 登录 / 注册 / 跳过登录
│   │   ├── FridgeTab.tsx          # 冰箱库存管理
│   │   ├── FridgeMascot.tsx       # 冰箱页吉祥物（按库存状态换表情）
│   │   ├── SmartInputModal.tsx    # 智能录入 + 确认卡片
│   │   ├── RecipesTab.tsx         # 菜谱搜索 + 筛选
│   │   ├── TonightSuggest.tsx     # 今晚吃什么（LLM 推荐，含离线降级）
│   │   ├── RecipeModal.tsx        # 菜谱详情弹窗
│   │   ├── HealthTab.tsx          # 健康档案 + 训练计划 + 历史记录
│   │   ├── HealthMetricsCard.tsx  # 体检指标录入 / 报告文字识别 / 约束预览
│   │   ├── TrendCards.tsx         # 体重与指标曲线（SVG）
│   │   ├── OrderSuggest.tsx       # 点餐：心情 + 库存 + 指标过滤 + 菜单
│   │   ├── MealDiary.tsx          # 餐餐日记（月历 + 三餐记录 + 照片）
│   │   ├── PlatePhoto.tsx         # 餐盘相框
│   │   ├── NutritionTab.tsx       # 营养分析
│   │   └── ShoppingTab.tsx        # 购物清单（点餐缺料 + 营养建议）
│   ├── data/
│   │   ├── recipes.ts             # 菜谱数据库（160 道）
│   │   ├── recipeNutrition.ts     # 由脚本生成的每道菜营养
│   │   ├── ingredientNutrition.json # 食材成分表
│   │   ├── foodKnowledge.ts       # 保鲜知识库（199 条）+ 归一化/保质期助手
│   │   ├── ingredientAliases.ts   # 食材别名词表（211 条）
│   │   └── dietGuidelines.ts      # 膳食指南语料（20 条）
│   ├── hooks/
│   │   └── useLocalStorage.ts     # 本地持久化 Hook
│   ├── lib/
│   │   └── supabase.ts            # Supabase 客户端（含离线降级代理）
│   └── utils/
│       ├── apiBase.ts             # API 入口 + JSON POST 助手
│       ├── intakeApi.ts           # 智能录入接口客户端
│       ├── recipeApi.ts           # 菜谱推荐接口客户端
│       ├── matchUtils.ts          # 食材名称模糊匹配
│       ├── quantityUtils.ts       # 数量字符串解析与增减
│       ├── stockQuantity.ts       # 数量归一 + 库存扣减
│       ├── ingredientCategory.ts  # 按名称猜分类
│       ├── dietRules.ts           # 体检指标 → 饮食约束（确定性规则）
│       ├── localRag.ts            # 本地指南检索（关键词加权）
│       ├── moodRecommend.ts       # 心情策略 + 点餐排序
│       ├── reportParse.ts         # 体检报告文字 → 指标（正则）
│       └── imageCompress.ts       # 拍照压缩
├── netlify/
│   ├── functions/
│   │   ├── llm.ts                 # 逐项意图 + 实体抽取
│   │   └── recipe.ts              # 菜谱推荐排序
│   └── lib/
│       └── deepseek.ts            # DeepSeek 调用 + CORS 响应助手
├── public/                        # PWA 图标、favicon、智能录入测试页
├── scripts/
│   ├── gen_icons.py               # 生成 Android 图标
│   └── rebuild_nutrition.py       # 按食材克重重算菜谱营养
├── android/                       # Capacitor Android 工程
├── .trellis/spec/                 # 架构 / 前端 / 开发规范与 ADR
├── netlify.toml                   # Netlify 站点配置
├── capacitor.config.ts            # Capacitor 配置
├── vite.config.ts                 # Vite + PWA 配置
└── package.json
```

---

## 🚀 快速开始

### 环境要求

- **Node.js** 20+
- **npm** 10+
- 可选：[Netlify CLI](https://docs.netlify.com/cli/get-started/)（需要联调智能录入 / 菜谱推荐时）
- 可选：JDK 17+ 与 Android SDK（需要打包 APK 时）

### 安装与运行

```bash
git clone <your-repo-url>
cd fridge-chef
npm install

# 先准备 .env：应用启动时会检查 Supabase 配置，未配置会停在引导页
cp .env.example .env
```

```bash
# 仅前端（http://localhost:5173）
# ⚠️ /api/* 不可用 —— 智能录入与菜谱推荐会降级或失败
npm run dev
```

> **关于 Supabase 环境变量**：Anon key 本来就是公开的，填自己的免费项目即可；不填时应用会显示「需要配置数据库」引导页，而不是直接进入。
> 想体验冰箱管理、菜谱浏览、点餐、日记、营养分析、健康记录，填好 Supabase 后 `npm run dev` 就够了，不需要 DeepSeek 密钥。

需要联调后端接口时，用 Netlify CLI 同时起前端 + Functions：

```bash
netlify dev
# http://localhost:8888，/api/* 由 netlify.toml 的 redirects 转发到 netlify/functions/*
```

### 单独验证智能录入链路

启动 `netlify dev` 后访问 **<http://localhost:8888/intake-test.html>**。

这个独立测试页不依赖登录与库存数据，只跑「文字 → `/api/llm` 意图抽取」一段链路，并打印请求体、HTTP 状态、耗时与原始响应，是排查解析问题最快的入口。也可用 `?api=https://<site>.netlify.app` 覆盖接口地址做跨域调试。

---

## ⚙️ 环境变量

复制 `.env.example` 为 `.env` 并填写。

```bash
cp .env.example .env
```

| 变量 | 作用域 | 是否必需 | 用途 |
|------|--------|---------|------|
| `VITE_SUPABASE_URL` | 构建期（前端） | 页面启动必需 | Supabase 项目 URL；不填会停在配置引导页 |
| `VITE_SUPABASE_ANON_KEY` | 构建期（前端） | 页面启动必需 | Supabase anon key（可公开） |
| `DEEPSEEK_API_KEY` | 服务端 Functions | 智能录入 / 推荐需要 | DeepSeek API Key |
| `DEEPSEEK_MODEL` | 服务端 Functions | 可选 | 覆盖默认模型名（默认 `deepseek-flash`） |
| `VITE_API_BASE` | 构建期（前端） | 仅 Android | 打包 App 时注入的后端绝对地址 |

> ⚠️ **安全**：只有 `VITE_` 前缀的变量会被内联进前端产物，因此**不要**给服务端密钥加 `VITE_` 前缀。`.env` 已在 `.gitignore` 中，切勿提交真实密钥。
>
> 注意 Vite 的 `VITE_API_BASE` 取自 `process.env`，必须用环境变量前缀方式传入，`vite build --define VITE_API_BASE=...` 是无效用法（`--define` 不是 Vite CLI 参数）。

---

## 🗄️ 数据库初始化

不想用云同步可以跳过这一节，跳过登录后应用仍可离线使用。

### 1. 创建 Supabase 项目

访问 [supabase.com](https://supabase.com) 新建项目，在 **Project Settings → API** 找到 URL 与 anon key，填入 `.env`。

### 2. 建表

在 SQL Editor 中执行：

```sql
CREATE TABLE user_data (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  ingredients JSONB DEFAULT '[]'::jsonb,
  health_profile JSONB DEFAULT '{}'::jsonb,
  mood_data JSONB DEFAULT '[]'::jsonb,
  updated_at TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_user_data_user_id ON user_data(user_id);

-- 行级安全：每个用户只能访问自己的数据
ALTER TABLE user_data ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can only see their own data"
  ON user_data
  FOR ALL
  USING (auth.uid() = user_id);

-- 自动维护 updated_at
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = now();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER user_data_updated_at
  BEFORE UPDATE ON user_data
  FOR EACH ROW
  EXECUTE FUNCTION update_updated_at();
```

> `upsert` 依赖 `user_id` 上的唯一约束，请确认已建索引 / 唯一键。
>
> `mood_data` 是旧版「一天一条心情」的字段，现在只用于迁移历史数据；饮食日记、体重与指标记录都还没上云。

---

## 📦 构建与部署

### 生产构建

```bash
npm run build      # tsc -b && vite build → dist/
npm run preview    # 本地预览构建产物
npm run lint       # Oxlint 检查
```

### 部署到 Netlify

`netlify.toml` 已配好构建命令、发布目录与 `/api/*` 重写规则。首次部署需在 Netlify 侧配置环境变量：

```bash
netlify env:set DEEPSEEK_API_KEY "<值>"
netlify env:set VITE_SUPABASE_URL "<值>"
netlify env:set VITE_SUPABASE_ANON_KEY "<值>"

netlify deploy --prod --build
```

部署后冒烟一次 `POST /api/llm` 即可确认 Functions 与密钥都到位。

### 打包 Android APK

App 内的页面 origin 是 `https://localhost`，**相对路径 `/api` 会打到 WebView 自己身上**，所以构建时必须注入线上后端地址：

```bash
# 1) 构建前端并注入后端地址
VITE_API_BASE=https://<your-site>.netlify.app npx vite build

# 2) 校验注入生效（应输出命中的域名）
grep -ro "<your-site>" dist/assets/*.js | head -1

# 3) 同步 web 产物到 Android 工程，然后打包
npx cap sync android
cd android && ./gradlew assembleDebug --no-daemon && cd ..
```

产物位于 `android/app/build/outputs/apk/debug/app-debug.apk`。

```bash
adb install -r android/app/build/outputs/apk/debug/app-debug.apk
```

> **先部署后端再打包**：APK 指向的后端没上线时，App 能打开但所有 `/api/*` 调用都会失败。

---

## 🧪 质量检查

```bash
npm run lint                      # Oxlint：React / TS / Oxc 规则
npm run build                     # TypeScript 全量类型检查 + 生产构建
npx tsc -p tsconfig.netlify.json  # 补检 netlify/**（见下方「已知局限」）
```

提交前建议跑完整流程：

```bash
npm run lint && npm run build
```

### 已知局限

- **`netlify/**` 不在默认类型检查范围内**。`tsconfig.app.json` 只包含 `src`，`tsconfig.node.json` 只包含 `vite.config.ts`，因此 Netlify Functions 的类型错误只在运行时暴露。改动这些文件后必须手动实测，或用上面的 `tsconfig.netlify.json` 补检。
- **`netlify/functions/*.ts` 里的注释是排查记录**，记录了逐项意图的设计取舍与 DeepSeek 的返回体异常行为。改动前请先读注释，不要顺手删除 —— 每一条都对应一次真实故障。
- **日记、体重/指标、点菜单与购物清单只存在本机 localStorage**，不参与云同步；换设备或清缓存会丢。
- **数据同步是「最后写入胜出」**，没有做冲突合并；多设备同时编辑可能互相覆盖。
- **未配置 Supabase 时应用停在配置引导页**（客户端启动阶段就检查环境变量），不是「无配置也能直接进入」。
- **体检指标靠粘贴文字 + 正则识别**，图片 OCR 被有意排除；识别结果必须逐项核对。
- **eGFR < 60 时不提供菜谱推荐**：钾 / 磷 / 蛋白限制个体差异极大，本版本的营养数据尚未通过钾/磷校验，宁可明确不适用也不给建议。
- **营养分析是估算**：菜谱营养按食材克重 × 成分表计算，冰箱库存的营养分析按分类系数粗估，仅用于趋势参考，不作为医学或营养学建议。
- **单组件 300 行上限**：`OrderSuggest.tsx`、`HealthTab.tsx`、`MealDiary.tsx` 等文件已明显超过该约定，后续拆分时请留意。

---

## 🤝 贡献

欢迎 Issue 与 PR。开始之前请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。

提交信息遵循 [Conventional Commits](https://www.conventionalcommits.org/)：

```
feat(recipes): 添加食材模糊匹配功能
fix(auth): 修复登录后数据不同步的问题
refactor(components): 拆分 App.tsx 为独立 Tab 组件
docs: 更新部署说明
```

---

## 📄 开源协议

本项目基于 [MIT License](LICENSE) 开源。

---

## 🙏 致谢

- [React](https://react.dev) · [Vite](https://vite.dev) · [Tailwind CSS](https://tailwindcss.com)
- [Supabase](https://supabase.com) 提供认证与数据存储
- [DeepSeek](https://api-docs.deepseek.com) 提供智能录入的逐项意图抽取与菜谱推荐
- [Netlify](https://www.netlify.com) 提供托管与 Serverless Functions
- [Capacitor](https://capacitorjs.com) 提供 Android 打包能力
- 《中国居民膳食指南（2022）》《成人高血压 / 糖尿病 / 高脂血症食养指南（2023）》《中国高尿酸血症与痛风诊疗指南（2019）》《中国慢性肾脏病营养治疗临床实践指南（2021）》—— 体检约束规则与「看依据」的语料来源
- 《中国食物成分表》第 6 版 —— 食材营养数据参考
