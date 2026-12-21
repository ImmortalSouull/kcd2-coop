<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="kcd2-coop" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/kcd2-coop/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/kcd2-coop?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Kingdom%20Come:%20Deliverance%20II-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/kingdomcomedeliverance2/mods/4073"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · **简体中文**

**Kingdom Come Co-Deliverance 2** — **《天国：拯救2》**的合作模组：与最多 4 位好友一起游玩剧情。

> **测试版（v0.1.25）— 可能有 bug。** 一起探索波希米亚：最多 4 名玩家能看到彼此行走、奔跑、潜行、骑马、战斗（攻击和格挡会
> 同步），并穿着自己的衣服。身边的 NPC 和动物是共享的，箱子和尸体里的战利品可以共享，经验会分给附近的好友，睡觉/等待和快速旅行以小队方式
> 进行，标记和指南针会显示好友的位置。房主的支线任务也可以在你的游戏中推进（新功能，默认关闭，在 F7 中开启）；主线剧情和存档尚未共享。测试
> 版的反馈非常有帮助：按 F7 或在 Nexus 页面留言。

## 计划中的功能
- 最多 4 名玩家。可通过 Steam 邀请、简短的房间代码或公开房间列表加入，游戏中途也可以。
- 以 Henry 的副本、你自己的角色或剧情中的同伴身份游玩。
- 一起完成整个剧情：对话选项投票决定，过场动画带有"等待所有人"计时器。
- 主机迁移：主机离开时，由另一名玩家接管。
- 写实 HUD：好友头上没有血条，只有靠近时才显示名字。
- 公平游戏：凭空出现的物品和金钱会被检查。
- 独立的合作存档位：你的单人存档永远不会被改动。

## 安装
1. 下载最新版本并解压到任意位置。
2. 运行 `install.bat`（它会通过 Steam 找到游戏）。
3. 像平常一样从 Steam 启动游戏。

卸载：`uninstall.bat`。你的存档不会被改动。

## 怎么玩（目前）
用 `~` 打开控制台：
- `coop_host` 创建仅限好友的会话（`coop_host public` 加入公开列表），`coop_invite` 打开 Steam 邀请窗口。
- `coop_join 代码` 使用主机看到的代码加入。
- `coop_status` · `coop_leave`。

合作菜单：按 **F7**（创建、邀请、用代码加入、离开、语音）。
标记：**鼠标中键** 为所有人标记你正在看的东西。距离较远的队友显示在指南针下方。
睡觉 / 等待（**T** 或床）：所有人都确认后时间才会跳过；最后一个确认的人为所有人开始。
快速旅行：在你身边的队友可以在 30 秒内按 **F8** 跟随。
骰子：站在队友旁边，按 **F7** →「与……玩骰子」（游戏规则，可选赌注）。
赛跑：站在队友旁边，按 **F7** →「与……赛跑」（步行或骑马，终点是附近的村庄或你记下的地点，可选赌注；终点显示在罗盘下方）。
与好友交谈：走到队友身边，在游戏自带的「交谈」提示上按 **E**：在对话中就能直接给钱或物品、玩骰子或赛跑。交易：“Trade with ...”（在对话中或 **F7**）：双方各自拿出物品和钱，双方都同意后即完成交换。
团队专长：「同袍」分支只会通过一起游戏成长（好友在旁时战斗、骰子和赛跑、扶起倒地的队友、共同度过的时间）：共 8 级，每级可在 **F7** →「Fellowship」中选一个专长。一起快速旅行：主机在 **F7** 中的规则（「Fast travel: together」，有其他玩家时投票）会把 30 米内的所有人一起带走。
射箭：在靶场（齐克蒙德的营地、库特纳霍拉附近的比拉尼等）站在队友旁边，按 **F7** →「Archery with ...」（步行或骑马，5 或 10 支箭，可选赌注；按游戏比赛规则计分：靶心 5 分，内环 2 分，靶上其他位置 1 分）。
对话：当一名玩家与 NPC 交谈时，其他人会看到，并且无法开始同一段对话。
对话选项：30 米内的同伴投票选择回答（**F7**，正在对话的玩家也可按 **1-9**）；票数最多者胜出。每个回答旁都会显示谁选了它。
昏迷的 NPC：在好友游戏中被打晕的 NPC 在你的游戏里也会昏迷，并与其一同醒来；你在好友身旁打晕的 NPC 在他的游戏里也会倒下。
房主的支线任务：在 **F7** 中开启 “Host's side quests in my game”，房主的支线任务就会在你的游戏里同样开始、推进和完成，并使用游戏自带的提示和日志。你已经完成的任务保持完成。你的存档仍然是你自己的：之后在读取存档之前无法保存。不开启时，以及对于主线剧情，你会看到房主进度的简短消息。任务获得报酬后，房主可在 **F7** 中找到 “Reward share”，把相等的一份分给站在身边的每位好友。
战斗：好友对敌人的攻击在所有人的游戏里都算数，被一名玩家杀死的敌人在每个屏幕上都倒在同一个位置，尸体上的战利品对所有人都一样。被打倒时：你会倒下 60 秒，攻击不再伤害你，身边的好友可以把你扶起来（之后有 5 秒保护）。敌人现在也会攻击你的好友：战斗中它们会分散到所有还站着的玩家身上，一名玩家游戏里的战斗也会在其他人的游戏里开始。敌人通常在所有屏幕上都与同一名玩家战斗，因此对所有人来说位置也大致相同；营地里的敌人仍可能在一个屏幕上平静下来，而在另一个屏幕上还在战斗。尚未共享：具体的每一击，各个游戏仍各自演示。

聊天：按 **Y**，输入文字，**Enter** 发送，**Esc** 取消。

## 崩溃报告
当模组崩溃或出错时，它会发送一份报告（调用栈、游戏和模组版本，不含个人数据），以便修复问题。要关闭此功能，请在
`Bin\Win64MasterMasterSteamPGO\co_deliverance.ini` 中写入：
```
[telemetry]
send_reports=0
```

## 需求
Steam 版《天国：拯救2》（游戏版本 1.5.6）。所有人需要使用相同的模组版本。
不支持旧版游戏（例如 1.5.0）：请更新游戏。如果 `coop_host` 回答模组未激活，说明缺少 `dinput8.dll` 或游戏版本不匹配：请查看 `Bin\Win64MasterMasterSteamPGO\co_deliverance.log`。

## 许可
© 2026 ImmortalSouull。保留所有权利 — 本模组**不是开源软件**。它只发布在 GitHub 和 [Nexus Mods](https://www.nexusmods.com/kingdomcomedeliverance2/mods/4073) 上。你可以游玩它，在视频和直播中展示它（请注明模组名称、作者 ImmortalSouull 以及你下载它的页面并附上链接），也可以把它加入 Nexus 合集。重新上传、修改版本、翻译和复用代码需要获得我的许可 — Discord：**immortal_souul**。完整条款：[LICENSE](LICENSE)；第三方部分：[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)。
