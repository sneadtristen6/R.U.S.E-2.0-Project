<div align="center">

# R.U.S.E. 2.0

**[RUSE Studio 和 RUSE Launcher 的许可协议](LICENSE)**

**先建造战场,再在上面作战。**

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.ger.md) · [Italiano](README.ita.md) · [Español](README.spa.md) · [Polski](README.pol.md) · [Русский](README.ru.md) · [Čeština](README.cz.md) · [日本語](README.jpn.md) · **简体中文** · [فارسی](README.fa.md)

<img src="docs/images/ruse-2-0-brand.png" alt="R.U.S.E. 2.0:一张有河流、桥梁、道路和部队标记的详细战略地图" width="640">

<a href="https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/download/launcher-v1.0.2.4/RUSE-Launcher-Setup-1.0.2.4.exe"><img src=".github/page/download-launcher.svg" height="36" alt="下载 RUSE Launcher"></a>
&nbsp;&nbsp;
<a href="https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/download/studio-v1.0.2.5/RUSE-Studio-Setup-1.0.2.5.exe"><img src=".github/page/download-studio.svg" height="36" alt="下载 RUSE Studio"></a>
&nbsp;&nbsp;
<a href="https://www.patreon.com/SneadTristen6"><img src=".github/page/patreon.svg" height="36" alt="在 Patreon 上支持"></a>

<sub>Windows。需要 Steam 上的 R.U.S.E.。模组装进单独的副本,绝不会装进你的 Steam 安装。</sub>

</div>

> R.U.S.E. 是 Eugen Systems 开发并发行的游戏。R.U.S.E. 2.0 是一个免费的玩家项目,不是 Eugen Systems 制作、认可或支持的,
> 也与 Valve 无关。你需要拥有自己的 R.U.S.E.。

> [!TIP]
> **安装与游玩(5 分钟):**
> 1. 打开 [Launcher 发布页](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/download/launcher-v1.0.2.4/RUSE-Launcher-Setup-1.0.2.4.exe),选择最新的一个
>    (标有 **Latest**),在 **Assets** 下点击 `RUSE-Launcher-Setup-<version>.exe`。
> 2. 运行它。如果 Windows 显示“Windows 已保护你的电脑”:点**更多信息**,再点**仍要运行**。
> 3. 打开 **RUSE Launcher**:它会通过 Steam 自动找到 R.U.S.E.。
> 4. 选择玩法:**Vanilla** 是未改动的游戏,**R.U.S.E. 2.0** 是带征服模式的游戏,或你自己的模组组合
>    (在**所有模组**中勾选想要的模组,然后点**添加到模组组合**)。
> 5. 按**开始游戏**。
>
> 每一步,以及出问题时怎么办:**[安装与游玩](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/wiki/安装与游玩)**。
> 想制作模组,用同样的方法从 [Studio 发布页](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/download/studio-v1.0.2.5/RUSE-Studio-Setup-1.0.2.5.exe)
> 获取 **RUSE Studio**。

## R.U.S.E. 2.0 是什么

**R.U.S.E. 2.0 是为 R.U.S.E.(2010)制作的免费玩家模组平台。** R.U.S.E. 是 Eugen Systems 的二战即时战略游戏:整条战线摆在一张地图桌上,靠计谋和实力同样能赢下战斗。它用两个免费应用,带来新地图、新部队、新的战争模式和一键模组游玩:

- **RUSE Launcher,给玩家。** 选择玩法或模组组合,按**开始游戏**。就这么简单。
- **RUSE Studio,给模组作者。** 修改任何部队,用自己的 3D 模型做新部队,从白纸开始建地图或改造游戏自带的地图,
  然后按**在游戏中测试**。

两个应用都是 **1.0 版**(Launcher 1.0.2.4, Studio 1.0.2.5)。这还不是我们完整的大版本:1.0 的很多内容是幕后的工作,也是我们今后继续建设的基础。

**RUSE Depot,我们自己的模组管理器。** 每个模组副本都由 RUSE Depot 构建,它是两个应用里的模组系统。模组文件以
`.rdepot` 结尾。较早的 `.rmod` 模组仍然能用:你添加时 Launcher 会重新制作它们,你自己的文件永远不会被改动。如果某个
模组含有管理器做不到的改动,**开始游戏**会停下,用简单的话说出是哪个模组、哪处改动,并提供**不带这个模组游玩**。

