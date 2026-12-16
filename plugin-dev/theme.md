---
title: 主题与皮肤
---

# 主题与皮肤

这一页写给**做皮肤的人**：怎么用宿主 token、语义钩子类和插件能力做一套外观，而不把界面改坏。

> 只想换现成主题：见 [主题与外观](/guide/themes)。这里讲的是开发侧。

## 1. 宿主怎么换肤

Notrat 的外观由 `<html>` 上的两个类 + 一组 CSS 变量决定：

| 类 | 含义 |
| --- | --- |
| `theme-<id>` | 主题：`minimalist` / `sunset` / `violet` / `midnight` / `sakura` / `custom` |
| `dark` | 暗色档（与主题正交，每套主题都有浅 / 深两档） |

- 内置主题 token 在 `src/styles/index.css` 的 `:root.theme-<id>` 与 `:root.theme-<id>.dark` 块里。
- 调色板自定义主题（`theme-custom`）没有静态块：`src/utils/customTheme.ts` 从用户选的颜色算出整套 token，以**行内变量**写到 `<html>` 上。
- 用户选择存 `localStorage`：`notrat-theme-style` / `notrat-dark-mode` / `notrat-custom-theme-color`。

**不要另起一套颜色变量**——覆盖/扩展宿主 token，浅深两档才会一起生效。

## 2. Token 参考

30 个主题 token（与 `CUSTOM_THEME_TOKEN_KEYS` 一一对应）：

```
--background  --foreground
--sidebar-background  --sidebar-foreground  --sidebar-border
--primary  --primary-1 … --primary-10  --primary-foreground
--card  --popover  --secondary  --muted  --accent
--border  --input  --ring
--accent-color  --accent-hover  --accent-muted  --accent-subtle
--shadow-glow
```

**值格式有三种，混用会静默失效：**

| token | 格式 | 消费方式 |
| --- | --- | --- |
| `--accent-color` / `--accent-hover` | `#rrggbb` | 直接当颜色值用 |
| `--accent-muted` / `--accent-subtle` | `rgb(r g b / a)` | 直接当背景 / 阴影 |
| 其余颜色 token | `"H S% L%"`（**不带 `hsl()`**） | Tailwind `hsl(var(--x))` |

字号 / 行高 / 间距 / 动效也有 token（`--font-size-*`、`--line-height-*`、`--duration-*`、`--ease-*`）。

## 3. 语义钩子类

宿主在关键容器上挂了稳定类名，别依赖构建生成的短类名或内联样式：

| 类 | 位置 |
| --- | --- |
| `.notrat-welcome-home` / `.notrat-welcome-input` | 欢迎屏、欢迎屏输入框 |
| `.notrat-sidebar` / `.notrat-sidebar-input` | AI 侧栏、输入区 |
| `.notrat-editor-root` / `.notrat-filetree` | 编辑器主区、文件树 |
| `.activity-bar` / `.status-bar-shell` | 活动栏、状态栏 |
| `.notrat-plugin-slot-<location>` | 插件面板槽位（`sidebar-toolbar` / `right-panel` / `editor-tabs` / `editor-header` / `outline` / `messages-top` …） |
| `.notrat-plugin-panel` / `.notrat-plugin-panel-<pluginId>` | 插件面板外壳 |
| `.notrat-plugin-page` / `.notrat-plugin-float-window` | 整页插件 / 独立插件窗口 |
| `.notrat-corner-notify` / `.notrat-global-dialog` | 角落通知、全局对话框 |

完整表在 `src/shared/uiSlots.ts`（DIY / AI `slot_set_style` 共用）。

## 4. 三种做皮肤的方式

### 4.1 用户级：自定义 CSS（最快）

先打开 **设置 → 开发者页顶部的「开发者模式」**（默认关闭，仅本机）。
普通用户看不到高级自定义，权限与之前一致；开发者模式是这一整套的入口。

然后在「高级自定义」里：任意选择器 / 属性，实时注入 `<style id="notrat-custom-css">`，存 `localStorage: notrat-custom-css-v1`，仅本机。同一处的「完全自定义（任意 CSS/属性）」开关还会解除 Slot 覆盖的逐属性白名单。

```css
.notrat-sidebar {
  background:
    radial-gradient(1200px 600px at 100% -10%, #f6ead7 0%, transparent 60%),
    #fbf7f0 !important;
  border-left: 1px solid rgba(138, 97, 39, 0.18) !important;
}
.dark .notrat-sidebar {
  background: #141210 !important;
}
```

同一处的「完全自定义（任意 CSS/属性）」开关还会解除 Slot 覆盖的逐属性白名单。

### 4.2 插件级：`domHooks`（声明式，可分发）

