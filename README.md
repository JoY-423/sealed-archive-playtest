<p align="center"><b>简体中文</b>　·　<a href="README.en.md">English</a></p>

<h1 align="center">封印档案馆 · 星盘远征</h1>

<p align="center"><b>M0.19.0 公众试玩</b>　｜　像素动作地牢　·　十七种职业　·　五层远征</p>

<h2 align="center"><a href="https://joy-423.github.io/sealed-archive-playtest/">▶ 在线试玩</a></h2>

<p align="center">单人网页版 · 无需安装或登录<br>选择职业后点「开启远征」。想和朋友一起玩，可下载下方的 2–4 人局域网包。</p>

<p align="center"><a href="https://github.com/JoY-423/sealed-archive-playtest/releases/download/v0.19.0/sealed-archive-m0.19.0-solo.zip"><b>下载离线版</b></a>　 · 　<a href="https://github.com/JoY-423/sealed-archive-playtest/releases/download/v0.19.0/sealed-archive-m0.19.0-playtest.zip">游戏与图文手册</a>　 · 　<a href="https://github.com/JoY-423/sealed-archive-playtest/releases/download/v0.19.0/sealed-archive-m0.19.0-lan.zip">局域网合作</a>　 · 　<a href="https://github.com/JoY-423/sealed-archive-playtest/releases/download/v0.19.0/sealed-archive-m0.19.0-skills.mp4">技能动作演示</a></p>

![兽灵行者发动虎扑，命中墨脉麒麟](media/tiger.png)

**在虎扑起跳前瞄准。** 兽灵行者按下 R 时锁定方向，0.95 秒后在第 12 帧扑中目标。预判敌人的走位，让落点覆盖整群怪，避开沿途的掩体。

## M0.19.0 更新了什么

