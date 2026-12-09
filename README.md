<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="dsh-pet-holo：《狼与香辛料》贤狼赫萝 58x56 硬边像素桌宠主题包，含 15 组状态共 226 帧，可直接导入 DSH-Go">
</p>

<p align="center">
  <a href="../../releases/latest">下载最新版 holo-pixel.zip</a> ·
  <a href="#直接导入-dsh-go">导入步骤</a> ·
  <a href="#全套-15-组动作清单">15 组状态清单</a> ·
  <a href="#主题规格与校验">规格校验</a>
</p>

<p align="center">
  <img src="./assets/readme/states-showcase.svg" width="100%" alt="赫萝 6 组代表像素状态实景：idle 待机呼吸、thinking 思考金币、working 敲码干活、done 完成庆祝、sleeping 垂耳睡眠、drag 拎起惊慌">
</p>

## 直接导入 DSH-Go

无需安装脚本、无需转换，下载即可导入：

1. 从 [Releases](../../releases/latest) 或本仓库根目录下载 [`holo-pixel.zip`](./holo-pixel.zip)（`24.4 KB`），放到手机目录（例如 `/sdcard/Download/DSH-Go/holo-pixel.zip`）。
2. 打开 **DSH-Go**，进入 **设置 → 宠物 → 导入**。
3. 选中 `holo-pixel.zip` 完成导入。

> 压缩包根目录已直接平铺 `pack.json` 与 15 张精灵表 PNG，请勿在外面多套一层文件夹。

## 为什么这套像素包贴合 DSH-Go

- **对齐内置像素桌宠体量**：主体 `40×40` 逻辑像素置于 `58×56` 画布（底部平切坐于状态栏灰条、顶部留出 `12 px` 像素气泡区），与内置「鲸娘」同屏比例协调。
- **自动触发锐利渲染**：全部 226 帧严格遵守二值透明 `alpha ∈ {0, 255}`，自动启用 `pixelArt: true`、`scale: 1`，无半透明糊边与色边。
- **7 层像素微动不漂移**：同一套赫萝基础像素拆分头、狼耳、长发、白尖大尾巴、双手与道具层，眨眼、飞机耳、摇尾、敲键盘与吃苹果均保持角色形象一致。

## 全套 15 组动作清单

- **7 个核心状态**：`idle`（待机呼吸 / 眨眼 / 摇尾，26 帧）、`thinking`（思考 `...` 转为金币，20 帧）、`working`（敲像素键盘 + `<>` 符号，16 帧）、`done` / `attention`（抱苹果庆祝 + 绿 `✓`，14 帧）、`error`（飞机耳 + `× ×` + 红 `✕` 与汗滴，14 帧）、`sleeping`（垂耳闭眼 + 飘 `z Z`，24 帧）、`walk` / `roam`（贴条蹦跳 + 麦穗滚动，10 帧）
- **3 个扩展状态**：`wake` / `waking`（垂耳惊醒 `!` 竖耳，14 帧，单次播放）、`notify` / `notification`（招手 + 黄色 `!` 提醒，14 帧）、`sweep` / `sweeping`（清理飘散像素团成麦穗包，14 帧）
- **5 个互动反应**：`poke` / `tapLeft`（戳脸红 + 爱心，12 帧）、`praise` / `tapRight`（开心 `^^` + 星星爱心，12 帧）、`drag`（拎起惊慌飞机耳 + 汗滴 + 红 `!!`，12 帧）、`tickle`（痒到咯咯笑 + 爱心星星，12 帧）、`annoyed`（压耳瞪眼 + 红色 `💢`，12 帧）

<details>
<summary>展开查看全部 15 组状态 4× 放大总览图（226 帧）</summary>

<p align="center">
  <img src="./preview_sheet.png" width="100%" alt="赫萝像素桌宠全部 15 组状态 226 帧 4x 放大校验总览图">
</p>

</details>

## 主题规格与校验

| 项目 | 实测规格 |
| --- | --- |
| 宠物 ID / 显示名 | `holo-pixel` / `赫萝` |
| 画布与锚点 | `58×56` 逻辑像素，`anchor: (27, 52)`，`pixelArt: true`，`scale: 1` |
| 动画与帧数 | `15` 组动画（`10` 状态 + `5` 互动反应），共 `226` 帧 |
| PNG 洁净度 | 严格 `{0, 255}` 硬边透明，无 `tEXt/iTXt/zTXt/iCCP/eXIf` 元数据与 APNG 块 |
| 导入校验 | `pet_pack_check.py --compat-reactions` → `PASS: the pack passes the import checks (old-app reactions)` |
| 成品包体积 | `holo-pixel.zip`（`25,013` 字节 / `24.4 KB`，含 `pack.json` + 15 张精灵表） |

## 声明与使用边界

- 本仓库像素动画为原创绘制，不含任何第三方桌宠或图包素材搬运。
- 角色「赫萝（Holo）」出自《狼与香辛料》，原作版权归支仓冻砂、ASCII Media Works 及相关官方所有。
- 本项目仅限个人学习、交流与非商业本地桌宠自用，请勿用于商业用途或上架收费市场。
