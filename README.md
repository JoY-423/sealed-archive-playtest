<p align="center"><b>简体中文</b> · <a href="README.en.md">English</a></p>

# 坠界旅团 · Riftfall

**[在线试玩](https://joy-423.github.io/sealed-archive-playtest/?v=0.20.1)　·　[离线单人版](https://github.com/JoY-423/sealed-archive-playtest/releases/download/v0.20.1/sealed-archive-m0.20.1-solo.zip)　·　[完整试玩包与局域网合作](https://github.com/JoY-423/sealed-archive-playtest/releases/download/v0.20.1/sealed-archive-m0.20.1-playtest.zip)**

吊桥断了，骑士坠入一座倒悬的档案馆。借阅桌的第十三页上，五种笔迹写着同一句话。

> 别爬了。出口在下面。

![海底潮汐档案馆中的旅人和精灵](media/tides.png)

《封印档案馆》的这版试玩使用新标题《坠界旅团》。带上一只精灵，穿过五层地牢，寻找失散的旅人。浏览器可以直接单人游玩，也可以下载完整包，在同一局域网与朋友组队。

## 第一次出发

在「旅人」里挑一个职业，点「精灵」和「武器」查看搭配，再点「单人出发」。想听小提琴，按右箭头翻到第二页选择织音师。第一次玩可以勾选「初探」，单人承伤降低 35%。

![旅人、精灵与武器选择](media/camp.png)

| 操作 | 按键 |
| --- | --- |
| 移动与瞄准 | WASD 或方向键移动，鼠标瞄准 |
| 普攻与技能 | 左键或 J，右键或 Q |
| 大招 | 能量满后按 R |
| 闪避、交互或救援、地图 | Shift、E、Tab |

造成或承受伤害可以充能。使用兽灵行者时，先预判敌人落点再按 R，虎扑在起跳后命中。金币、材料、经验和需要的血包会从附近飞向角色。

## v0.20.1 的变化

- 17 个职业都放慢了跑姿切换，急转身时脚步接续，移动速度保持原样。骑士每秒从 17.4 格调整到 10.1 格。
- Q 和 R 的特效跟随施法与命中时机。进入不同区域可以看到花瓣、水下光束和流星。拾取、升级、换层与首领登场也有新反馈。
- 五只精灵可以随队出发。组队大厅支持公开房间和凭码加入，多人难度随人数调整。

![职业普攻、技能与大招实拍](media/skills.png)

## 和朋友一起玩

1. 队长解压完整包，安装 Node.js 20 或更新版本，在 Windows 双击「启动局域网.cmd」。也可以在解压目录中运行 <code>node server.cjs</code>。
2. 队长打开本机地址，同一可信网络的队友在浏览器打开队长窗口显示的 LAN 地址。
3. 点「组队大厅」，建队或加入。公开队伍成员准备后由队长开局，支持 2–4 人。网页试玩和离线单文件只提供单人模式。

完整包内的「移动对比.html」可同步播放新旧版，空格暂停，左右键逐帧对照。「全职业技能实拍.html」和「环境与特效.html」可离线查看。卡顿时可在「影音」中降低特效画质。精灵进度跟随浏览器和访问地址，换入口时可能不互通。

[下载与校验值](https://github.com/JoY-423/sealed-archive-playtest/releases/tag/v0.20.1) · [上一版职业与路线指南](https://github.com/JoY-423/sealed-archive-playtest/blob/v0.19.0/README.md) · [反馈问题](https://github.com/JoY-423/sealed-archive-playtest/issues)

游戏界面为简体中文。素材署名、游戏代码许可与 PixelFX 许可见[许可说明](https://joy-423.github.io/sealed-archive-playtest/credits.txt)和包内许可目录。美术和配乐的权利另计。
