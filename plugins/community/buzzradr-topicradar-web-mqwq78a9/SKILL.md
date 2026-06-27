# BuzzRadr 落地迁移指南（topicRadar-web 仓库）

把已锁定的 BuzzRadr 设计基准（脉冲红主色 + hot 拉开 + `--br-` 前缀 + 全状态 + 暗色）回写到真实仓库。
按顺序执行 5 步；每步独立可验证，建议拆成独立 commit。

仓库根：`/Users/nickz/Documents/1_webApp/TopicRadar/topicRadar-web`
设计系统主文件：`src/features/topic-radar/topic-radar.module.css`

---

## 步骤 1 · token 前缀 `--tr-` → `--br-`（机械重命名）

token 只在 topic-radar feature 内部使用，一条命令完成（含 CSS module + 少量内联 `var(--tr-*)` 的 TSX，如 `MetricStat.tsx`）：

```bash
cd src/features/topic-radar
# 预览将被改的文件
grep -rl -- '--tr-' . | grep -v node_modules
# 执行重命名
grep -rl -- '--tr-' . | grep -v node_modules | xargs perl -pi -e 's/--tr-/--br-/g'
# 验证：应无残留
grep -rn -- '--tr-' . | grep -v node_modules || echo "clean ✓"
```

> 说明：`--tr-` 是 TopicRadar/TrendPulse 的缩写，统一为 `--br-`（BuzzRadr）。
> 这步纯改名，视觉零变化，先单独 commit。

---

## 步骤 2 · 颜色 token：脉冲红主色 + hot 拉开 + 新增 ink/danger

重命名后，`:global(:root)` 块里这几个值改成 BuzzRadr 基准，并**新增** `--br-accent-ink` 和 `--br-danger`：

```css
/* :global(:root) —— 改这几行 + 新增两行 */
--br-accent:      oklch(53% 0.22 25);    /* 品牌正红 · 填充(白字 AA) —— 原 58% 0.18 255 蓝 */
--br-accent-ink:  oklch(47% 0.19 25);    /* 新增 · 品牌红作文字压白底 */
--br-accent-weak: oklch(96% 0.035 25);   /* 原 hue 255 → 25 */
--br-accent-2:    oklch(60% 0.16 300);   /* 冷色副色 · 图表/次级（基本不变）*/
--br-warn:        oklch(75% 0.15 80);    /* 微调，和 hot 拉开 */
--br-hot:         oklch(66% 0.2 48);     /* 突发热点 · 橙红 —— 原 62% 0.2 25，hue 拉到 48 */
--br-danger:      oklch(55% 0.21 14);    /* 新增 · 错误绛红(仅告警) */
```

紧接 `:global(:root){…}` 之后，**新增暗色块**（关键：作用域是 `.dark` 类，匹配 app 现有 next-themes 机制 `html.dark`）：

```css
:global(:root.dark) {
  --br-bg: oklch(17% 0.012 255);
  --br-surface: oklch(21% 0.014 255);
  --br-surface-2: oklch(25% 0.014 255);
  --br-fg: oklch(95% 0.006 255);
  --br-muted: oklch(70% 0.012 255);
  --br-faint: oklch(58% 0.012 255);
  --br-border: oklch(31% 0.012 255);
  --br-border-strong: oklch(40% 0.016 255);
  --br-accent: oklch(60% 0.21 25);
  --br-accent-ink: oklch(76% 0.16 25);
  --br-accent-weak: oklch(34% 0.09 25);
  --br-accent-2: oklch(70% 0.14 300);
  --br-ok: oklch(74% 0.15 150);
  --br-warn: oklch(82% 0.15 80);
  --br-hot: oklch(72% 0.18 48);
  --br-danger: oklch(66% 0.19 14);
  --br-shadow-menu: 0 16px 48px rgb(0 0 0 / 55%);
}
```

> 暗色用 `:global(:root.dark)` 而非 `[data-theme='dark']`——app 的 `src/core/theme/provider.tsx`
> 通过给 `<html>` 加 `.dark` / `.light` class 切换，已有防闪烁 bootstrap，无需另写 toggle。

---

## 步骤 3 · 把「红作文字」的地方改指 `--br-accent-ink`