**Launcher 里的两种玩法。** **Vanilla** 是未改动的游戏,不含我们的任何东西。**R.U.S.E. 2.0** 是我们的官方原版:
带征服模式和我们自己的开始画面的游戏。你自己的模组组合只有在设置(右上角的齿轮)中打开后才显示我们的开始画面。

**征服模式(alpha)。** R.U.S.E. 2.0 里的新战争模式。三个区域中占得比敌人多,就能消耗敌人的点数;每损失一个部队也会
消耗点数。1945 年的部队,开局 300 美元。目前只在一张地图上:战役 > Face-to-Face,一对一;所有玩家版本相同时可以多人
游玩。它还是 alpha:电脑对手的行为仍在开发中,在某些对局里可能有问题(比如 Blitzkrieg 会很快冲向区域)。

**内置公平游戏。** 我们的反作弊 RUSE Guard:用作弊或测试工具构建的游戏,只能和版本相同的玩家进行多人和合作游戏;玩家可以比对**多人游戏检查**,确认大家运行的是同一个游戏。

**你的游戏副本。** 应用只在你拥有的 R.U.S.E. 副本上工作,并在你的电脑上构建一个单独的模组副本。有时游戏数据可能会被修改,但那是在你的游戏副本里,也就是那个模组副本里。模组修改它的数据,有些也修改它的脚本;我们的应用会加入 RUSE Guard 的脚本和一些自己的小保护;R.U.S.E. 2.0 玩法和少数模组组合还需要给这个副本的程序文件打一个小补丁。你的 Steam 安装保持原样,除非你让 Launcher 或 Studio 从干净的备份中还原它。

