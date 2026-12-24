# Twilight Princess HD 60 FPS for Cemu

《塞尔达传说：黄昏公主 HD》独立 Cemu 图形包。正常游玩以 60 FPS 渲染，游戏逻辑保持 30 Hz。
这是我在用 Cemu 玩《塞尔达传说：黄昏公主 HD》时，用 Codex 做的一个实验性 60 FPS 插件。我自己边玩边测，遇到闪烁、动作卡顿或过场掉帧，就把复现过程告诉 Codex，修改后再回游戏里试。手部、弓箭和骑乘的修正，都是这么一点点加进去的。

还有些场景没测到。如果你也碰到问题，欢迎在 Issues 里告诉我发生的地点、当时在做什么，以及用的是哪个 Cemu 版本。

## 安装

1. 在 Cemu 中选择 **File → Open Cemu folder**，找到该实例的 **graphicPacks** 目录。
2. 解压 ZIP，将 **TPHD_60FPS_RidingModels** 文件夹放进 **graphicPacks**。确认该文件夹内直接包含 **rules.txt** 和 **patch_timing.asm**。
3. 完全退出并重开 Cemu。在 **Options → Graphic packs** 中找到 **The Legend of Zelda: Twilight Princess HD → Mods → 60 FPS (Experimental)**，勾选后启动游戏。若已经安装过其他 60 FPS 图形包，启用这一份即可。
4. 启动后可在 **log.txt** 中搜索 **TPHD60RidingModels**，确认游戏载入时应用了补丁。禁用时取消勾选，再重启游戏。

## 版本与测试

补丁只对模块校验值 **0x1A03E108** 生效。可在加载游戏后于 Cemu 的 **log.txt** 搜索 **Loaded RPL module zelda** 查看校验值。在 Windows 的 Cemu 1.25.6 和 Cemu 2.6 上使用 Vulkan 测试。Cemu 2.6 已确认正式包能加载并进入标题演示。在单独启用演示插值的测试中，已验证艾波娜和骑手同步生成中间姿势。米多娜骑狼的实际游玩画面、所有手持物及剧情转场尚未逐项复测。

压缩包包含图形包规则、PowerPC 汇编补丁和本说明。

## 实现参考

- [Twilight Princess HD Recompiled 的插值实现](https://github.com/AsadSi/twilight-princess-hd-recomp/blob/main/runtime/src/interp.cpp)
- [zeldaret/tp](https://github.com/zeldaret/tp)
- [Cemu 图形包安装说明](https://wiki.cemu.info/wiki/Graphic_packs_installation_and_usage)