主色变红后，**红字压白底**需要更暗的 ink 档才达标。把下列「用 accent 作文字色」的地方从 `var(--br-accent)` 改为 `var(--br-accent-ink)`（填充用途保持 `--br-accent` 不动）：

- `topic-radar.module.css` `.chipActive { color: var(--br-accent); }` → `var(--br-accent-ink)`
- `components/ui/MetricStat.tsx`：`tone === 'accent' ? 'var(--br-accent)'` → `'var(--br-accent-ink)'`
- 任何「红色链接 / 红色数字 on 浅底」同理改 ink；按钮实心填充、active 填充保持 `--br-accent`。

---

## 步骤 4 · 补齐交互状态（hover / pressed / disabled / focus / error）

在 `topic-radar.module.css` 对应区块各自追加（已是 `--br-` 前缀）：

```css
/* 按钮 —— 追加在 .radarButton 区块 */
.radarButton:disabled:hover { filter: none; }          /* 禁用态不再亮 */
.radarButton:active:not(:disabled) { transform: translateY(1px); }
.buttonPrimary:active:not(:disabled) { filter: brightness(0.95); }
.buttonSegmented:hover:not(:disabled) { color: var(--br-fg); }
.buttonActive:hover:not(:disabled) { filter: brightness(1.06); }
/* 并给 .radarButton 的 transition 追加 transform .06s */

/* 筛选 chip */
.chip { transition: border-color .12s, color .12s, background .12s, filter .12s; }
.chip:hover:not(:disabled):not(.chipActive) { border-color: var(--br-border-strong); color: var(--br-fg); }
.chip:disabled { cursor: not-allowed; opacity: .5; }
.chipActive:hover:not(:disabled) { filter: brightness(.97); }

/* 分段控件 */
.segmentButton { transition: background .12s, color .12s; }
.segmentButton:hover:not(:disabled):not(.segmentActive) { color: var(--br-fg); background: var(--br-surface-2); }
.segmentButton:disabled { cursor: not-allowed; opacity: .5; }

/* 输入框 */
.radarInput { transition: border-color .12s, background .12s, box-shadow .12s; }
.radarInput::placeholder { color: var(--br-faint); }
.radarInput:hover:not(:disabled):not(:focus) { border-color: var(--br-border-strong); }
.radarInput:focus { box-shadow: 0 0 0 3px color-mix(in oklch, var(--br-accent) 16%, transparent); }
.radarInput:disabled { cursor: not-allowed; opacity: .6; background: var(--br-surface-2); }
.radarInput[aria-invalid='true'] {
  border-color: var(--br-danger);
  background: color-mix(in oklch, var(--br-danger) 7%, var(--br-surface));
}
.radarInput[aria-invalid='true']:focus { box-shadow: 0 0 0 3px color-mix(in oklch, var(--br-danger) 18%, transparent); }
```

> 错误态由 `aria-invalid="true"` 驱动——`RadarInput` 已透传 `...props`，无需改组件。
> 另：把之前蓝版遗留的一处会破暗色的 `.syncRetry:hover { background: rgb(255 255 255 / 55%); }`
> 改为 `background: color-mix(in oklch, currentColor 12%, transparent);`（详见之前的暗色清理）。

---

## 步骤 5 · 品牌文案统一 BuzzRadr

| 文件 | 现在 | 改成 |
|---|---|---|
| `components/SidebarNav.tsx` | `<div class={brandTitle}>选题雷达</div>` | `BuzzRadr`（副标 `内容监控工作台` 保留）|
| `components/TrendPulseRail.tsx` | `热点<b>脉动</b>` + `<div class={ver}>TrendPulse</div>` | `Buzz<b>Radr</b>` + `实时热点雷达` |
| `components/DesignSystemPreview.tsx` | `<h1>TopicRadar 设计系统预览</h1>` | `BuzzRadr 设计系统预览` |
| `app/[locale]/(topic-radar)/radar/design-system/page.tsx` | `title: 'TopicRadar Design System'` | `'BuzzRadr Design System'` |

