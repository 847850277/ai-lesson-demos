# AI 原理小课 · 互动动画演示（GitHub Pages）

本仓库托管《AI 原理小课》系列配套的纯静态交互动画页面（零外部依赖，可离线打开），通过 GitHub Actions 自动部署到 GitHub Pages 项目站点（与个人主站互不冲突）。

## 当前上线页面

1. **首页入口**：`index.html`（按系列期数组织，全部支持 2D / 3D 双版本自由选择）
2. **第 05 期正片配套（滑动窗口逐格算）**
   - 2D 平面版：`digit-window.html`
   - 3D 立体版：`digit-window-3d.html`（28×28 立体笔画浮雕 + 悬浮 3×3 金色扫描棱镜 + 26×26 正上负下特征地形）
3. **第 07 期概念加餐（为什么能把一排数字画成箭头？）**
   - 2D 平面版：`numbers-to-arrows.html`（奶茶配方点→箭头、贴地 `[1, 0]` 影子 + 方格纸旋转 `36.87°` 不变性、调音台 9 个亮度推子）
   - 3D 立体版：`numbers-to-arrows-3d.html`（3D 配方 `[茶, 奶, 糖]` 射线、3D 零分玻璃墙 + 水平/俯仰三维刚体旋转、3×3 立体推子柱阵与 9 维方向仪表）
4. **第 07 期正片配套（点积互动）**
   - 2D 平面版：`dot-product.html`
   - 3D 立体版：`dot-product-3d.html`（3D 空间箭头 + 零分墙 + 等分圆锥、3D 九格积木板、3D 购物高塔）
4. **第 08 期原理预习（离散差分：从亮度地形看斜率）**
   - 2D 平面版：`discrete-difference.html`（可编辑像素山坡 + 差分尺慢动作扫描 + 真实 Chelsea 小猫横向 / 纵向剖面 + 平移演示）
   - 3D 立体版：`discrete-difference-3d.html`（可旋转缩放的亮度地形 + 平面灰度到 3D 海拔的平滑立起滑块 + 探测框取样与着色差分响应）
   - 两版均为离线零依赖单文件，保留第七期鼻梁 `1251 / 0`、内眼角 `+255`、瞳孔边缘 `−286` 的精确原像素数据。
5. **第 20 期配套 / 选学拓展（9 个权重怎样学）**
   - 2D 平面版：`learning-nine-weights.html`
   - 3D 立体版：`learning-nine-weights-3d.html`（9 根权重柱在玻璃零平面上下生长 + 得分/目标误差柱 + 误差曲线）

## 访问地址

由于个人主站已绑定自定义域名 `zhengpengde.vip`，本项目站点自动挂载在其子路径下（访问 `https://847850277.github.io/ai-lesson-demos/` 也会自动跳转）：

- 首页：https://zhengpengde.vip/ai-lesson-demos/
- 第 05 期 · 滑动窗口（2D）：https://zhengpengde.vip/ai-lesson-demos/digit-window.html
- 第 05 期 · 滑动窗口（3D）：https://zhengpengde.vip/ai-lesson-demos/digit-window-3d.html
- 第 07 期加餐 · 数字变箭头（2D）：https://zhengpengde.vip/ai-lesson-demos/numbers-to-arrows.html
- 第 07 期加餐 · 数字变箭头（3D）：https://zhengpengde.vip/ai-lesson-demos/numbers-to-arrows-3d.html
- 第 07 期 · 点积原理（2D）：https://zhengpengde.vip/ai-lesson-demos/dot-product.html
- 第 07 期 · 点积原理（3D）：https://zhengpengde.vip/ai-lesson-demos/dot-product-3d.html
- 第 08 期 · 离散差分（2D）：https://zhengpengde.vip/ai-lesson-demos/discrete-difference.html
- 第 08 期 · 离散差分（3D）：https://zhengpengde.vip/ai-lesson-demos/discrete-difference-3d.html
- 第 20 期 · 九个权重（2D）：https://zhengpengde.vip/ai-lesson-demos/learning-nine-weights.html
- 第 20 期 · 九个权重（3D）：https://zhengpengde.vip/ai-lesson-demos/learning-nine-weights-3d.html
