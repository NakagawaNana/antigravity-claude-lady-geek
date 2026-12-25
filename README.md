# Claude 大小姐 · Geek (Antigravity UI Theme)

一个 **午夜丝绒沙龙（Midnight Velvet Salon）** 风格的 [Google Antigravity](https://antigravity.google) 自定义主题插件，以 **Claude 大小姐** 暖陶橘与香槟金配色为核心，融合 13 个 16-bit 像素小场景、9 种原图配饰浮动气泡与维多利亚沙龙书桌。

---

## ✨ Features / 特色

- **午夜丝绒沙龙配色**：主背景 `#16141d`、卡片 `#1f1c29`、侧栏 `#121018`，搭配暖陶橘主色（`#e08658`）与香槟金/丝绒玫瑰点缀，所有对比度均通过 WCAG AA 校验。
- **Home 壁纸（`assets/claude-lady-home.png`）**：点阵星光 + 纤细星环 + 上半部居中坐姿 Claude 大小姐与奶油小猫。
- **Chat 动态背景（`assets/claude-lady-chat.svg`）**：
  - 收录全部 **13 个 16-bit 像素小场景**（`coding`、`reading`、`thinking`、`celebrating`、`baking`、`tea_time`、`picnic`、`napping`、`rainy_window`、`cat_buddy`、`coffee`、`writing`、`annoyed`），左右留白慢速错峰轮播（同一时刻展示 2 个）。
  - 内置 **9 种原图像素配饰浮动气泡**（五瓣花朵、奶油猫猫头、红茶瓷杯、星花典籍、缎带蝴蝶结、黄铜地球仪、精装书堆、羽毛笔、四角星芒），完整支持 `prefers-reduced-motion`。
- **输入框上方沙龙书桌（`assets/claude-lady-column.svg`）**：黄铜台灯、精装书堆、桃粉玫瑰盆栽、草莓奶油蛋糕、冒热气的 Claude 星花茶杯、奶油小猫摆件与右侧微动态抱猫 Claude 大小姐。

---

## 📦 Installation / 安装方式

1. 将本仓库复制到 Antigravity 全局插件目录：
   - **Windows (PowerShell)**:
     ```powershell
     git clone https://github.com/NakagawaNana/antigravity-claude-lady-geek.git "$HOME\.gemini\config\plugins\claude-lady-geek"
     ```
   - **macOS / Linux**:
     ```bash
     git clone https://github.com/NakagawaNana/antigravity-claude-lady-geek.git ~/.gemini/config/plugins/claude-lady-geek
     ```
2. 在 Antigravity 中打开 **Settings > Appearance > Preset**，选择 **`Claude 大小姐 · Geek`**。