频道名（`AI 脉动` / `财经脉动`）属于频道层级，按既定品牌分层**保留不动**；登录后的「我的雷达 / My Radars」也保留。
可选：把 `TrendPulseRail.tsx` 文件名 + 组件名（`TrendPulseShell`/`TrendPulseRail`）改为 `BuzzRadrRail` 等，纯命名整洁，非必须。

---

## 验证

```bash
pnpm dev   # 或项目实际命令
# 访问 /zh/radar/design-system —— 确认：
#  ① 主色为正红、🔥热度为橙红，两者可区分
#  ② 顶部 BuzzRadr 品牌名 + 呼吸 logo
#  ③ 切换 html.dark 整个雷达面跟随变暗（不只是预览页）
#  ④ 按钮/chip/输入框的 hover/pressed/disabled/error 表现正常
```

参考成品：本项目 Design Files 里的 `buzzradr-design-system.html`（基准）、`hot.html` / `radar.html`（两页应用效果）。

---

## 只读审计补充 · 2026-06-27

我对真实仓库做了一次只读核对：当前状态已经不是初始待迁移态，主体迁移已经落过一大半。下一刀不要再从头跑整套脚本，重点做收尾。

### 已经落地的部分

- `src/features/topic-radar/topic-radar.module.css` 已经完成 `--tr-` → `--br-`，并有 `--br-accent` / `--br-accent-ink` / `--br-danger`。
- 同一个 CSS 文件底部已经追加 `:global(:root.dark)`，作用域匹配 next-themes 的 `html.dark`。
- 交互状态也已经追加：按钮 pressed / disabled hover、chip hover / disabled、segmented hover、input hover / focus / disabled / error。
- `components/ui/MetricStat.tsx` 里的 `tone === 'accent'` 已经改成 `var(--br-accent-ink)`。
- `components/SidebarNav.tsx` 可见品牌已经是 `BuzzRadr`，副标仍是 `内容监控工作台`。
- `components/TrendPulseRail.tsx` 左侧可见品牌已经是 `BuzzRadr` + `实时热点雷达`。
- `components/DesignSystemPreview.tsx` 标题已经是 `BuzzRadr 设计系统预览`。
- `app/[locale]/(topic-radar)/radar/design-system/page.tsx` metadata title 已经是 `BuzzRadr Design System`。

### 还需要收尾的部分

#### 1. 公开面 metadata 仍有 TrendPulse / TopicRadar

这些是用户和 SEO 会看到的，建议统一改到 BuzzRadr：

```bash
rg -n "TrendPulse|TopicRadar|选题雷达|热点脉动" \
  src/app \
  src/features/topic-radar/components \
  src/config/locale/messages
```

优先处理：

- `src/app/[locale]/(public-hot)/hot/page.tsx`
  - `AI 脉动 · TrendPulse` → `AI 脉动 · BuzzRadr`
  - description 里的 `TrendPulse` → `BuzzRadr`
- `src/app/[locale]/(public-hot)/hot/finance/page.tsx`
  - `财经脉动 · TrendPulse` → `财经脉动 · BuzzRadr`
- `src/app/[locale]/(public-hot)/hot/status/page.tsx`
  - `数据覆盖与新鲜度 · TrendPulse` → `数据覆盖与新鲜度 · BuzzRadr`
- `src/app/[locale]/(public-hot)/hot/access/page.tsx`
  - `信号接口 · TrendPulse` → `信号接口 · BuzzRadr`
- `src/app/[locale]/(public-hot)/hot/[topicId]/page.tsx`
  - `热点不存在 · TrendPulse` → `热点不存在 · BuzzRadr`
  - `${data.topic.title} · TrendPulse` → `${data.topic.title} · BuzzRadr`
- `src/app/[locale]/(topic-radar)/radar/page.tsx`
  - `选题雷达 · 内容监控工作台` → `BuzzRadr · 内容监控工作台`
- `src/app/openapi.yaml/route.ts`
  - OpenAPI title / description 里的 `TopicRadar` → `BuzzRadr`
- `src/app/api/public/hot/rss/route.ts`
  - RSS title / description 里的 `TopicRadar` → `BuzzRadr`
- `src/app/api/public/hot/daily/route.ts`
  - daily title 里的 `TopicRadar` → `BuzzRadr`