```jsonc
"contributions": {
  "permissions": { "dom": [".notrat-sidebar"] },
  "domHooks": [
    {
      "id": "warm-sidebar",
      "type": "style",
      "selector": ".notrat-sidebar",
      "value": { "background": "#fbf7f0", "border-left-color": "rgba(138,97,39,.18)" }
    }
  ]
}
```

默认只允许槽位表选择器 + 观感属性白名单；用户打开「完全自定义」后（1.3.9+）任意选择器 / 属性都行。插件禁用 / 卸载或用户关总闸即还原。

### 4.3 插件级：面板组件自己注入 `<style>`（整页皮肤）

插件面板组件跑在宿主渲染进程里，可以挂载时 `document.head.appendChild(<style>)`、卸载时移除：

```tsx
import { useEffect } from "react";

const SKIN = `
  .notrat-sidebar { background: #fbf7f0 !important; }
  .notrat-editor-root { background: #fffdf9 !important; }
`;

export default function MySkinPanel() {
  useEffect(() => {
    const el = document.createElement("style");
    el.id = "my-skin";
    el.textContent = SKIN;
    document.head.appendChild(el);
    return () => el.remove();
  }, []);
  return <div>皮肤已启用（关闭本面板即还原）</div>;
}
```

面板卸载皮肤就消失——要常驻就放在常驻位置（`sidebar-input` / `right-panel`），或改用 `domHooks`。

::: tip 目前没有 themes 清单字段
manifest 的 `type: "theme"` 只是分类标签，不是运行时的主题包格式。做成市场条目就按普通插件分发，用 4.2 / 4.3 落地。
:::

### 4.4 插件级：`contributions.themes`（声明式主题卡）

在 manifest 里声明主题，客户端会把它追加到 **设置 → 外观 → 全部主题**：

```jsonc
"contributions": {
  "themes": [{
    "id": "warm-paper",
    "name": { "zh": "暖纸", "en": "Warm Paper" },
    "previewFile": "preview.webp",
    "light": { "--background": "40 40% 98%", "--accent-color": "#8a6127" },
    "dark": { "--background": "30 12% 10%" }
  }]
}
```

- 选中后点任意内置主题或「恢复默认（极简）」即可切回；插件禁用 / 卸载自动回落。
- token 只接受宿主主题 token 名单；值格式见第 2 节。不允许 `url()` / `javascript:` / `@import` / 分号大括号尖括号。
- 深色档缺省沿用 light；没有预览图时用 token 自动画迷你预览。

## 5. 改坏了怎么回来

| 出口 | 行为 |
| --- | --- |
| `Notrat.exe --safe-mode` | 跳过**全部** DIY 覆盖：自定义 CSS / Slot 样式 / 组件覆盖 / 插件界面样式 |
| 托盘右键 →「以安全模式重启（跳过 DIY 覆盖）」 | 同上；**仅开发者模式显示** |
| 设置 → DIY → 高级自定义 →「以安全模式重启」 | 同上，图形入口 |
| 插件箱「关闭插件界面样式改动」 | 只停插件 `domHooks` |
| 禁用 / 卸载插件 | 该插件注入的样式立即移除 |

**组件黑名单始终锁定**：`App.tsx` / 认证 / 登录 / 设置 / 权限 / 强制更新等组件不能被覆盖，高级自定义也不解锁。

## 6. 踩坑清单

1. **颜色写死**：只写浅色值，暗色档会刺眼；要么用 token，要么补 `.dark`。
2. **token 格式混用**：`--accent-color` 要 hex；三元组 token 不要套 `hsl()`；`--accent-muted` 是 `rgb()` 字符串。
3. **别碰编辑器测量**：`.ProseMirror` / `.cm-editor` / `textarea` 上写 `display / visibility / transform / contain / filter / pointer-events: none` 会让输入与块拖拽失效；`backdrop-filter`、`transition: all` 会造成击键卡顿。
4. **选择器要稳定**：用第 3 节的语义钩子类。
5. **`!important` 要节制**：宿主大量用 Tailwind 原子类，必要时再加，别全局 `* { … !important }`。
6. **独立窗口**：插件窗口 / 悬浮便签是独立窗口，不共享主窗口的 `<style>` 注入；要一起换肤就让插件窗口自己注入。
7. **性能**：大面积模糊、全屏动画、`filter: blur()` 会拖慢输入；优先用半透明背景色。

## 7. 相关

- [主题与外观（用户向）](/guide/themes)
- [面板与界面扩展](/plugin-dev/panels) · [manifest 清单参考](/plugin-dev/manifest)
- [插件开发总览](/plugin-dev/)