**免费,支持十一种语言**(游戏的十种语言和波斯语)。这些应用有自己的许可:你可以使用它们,并用它们制作和分享模组;
应用本身仍属于我们(见[许可](#许可))。

<table>
  <tr>
    <td width="33%" valign="top">
      <img src="docs/images/units-abrams-closeup.jpg" alt="游戏中的 R.U.S.E.:用 RUSE Studio 导入的 M1 艾布拉姆斯坦克特写" width="260"><br>
      <sub><b>你自己的坦克。</b> 在其他 3D 软件里建模的 M1 艾布拉姆斯,出现在游戏里。</sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/era-airfield-three-eras.jpg" alt="游戏中的 R.U.S.E.:同一个机场上的双翼机、轰炸机和现代喷气机" width="260"><br>
      <sub><b>从一战到今天。</b> 双翼机、轰炸机和喷气机同在一个机场。</sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/guard-offline-message.jpg" alt="游戏中的 R.U.S.E.:用作弊构建的副本中早先的 RUSE Guard 提示" width="260"><br>
      <sub><b>RUSE Guard。</b> 早先的提示:如今带作弊的游戏只能和版本相同的玩家一起玩。</sub>
    </td>
  </tr>
</table>

## 已知问题

- 征服模式对局之后,房间可能显示战争模式“undefined”。开始前请手动选择战争模式,否则对局里没有部队。
- 征服模式还是 alpha:电脑对手的行为在某些对局里可能有问题。

## 支持开发

R.U.S.E. 2.0 是我的第一个模组项目,用业余时间制作。它是免费的,对所有人都会一直免费。如果你想支持我的工作并关注幕后
进展,可以在[我的 Patreon](https://www.patreon.com/SneadTristen6) 上进行一次性支持。这是自愿的。它不是慈善捐款(因此
不能抵税),也不会买到应用、游戏、任何模组或任何权利。我们不出售任何东西。

| 选项 | 金额 | 感谢 |
| --- | --- | --- |
| [Buy me a coffee](https://www.patreon.com/c/sneadtristen6/shop) | 一次 5 美元 | 一点小费,帮助项目继续下去。 |
| [Above & Beyond Supporter](https://www.patreon.com/SneadTristen6/posts/171328212) | 一次 20 美元 | 你选择的名字列在 GitHub 和模组致谢的 Above & Beyond Supporters 部分。 |
| [Monumental Supporter](https://www.patreon.com/SneadTristen6/posts/monumental-100-171328695) | 一次 100 美元 | 你选择的名字排在致谢 Monumental Supporters 部分的最前面。 |

署名是自愿的:付款后,用 Patreon 消息发送你选择的公开名字和允许公开的许可,或选择匿名。这些是通过 Patreon 商店的一次性
付款:不会续费,退款按 Patreon 的规则处理。

## 你可以用 R.U.S.E. 2.0 做什么

### 部队

- **修改任何部队:** 价格、装甲、速度、武器和其他所有数值,可撤销,然后**在游戏中测试**。
- **每个标志和数值都有解释**,用简单的话和单位(米、公里/小时、秒)。已知会让游戏崩溃的标志会被拦下,并给出修复方法。
- **新部队:** 从任何部队开始,放进任何国家的建造菜单。
- **任何角色的飞机**、**侦察车辆**,以及**攻击地面、飞机或两者的武器**。
- **你自己的 3D 模型:** 从 Blender 或其他 3D 工具导入,重新涂装部队,自己的制服和建造菜单卡片。
- **从一战到今天的 366 个部队:** 其他作者的免费模型,每个都署名,按真实大小。
- **国家、建筑和它们生产的东西**,自己的弹药名和标志类型。

### 地图

- **新地图**列在战役里、游戏自带地图旁边,从**空白陆地或开阔海面**开始。
- **塑造地形:** 山丘、弹坑、高地、坡道、湖泊和干涸的河道,部队在上面行驶和作战。
- **建筑、道具和树木:** 逐个、按网格、在方框内或沿路径放置;以及**导入模型**。
- **Map Paint:** 用颜色、地图自己的地面、游戏的纹理或你自己的图片绘制地面。
- **场景和任务:** 起始点、起始部队和你自己的任务。Studio 用我们自己的读取器,把地图和任务的脚本显示为普通文字。

### 游戏规则

- **战斗规则:** 起始资金和收入、补给、计谋卡,以及电脑玩家的每个数值,都有解释。
- **另外 172 条游戏规则**,分 16 组,以及游戏数据的**每个数值和文件**,都可在你的模组里修改。

### 声音和动画:RUSE Decoy

- **游戏里的每个声音**:试听、调大调小或替换;新的战斗音乐。
- **动画:** 替换、放慢或加快片段,以及 3,205 个免费动作的动作库(CMU 数据库和 100STYLE,均已署名)。

### 给玩家

- **一键:** 选择玩法或模组组合,按**开始游戏**;Launcher 会构建一个单独的模组副本并启动它。
- **金色的 R.U.S.E. 2.0:** R.U.S.E. 2.0 玩法以我们的开始画面(一个战斗场景)打开。你自己的模组组合只有在设置(右上角的齿轮)中打开后
  才显示它;Vanilla 永远不会。
- **社区模组:** 我们列表中的每个模组都是**所有模组**中的一行,可勾选进模组组合(每个都经过检查),较早的 `.rmod` 模组在添加时重新制作,可导入和分享的加载顺序,
  以及一个故障排除工具。
- **自动更新**,支持十一种语言。

## 在游戏中

<table>
  <tr>
    <td width="33%" valign="top">
      <img src="docs/images/era-airfield-group.jpg" alt="游戏中的 R.U.S.E.:机场的建造列表,Me 109 组里有一战战斗机" width="260"><br>
      <sub><b>分组的建造列表。</b></sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/terrain-ingame-hill.jpg" alt="游戏中的 R.U.S.E.(Blitz):用 Studio 画笔堆起的山丘,部队正开上去" width="260"><br>
      <sub><b>由你塑造的地形。</b></sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/blank-ocean-menu.jpg" alt="R.U.S.E. 的选择地图画面:Blank Ocean,一张从开阔海面开始的新地图" width="260"><br>
      <sub><b>新地图</b>,带自己的菜单图片。</sub>
    </td>
  </tr>
</table>

## 接下来

- **走出 alpha 的征服模式:** 更好的电脑对手、更多地图和更多玩家。
- **你画出来的城镇**,由 Studio 用游戏自带的建筑填满。
- **把真实地点做成地图:** 地图导入器。它已经能把犹他海滩的一部分做成在游戏里打开的地图,但海滩、水和近处的地面还不对。
  我们宁愿等一等,也不想推出半成品。
- **生成的山脉,以及我们自己的高分辨率地面纹理。**

## 关于项目

**关于名字:** R.U.S.E. 2.0 是暂定名。项目开始时,我们给 R.U.S.E. 的制作方 Eugen Systems 发过邮件,没有收到回复。
如果他们提出要求,项目会采用他们同意的名字。欢迎在[名字讨论](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/discussions/18)里提出名字和建设性意见。

**这个页面上有什么。** 两个应用的下载、十一种语言的这份介绍、[手册(wiki)](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/wiki)、
模组格式指南、使用条款和隐私声明、致谢和第三方声明。应用的代码不公开。

**仅限拥有的副本。** R.U.S.E. 2.0 项目只在你拥有 R.U.S.E. 时提供支持。游戏只会为拥有它的 Steam 账户启动,我们的工具
从不绕过这一点。我们不支持 Steam 模拟器、盗版副本,或任何让人不拥有游戏也能玩的东西。你用其他方式拥有它(Steam 之前
的盒装版),或者应用判断错了?应用窗口会给你一个代码:在 Discord 或 GitHub 上开一个工单,我们会给你发解锁码。

**想帮忙?** 这些应用是闭源的,但欢迎帮忙。请在 [Discord](https://discord.gg/h54t5baNsC) 上或通过电子邮件
(sneadtristen6@gmail.com)联系 sneadtristen6;参与应用工作的许可以书面形式给出。随时欢迎报告错误和提出想法:
[CONTRIBUTING.md](CONTRIBUTING.md)。

**Launcher** 给玩家(latest: 1.0.2.4) &middot; **Studio** 给模组作者(latest: 1.0.2.5) &middot;
**[手册(wiki)](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/wiki)** &middot;
**[Discord](https://discord.gg/h54t5baNsC)** &middot; **[行为准则](CODE_OF_CONDUCT.md)** &middot;
[docs/MOD_FORMAT.md](docs/MOD_FORMAT.md)

## 致权利人

如果你代表 Eugen Systems,或你认为本项目影响到其权利的任何人,请发邮件到 sneadtristen6@gmail.com,主题写
“Rights holder”。我们会阅读每一封邮件,并在 7 天内回复。如果你要求我们修改或移除属于你的东西,我们会照做。

## 致谢

R.U.S.E. 2.0 由 sneadtristen6 和 Claude 打造,并得到下面这些人的帮助和贡献。

- **sneadtristen6 是 R.U.S.E. 2.0 背后的主脑。** 想法是他的,由他决定项目的方向,每个改动在发布前他都会在游戏里亲自玩过。
  Anthropic 的 AI **Claude** 帮他把想法变成计划,并编写代码。自 2026 年 9 月起,他们一起打造了 RUSE Depot、征服模式、
  3D 模型导入、Map Paint、新地图、地图编辑器、部队、RUSE Guard、拥有副本检查、Bug Watch,以及支持十一种语言的两个应用。
- **DomesticNukes:** RUSE Guard 是他的主意,名字也是他起的;很大一部分最严苛的测试;地图编辑器的基础;我们支持模组列表上的
  75 个模组中有 35 个是他的。
- **其他时代部队模型的作者们**,采用 CC0 或 CC BY,每位都在 Studio、模组致谢和
  [时代部队发布页](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/tag/era-units)中署名。
- **(Anonyme) Oozaru:** 用自己的战役测试早期应用并查找错误。
- 也感谢所有试用应用、发送截图和报告错误的人。支持者的名字(先是 Monumental Supporters,然后是 Above & Beyond Supporters)
  会在他们选好公开名字后加到这里。

## 有问题?问任何 AI

这里的一切都用简单的话写成,所以任何 AI 助手(ChatGPT、Claude、Gemini……)都能据此回答。把
**[ai/START-HERE.md](ai/START-HERE.md)** 或这个页面的链接给它。还是卡住了?开一个
[issue](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/issues)。

## 法律信息

- R.U.S.E. 是 Eugen Systems 开发并发行的游戏。R.U.S.E. 2.0 是一个免费的玩家项目,不是 Eugen Systems 制作、认可或支持的,
  与 Ubisoft(2015 年前的游戏发行商)和 Valve 也无关。Steam 是 Valve Corporation 的商标。
- 我们的应用不包含任何游戏文件,只在你拥有的副本上工作。
- 用模组副本在线游玩,尤其是用作弊或测试工具构建的副本,风险自负。
- 使用条款和隐私:[PRIVACY.sc.md](PRIVACY.sc.md)。第三方部件及其许可:[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## 许可

RUSE Studio 和 RUSE Launcher 在其自有许可 R.U.S.E. 2.0 Apps Licence([LICENSE](LICENSE),英文)下免费使用:
copyright (C) 2026 sneadtristen6,保留所有权利。你可以下载和使用这些应用,并制作、使用和分享用它们做出的模组、地图和
附加内容;你做出的东西归你所有。除非 sneadtristen6 书面同意,你不得复制、重新上传、修改、拆解或重复使用这些应用或其
代码,也不得出售它们。随应用一起提供的他人作品保留各自的许可。以许可的英文原文为准。