不要把这一步扩成旧频道重构。只读审计还扫到：

- `src/app/[locale]/(public-hot)/hot/jobs/page.tsx`
- `src/app/[locale]/(public-hot)/hot/world-cup-2026/page.tsx`

按既定公开面分层，jobs / world-cup 不是当前公开频道主线；它们更适合在「退休路由 301/404」那一刀里处理，不建议混进这次品牌收尾 PR。

#### 2. `TrendPulseRail.tsx` 还有用户可达的 aria label

组件名 / 文件名可以先不动，但 aria label 是用户可达文案，建议改：

```tsx
aria-label="TrendPulse channels"  -> aria-label="BuzzRadr channels"
aria-label="TrendPulse access"    -> aria-label="BuzzRadr access"
aria-label="TrendPulse workspace" -> aria-label="BuzzRadr workspace"
```

同类可达 aria 还包括：

```tsx
// src/features/topic-radar/components/TopbarTabs.tsx
aria-label="TopicRadar views" -> aria-label="BuzzRadr views"
```

不要在同一 PR 里强行重命名 `TrendPulseShell` / `TrendPulseRail` 类型和文件名；那是纯内部命名清理，容易把 diff 放大。

#### 2.5. 公开面正文里的「热点脉动」逐条人工审

`PublicHotAccessPage.tsx` / `PublicHotPage.tsx` / `PublicHotFinancePage.tsx` 仍有「热点脉动」正文。这里不要机械全局替换：

- 如果它指产品名，改成 `BuzzRadr` 或 `BuzzRadr 热点信号`。
- 如果它指频道层级或页面概念，保留 `AI 脉动` / `财经脉动`。
- `热点脉动 Skill` 这类旧产品名表达建议改成 `BuzzRadr Skill` 或 `BuzzRadr 信号 Skill`。

#### 3. `public-hot.module.css` 的红色文字要补 `--br-accent-ink`

`topic-radar.module.css` 里已经补了 `--br-accent-ink`，但公开面 CSS 还有不少浅底红字仍写 `color: var(--br-accent)`：

```bash
rg -n "color: var\\(--br-accent\\)" src/features/topic-radar/public-hot.module.css
```

处理原则：

- `background` / `border-color` / `outline` / `box-shadow` 继续用 `--br-accent`。
- 纯文字色、浅底 chip 文案、badge 文案、链接文案：改成 `color: var(--br-accent-ink)`。
- `color-mix(... var(--br-accent) ... var(--br-muted))` 这类混合色逐个看，不要机械替换。

#### 4. 这些残留先不要动

以下属于内部类型名、测试名、历史 provider、管理后台文案或旧文档，建议先不放进这次视觉/品牌 PR，避免把范围扩大：

- `TopicRadarRuntimeConfig`、`TopicRadarUserConfig`、`TopicRadarAdminActionResult` 等 TS 类型名。
- `server/*` 里的 `TopicRadar Demo` / repository log / fallback provider。
- `src/config/locale/messages/*/admin/*` 里的 TopicRadar 管理后台项。
- `FREE_VALIDATION.md`。
- `TrendPulseShell` / `TrendPulseRail` 组件名和文件名。
- `/hot/jobs`、`/hot/world-cup-2026` 这类旧公开路由；放到退休路由 PR 里统一 301/404。

### 建议下一步 commit

做一个小 PR / commit，只包含：

1. public-hot / radar metadata 改 BuzzRadr。
2. `TrendPulseRail.tsx` / `TopbarTabs.tsx` 的 aria label 改 BuzzRadr。
3. 公开面正文里的旧「热点脉动」产品名表达人工审一遍。
4. `public-hot.module.css` 中明确是文字色的 `color: var(--br-accent)` 改 `--br-accent-ink`。

验证命令：

```bash
rg -n "TrendPulse|TopicRadar|选题雷达" src/app src/features/topic-radar/components
rg -n "color: var\\(--br-accent\\)" src/features/topic-radar/public-hot.module.css
pnpm lint
pnpm test -- --runInBand src/features/topic-radar
```

## Provenance

Formalized by Open Design from candidate 120012de-a2ab-4e3e-90ac-4d0c34341c4b.