- **17 个职业全部可选。** 织音师用 Q 打出三束穿透声波，用「终章交响」减速周围敌人、治疗队友。
- **打满能量再按 R。** 造成或承受伤害都能充能，可以把能量留到下一间。每个职业按自己的发力帧判定命中，挥空也会消耗能量。
- **看清敌人的起手。** 14 种普通怪、5 种精英和 5 位首领换上精绘立绘，保留招式预警。[观看全职业 Q 和 R 演示](https://github.com/JoY-423/sealed-archive-playtest/releases/download/v0.19.0/sealed-archive-m0.19.0-skills.mp4)

| 选择探险者 | 织音师在风廊释放大招 |
| :---: | :---: |
| [![Roster](media/roster.png)](media/roster.png) | [![Violinist](media/violin.png)](media/violin.png) |

以上三张图来自 v0.19.0 实战测试。下方首领攻略保留了 v0.18.1 的机制截图。

<details>
<summary><b>展开五位守层者的实战图与应对提示</b>　含首领机制剧透</summary>

| 东方龙脉山门 · 第二幕 | 东方龙脉山门 · 第三幕 |
| :---: | :---: |
| [![骑士破除封印，横向火线亮起](media/lanes.jpg)](media/lanes.jpg) | [![麒麟绕到右侧追击枪手和芽灵](media/pursuit.jpg)](media/pursuit.jpg) |
| 麒麟停下并出现「封印回流」时，靠近左侧封印台将它打碎。 | 破封后麒麟会再度追击。离开火线，别把自己逼进墙角。 |
| **晶脉溶洞 · 晶甲洞穴巨蜥** | **海底潮汐档案馆 · 珍珠壳潮汐巨兽** |
| [![晶甲洞穴巨蜥在矿车之间转向枪手](media/prism.jpg)](media/prism.jpg) | [![枪手遭遇海底潮汐巨兽](media/pearl-tide.jpg)](media/pearl-tide.jpg) |
| 横移避开钻地出口，留出第二次躲避晶雨的空间。 | 看清水线，朝上或下穿出横浪的路径。 |
| **炼狱熔炉禁书库 · 风箱炉心巨人** | **云上天工风廊 · 风暴仙鹤** |
| [![炉心巨人在火炉之间向外发射弹幕](media/cinder.jpg)](media/cinder.jpg) | [![仙鹤折跃后留下落点预警和环形弹幕](media/storm-crane.jpg)](media/storm-crane.jpg) |
| 侧身让过冲锋，利用散热时的两秒破甲窗口反击。 | 离开地面圆标，等弹环散开后再靠近。 |

</details>

## 离线试玩与局域网合作

| 想怎么玩 | 直接下载 | 解压后打开 |
| --- | --- | --- |
| 第一次玩，含动作演示、职业手册和固定路线 | [完整单人包 · 106.27 MB](https://github.com/JoY-423/sealed-archive-playtest/releases/download/v0.19.0/sealed-archive-m0.19.0-playtest.zip) | `开始试玩.html` |
| 只想离线玩，保留全部游戏内容 | [单人离线包 · 89.50 MB](https://github.com/JoY-423/sealed-archive-playtest/releases/download/v0.19.0/sealed-archive-m0.19.0-solo.zip) | `sealed-archive.html` |
| 约朋友一起闯关 | [局域网包 · 88.51 MB](https://github.com/JoY-423/sealed-archive-playtest/releases/download/v0.19.0/sealed-archive-m0.19.0-lan.zip) | 主机运行 `启动局域网.cmd` 或 `node server.cjs` |

请**完整解压**后用桌面版 Chrome 或 Edge 打开。单人版无需安装 Node.js。若页面显示代码，右键文件，选择用浏览器打开。请使用上表中的试玩包，GitHub 自动生成的 Source code 压缩包不包含可运行游戏。

[全部发布文件](https://github.com/JoY-423/sealed-archive-playtest/releases/tag/v0.19.0)　·　[SHA-256 校验值](https://github.com/JoY-423/sealed-archive-playtest/releases/download/v0.19.0/SHA256SUMS.txt)　·　[预告片原尺寸封面](media/cover.jpg)

## 第一次远征

1. **选职业。** 喜欢近战就选裂刃骑士，按住 **J** 连斩。星羽射手按住 **J** 拉弓，松开射箭，0.95 秒蓄满。想先熟悉地形，可以勾选「初探」，单人受到的伤害降低 35%。
2. **点「开启远征」。** 沿亮起的门走进连接廊。看见地面出现圆圈或长条预警时，先离开标记，再回头反击。按 **Tab** 查看房间路线。
3. **击败守层者。** 每层结束时选择奖励，强化武器或改变技能。穿过五层，解除最后一道封印。

## 同一张地图，换一页试试

骑士或射手靠近密藏室的禁书，按 **E**。每人每层可借一页，每次消耗 3 份材料，换层失效。合书免费，随时可以回来决定。

| 选择 | 下一场怎么打 |
| --- | --- |
| 追风批注 | 先用 Q，再闪避。1.5 秒内发起的第一次普攻若有效命中，剩余技能冷却最多减少 0.5 秒。 |
| 重读批注 | 连续三次普攻命中同一敌人，第三击在目标处引爆墨印。换目标或连续 3 秒未命中会清零。 |
| 合上禁书 | 保留材料，在装订台或加固时再用。 |

**点下方链接，可在浏览器里反复挑战同一条路线。**

- [种子 1 · 必经密藏](https://joy-423.github.io/sealed-archive-playtest/#seed=1)　从起点向右走，第一间就是密藏室。
- [种子 2 · 支线密藏](https://joy-423.github.io/sealed-archive-playtest/#seed=2)　先向左借书，回到起点后再向右探索。

可[查看两张路线图](https://joy-423.github.io/sealed-archive-playtest/page-routes.html)，也可打开完整单人包里的 `固定路线.html`。固定路线不会写入伙伴成长。想保留成长，请玩[随机远征](https://joy-423.github.io/sealed-archive-playtest/)。

## 操作与联机

| 操作 | 键鼠 |
| --- | --- |
| 移动 / 闪避 | WASD 或方向键 / Shift |
| 自动瞄准普攻 / 手动瞄准普攻 | J / 鼠标左键 |
| 职业技能 | Q 或鼠标右键 |
| 满能释放大招 | R 或触屏大招键 |
| 交互 / 连接廊钩索 / 搭建掩体 | E / F / B |
| 地图 / 单人暂停 | Tab 或 M / Esc |

**2–4 人合作。** 只有主机需要安装 Node.js 20 或更高版本。启动局域网包后，主机在浏览器打开 `http://127.0.0.1:4173/` 创建房间。队友在同一可信局域网内打开主机显示的局域网地址，输入四位房间码。等所有存活队员进房后再开战。保持终端开启，请勿将本地服务暴露到公网。

## 《借出的第十三页》预告片

<p align="center">
  <a href="https://github.com/JoY-423/sealed-archive-playtest/releases/download/v0.18.1/sealed-archive-m0.18.1-trailer-1080p60.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="media/cover.jpg">
      <img src="media/trailer.webp" width="768" alt="星盘转动，蜡封开启，骑士和射手进入地牢。点击下载 40 秒高清预告片">
    </picture>
  </a>
</p>

<p align="center"><a href="https://github.com/JoY-423/sealed-archive-playtest/releases/download/v0.18.1/sealed-archive-m0.18.1-trailer-1080p60.mp4">《借出的第十三页》 · 1080p / 60 fps · MP4</a><br><sub>沿用《星盘远征》原版预告片。片头和片尾为 Blender 镜头，中间 22 秒为早期实机片段。</sub></p>

## 试玩说明

游戏界面为简体中文。已在桌面 Chrome 实测，另用 844 × 390 视口模拟触控，在同一台电脑上验证四人房间同步。尚未用实体手机或多台设备联机验收。

如遇问题，请在 [Issues](https://github.com/JoY-423/sealed-archive-playtest/issues) 写下职业、随机或固定路线、所在房间、浏览器和复现步骤。截图请先遮住个人信息与局域网地址。

试玩包内含游戏代码的 MIT 许可、PixelFX 授权与署名。四首游戏配乐由项目方通过 Google Flow Music 制作并提供。美术、音乐和宣传片的使用权另计。

技能特效和音效制作使用了 CYX 的 [Game Workshop](https://github.com/95276657ccc/game-workshop) 工具。下载包的 credits.txt 收录 MIT 许可和署名。
