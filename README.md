# 主题选择器（Theme Config）

一个集主题预览、应用、自定义与导出为一体的前端单页工具。内置多套主题，支持在不影响其它主题卡片展示的前提下切换整页主题样式，并提供“测试模式”验证样式隔离。

## 功能特性
- 主题浏览与应用：卡片分区展示；点击“预览/应用”或直接点击卡片切换主题
- 样式隔离：切换主题仅影响页面级样式，卡片颜色保持独立不变
- 自定义主题：主色/辅色/背景/文字/边框可调；支持重置与本地持久化
- 导出配置：将自定义主题导出为 JSON（复制或下载）
- 测试模式：内置隔离与 CSS 变量测试，可视化结果与日志

## 目录结构
```
./
├─ theme-selector.html      # 主应用（样式、模板、逻辑与测试工具）
├─ THEME_ISOLATION_FIX.md   # 主题隔离修复原理与说明
└─ README.md                # 使用说明（本文件）
```

## 快速开始
1. 用浏览器打开 `theme-selector.html`（推荐使用本地静态服务器或直接双击）
2. 使用顶部控制面板浏览/筛选主题，点击卡片或“应用”按钮切换主题
3. 主题隔离默认启用：应用主题时只影响页面，不改变其它卡片颜色

## 使用说明
- 控制面板
  - 简洁视图：折叠其它分区，仅显示热门主题
  - 自定义主题：打开右侧抽屼设置颜色，点击“应用主题”生效
  - 导出主题：导出当前自定义配置（JSON）
  - 随机主题：随机切换一个主题
  - 重置主题：恢复默认主题（现代简约）
  - 测试模式：切换到测试视图

- 测试模式
  - 开启：点击“测试模式”按钮
  - 能力：运行“隔离测试”“CSS 变量测试”或“一键全部测试”，并可清空结果
  - 展示：绿色为通过（PASS），红色为失败（FAIL），右侧日志实时展示

- 自定义与导出
  - 可调颜色：主色、辅色、背景、文字、边框
  - 持久化：配置保存至 LocalStorage（键名 `customColors`）
  - 导出：复制 JSON 或下载为 `custom-theme-<timestamp>.json`

## 本地存储键位
- `selectedTheme`：当前主题名（如 `modern`）
- `themeTimestamp`：保存时间戳
- `customColors`：自定义颜色对象

## 技术说明
- 页面主题类名使用 `page-theme-<name>`（如 `page-theme-modern`）
  - 仅影响页面级变量（如 `--primary-color`、`--secondary-color` 等）
  - 避免与卡片样式类（如 `.theme-modern .preview-*`）冲突
- 主题卡片隔离
  - 卡片使用硬编码/局部样式与 `isolation: isolate`，不依赖页面级变量
  - 切换主题不改变其它卡片预览色
- 动态样式管理
  - 通过 `style#theme-variables-style` 节点写入页面级 CSS 变量

## 关键方法（位于 `theme-selector.html` 中的 JS）
- `switchTheme(theme)`：切换主题（设置 `page-theme-*`、更新 Demo、保存状态）
- `updateCSSVariables(theme)`：更新页面级 CSS 变量（并保持卡片隔离）
- `preserveThemeCardStyles()`：确保卡片样式不被全局变量影响
- 测试：`testThemeCardIsolation()`、`testCSSVariableIsolation()`、`runAllTests()`

## FAQ
- 切换主题后卡片颜色也变了？请确认 `body` 使用的是 `page-theme-*` 类名（项目已统一）
- 自定义颜色没保存？检查是否处于无痕模式或浏览器禁用了 LocalStorage
- 复制/下载导出失败？某些环境需 HTTPS 或本地服务器，建议使用本地静态服务

## 许可
本项目为示例用途，您可自由修改与使用。
