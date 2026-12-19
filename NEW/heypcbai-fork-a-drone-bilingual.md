# You Can Now Fork a Drone｜无人机也可以 Fork：从四旋翼改成六旋翼

> 中英文对照整理稿\
> Bilingual archive of the X post and its linked X Article by **HeyPCB (@heypcbai)**.

## 资料信息 / Source Information

| 项目 / Item       | 内容 / Details                                                                                          |
| --------------- | ----------------------------------------------------------------------------------------------------- |
| 作者 / Author     | HeyPCB（[@heypcbai](https://x.com/heypcbai)）                                                           |
| 作者简介 / Bio      | Best AI powered PCB designer                                                                          |
| 发布时间 / Posted   | 2026-12-18 23:04:48 UTC                                                                               |
| 推文链接 / Post     | <https://x.com/heypcbai/status/2134062353029480502>                                                   |
| 关联长文 / Article  | [GitHub for Hardware (Issues + Remixes + Pull Requests)](https://x.com/i/article/2134054259864043520) |
| 整理日期 / Archived | 2026-12-20                                                                                            |
| 内容说明 / Note     | 原推文较短，正文主要位于其关联的 X Article 中；本文同时整理了长文文字、配图信息与相关链接。                                                   |

**术语翻译 / Key terms**

- **Fork**：复刻、分叉；在硬件语境中指基于已有设计创建自己的副本并继续修改。
- **Issue**：议题、问题单。
- **Remix**：衍生改版；指基于原设计通过提示词或编辑形成的硬件变体。
- **Pull Request / PR**：拉取请求；把自己的修改提交给原设计者审核合并。
- **Diff**：差异对比。
- **PCB**：Printed Circuit Board，印制电路板。

***

## 一、推文正文 / The Post

### English Original

You can now fork a drone.

Here's what a pull request looks like when you turn a quadcopter into a hexacopter.

🔗 <https://x.com/i/article/2134054259864043520>

### 中文翻译

现在，你可以 Fork（复刻/分叉）一架无人机了。

下面展示的是：当你把一架四旋翼飞行器改成六旋翼飞行器时，一个 Pull Request（拉取请求）会是什么样子。

🔗 <https://x.com/i/article/2134054259864043520>

***

## 二、关联长文 / Linked Article

# GitHub for Hardware (Issues + Remixes + Pull Requests)

# 硬件版 GitHub：Issues、Remixes 与 Pull Requests

![文章封面：GitHub 显示 HackRF One 文件为 4.4 MB，HeyPCB 显示电路板尺寸为 120 × 75 mm](Cover.jpg)

**封面图要点 / Cover image notes**

- 左侧 / Left：GitHub — **4.4 MB**
- 中间 / Center：由 PCB 设计文件代码和绿色无人机形电路板组成的视觉图。
- 右侧 / Right：HeyPCB — **120 × 75 mm**

***

## 1. HackRF One 有多大？/ How Big Is the HackRF One?

### English Original

How big is the HackRF One circuit board?

[GitHub](https://github.com/greatscottgadgets/hackrf/blob/main/hardware/hackrf-one/hackrf-one.kicad_pcb) says 4.4 MB.\
[Circuit World](https://heypcb.ai/world/b/ace4557c4f0f) says 120 × 75 mm.

### 中文翻译

HackRF One 电路板到底有多大？

[GitHub](https://github.com/greatscottgadgets/hackrf/blob/main/hardware/hackrf-one/hackrf-one.kicad_pcb) 显示设计文件为 **4.4 MB**。\
[Circuit World](https://heypcb.ai/world/b/ace4557c4f0f) 显示电路板尺寸为 **120 × 75 mm**。

![GitHub 上的 HackRF One PCB 文件页面与 Circuit World 中的 HackRF 板卡页面](low%20cost%20software%20radio%20platform.jpg)

**配图信息 / Image details**

图中上半部分是 GitHub 文件页：

- 路径：`hackrf / hardware / hackrf-one / hackrf-one.kicad_pcb`
- 文件大小：**4.4 MB**
- GitHub 提示：*Sorry about that, but we can’t show files that are this big right now.*\
  抱歉，我们目前无法显示这么大的文件。

下半部分是 Circuit World 中的 **hackrf** 页面：

- 作者：**greatscottgadgets**
- 简介：low cost software radio platform（低成本软件无线电平台）
- 标签页：**Board / Remixes 1 / Issues / Pull requests**
- 操作按钮：**Open in editor**、**Design files 1.1 MB**、**Gerber files**
- 板卡尺寸：**120 × 75 mm**
- 元器件：**437 parts**
- 网络：**379 nets**
- 许可证：**CERN-OHL-P v2**
- 检查信息：**Fixed by HeyPCB · DRC 22 → 2 · ERC ✓**
- 剩余提示：2 DRC problems left, the author’s own（剩余 2 个 DRC 问题属于原作者自己的设计情况）
- 检查工具：KiCad 10.0.8，检查日期为 2026 年 12 月 10 日。

***

## 2. 一个来自 GitHub Issue 的真实需求 / A Real Need from a GitHub Issue

### English Original

In [GitHub issue #836](https://github.com/greatscottgadgets/hackrf/issues/836), someone wanted to fit that board inside a three-inch tube. That’s 76.2 mm across for a 75 mm board, and you still have to fit the components.

They asked if anyone could make it smaller.

What if you could reply with a redesigned board?

### 中文翻译

在 [GitHub Issue #836](https://github.com/greatscottgadgets/hackrf/issues/836) 中，有人想把这块板子放进一根直径 **3 英寸**的管子里。3 英寸等于 **76.2 mm**，而板子本身已经是 **75 mm** 宽；除此之外，还要给板上的元器件留出空间。

于是他询问是否有人能把这块板子做得更小。

如果你可以直接用一块重新设计后的电路板来回复这个问题，会怎么样？

***

## 3. 把 Issue、Remix 和 Pull Request 带到硬件设计中 / Bringing GitHub-like Workflows to PCB Design

### English Original

Today we’re bringing Issues, Remixes, and Pull Requests to HeyPCB’s Circuit World. You can fork a PCB, edit it in your browser, and send the changes back to its designer for review.

### 中文翻译

今天，我们把 **Issues（议题）**、**Remixes（衍生改版）** 和 **Pull Requests（拉取请求）** 带到了 HeyPCB 的 Circuit World 中。你可以 Fork 一块 PCB，在浏览器里编辑它，再把修改发回给原设计师审核。

![GitHub 工作流与 Circuit World 工作流对比：Issue、Fork/Remix、Pull Request](Software%20Workflow%20vs%20Hardware%20Workflow.jpg)

**配图：软件协作与硬件协作的对应关系 / Image: Software Workflow vs Hardware Workflow**

| GitHub 软件项目                                                                         | Circuit World 硬件项目                                                       |
| ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| **Issue**：Support six motors（议题：支持六个电机）                                             | **Issue**：Support six motors；说明为 *This board drives four.*（这块板子只能驱动四个电机） |
| **Fork**：`charles/pocket-drone` → `justin/pocket-drone`                             | **Fork → Remix**：输入提示词 *Add two motors.*（增加两个电机）                         |
| **Pull Request**：修改 `motors.h`，将 `#define MOTOR_COUNT 4` 改为 `#define MOTOR_COUNT 6` | **Pull Request**：电路板从 **4 MOTORS** 变为 **6 MOTORS**                       |

这张图表达的核心是：软件项目通过代码分支和 PR 协作，硬件项目则可以通过 PCB 衍生设计和板级差异对比来协作。

***

## 4. Fork 一个物理对象意味着什么？/ What Does It Mean to Fork a Physical Object?

### English Original

So what does it mean to fork a physical object?

Let’s take an open-source quadcopter and turn it into a hexacopter.

In firmware, you might start by changing `MOTOR_COUNT` from 4 to 6.

But where do you solder the two additional motors? How do you drive them? And where do you physically mount them?

On this particular drone, the circuit board itself is the frame.

### 中文翻译

那么，Fork 一个物理对象到底意味着什么？

让我们以一架开源四旋翼无人机为例，把它改成六旋翼无人机。

在固件中，你也许可以先把 `MOTOR_COUNT` 从 **4** 改成 **6**。

但额外的两个电机应该焊接在哪里？用什么电路驱动？又要在物理结构上安装在什么位置？

对于这款无人机来说，**电路板本身就是机架**。

![Circuit World 中的 Pocket Drone 页面及其三个 Remix 版本](A%20quadcopter%20with%20the%20frame%20built%20into%20the%20PCB.jpg)

**配图信息 / Image details**

页面标题为 **Pocket Drone**：

- 作者：**Charles（@charles）**
- 版本数：**8 versions**
- 描述：*A quadcopter with the frame built into the PCB.*（一架把机架集成进 PCB 的四旋翼飞行器。）
- 标签页：**Board**、**Remixes 3**、**Issues 5**、**Pull requests 4**

图中列出了三个衍生版本：

1. **Compact quad**（紧凑四旋翼）\
   by Justin · from the latest version · Dec 13
2. **Prop guards**（螺旋桨保护圈版）\
   by Justin · from the latest version · Dec 10
3. **Six motors**（六电机版）\
   by Justin · from the latest version · Dec 8\
   Parts **98 → 106**（元器件数量从 98 增加到 106）

***

## 5. 同一个原始设计，可以长出不同变体 / Variations from One Original Design

### English Original

What if you wanted a smaller drone? Or integrated propeller guards? Or two additional motors to carry a heavier payload?

Each of these variations started with the same original design and a different prompt to HeyPCB.

We call them Remixes.

And if you’re looking at the image above thinking, “I want the six-motor version with the propeller guards,” you can fork that version and start from there.

But what if the original designer wants your improvements too?

### 中文翻译

如果你想要一架更小的无人机呢？或者想要一体化的螺旋桨保护圈？又或者想增加两个电机，以承载更重的载荷？

每一种变体都来自同一个原始设计，区别只在于给 HeyPCB 的提示词不同。

我们把这些变体称为 **Remixes（衍生改版）**。

如果你看着上面的图片心想：“我想要带螺旋桨保护圈的六电机版本”，你可以直接 Fork 那个版本，并从它开始继续修改。

但如果原设计师也希望吸收你的改进，该怎么办？

***

## 6. 硬件的 Diff 长什么样？/ What Does a Hardware Diff Look Like?

### English Original

## What does a hardware diff look like?

### 中文翻译

## 硬件的差异对比是什么样子？

![Pull Request #14：Add two motor outputs，对比当前四电机板与增加两个电机输出后的六电机板](Add%20two%20motor%20outputs.jpg)

**配图信息 / Image details**

这是编号为 **#14** 的 Pull Request：

- 标题：**Add two motor outputs #14**（增加两个电机输出）
- 状态：**Open**
- 发起人：Justin
- 发起时间：Dec 17（12 月 17 日）
- 当前标签：**Changes**（更改）
- 差异说明：**What would change / Compared with your board as it is now.**\
  将会发生什么变化：与当前板子进行比较。
- 新增元器件 / Parts added：\
  **Q5, Q6, D10, D11, R32, R33, J9, J10**

下方两张 PCB 对比图分别是：

- 左侧：**YOUR BOARD NOW**（你当前的板子）——四旋翼，电机标识为 M1–M4。
- 右侧：**WITH THIS PULL REQUEST**（应用此拉取请求后）——六旋翼，新增 M5、M6 两条机臂和电机输出。

***

## 7. 一个真实的四旋翼改六旋翼 PR / An Actual Quadcopter-to-Hexacopter PR

### English Original

Here’s an actual pull request to turn a quadcopter into a hexacopter.

**4 → 6 motors.**\
**98 → 106 components.**

Two additional motor driver circuits, new copper traces, and a redesigned board outline to accommodate two new arms.

A software engineer reviewing a pull request might ask whether a new function breaks an existing feature.

A hardware engineer might ask whether the traces can handle the additional current, whether the power supply can support six motors, or whether the propellers will collide.

These are the kinds of conversations we want engineers to have before a single board is manufactured.

### 中文翻译

下面是一个真实的 Pull Request，用于把四旋翼无人机改成六旋翼无人机。

- **电机数量：4 → 6**
- **元器件数量：98 → 106**

改动包括：增加两路电机驱动电路、加入新的铜箔走线，并重新设计电路板外形，以容纳两条新增机臂。

审查 Pull Request 的软件工程师可能会问：新函数会不会破坏已有功能？

硬件工程师则可能会问：这些走线能否承受增加后的电流？电源能否支持六个电机？螺旋桨之间会不会碰撞？

我们希望工程师在任何一块实体板被制造出来之前，就先开展这些讨论。

***

## 8. 从全球已有硬件设计开始 / Start with Hardware Already Built by Others

![Circuit World 浏览页面：搜索 42,305 块板卡，按机器人、无人机、3D 打印、电机控制、键盘、音频、RF 等类别浏览](Find%20a%20board%20someone%20already%20built%2C%20and%20start%20yours%20from%20it.jpg)

**配图信息 / Image details**

Circuit World 浏览页显示：

- 标语：**Find a board someone already built, and start yours from it.**\
  找到别人已经做好的板子，并从它开始做自己的设计。
- 可查看：**See every board on a map**、**Swipe through boards**
- 搜索框：可描述板子，或按名称搜索 **42,305** 个板卡。
- 分类包括：**Robotics、Drones & RC、3D printing & CNC、Motor control、Keyboards、Audio、Music & synths、RF**
- Popular 区域展示的部分项目：
  - **open-source-rover** by nasa-jpl
  - **hackrf** by greatscottgadgets
  - **hackrf: operacake** by greatscottgadgets
  - **the-open-book** by joeycastillo
  - **deskhop** by hrvach
- 页面还提供按平台浏览，包括 ESP32、Arduino / AVR、RP2040、STM32、Raspberry Pi、FPGA、RISC-V、ESP8266、nRF52、Teensy 等。

### English Original

Every one of these boards represents a problem someone has already spent time solving.

The next time you’re designing a flight controller, a mechanical keyboard, or a robotic arm, you can start with the work of thousands of engineers around the world.

And when you figure out something they haven’t, you can contribute it back.

### 中文翻译

这里的每一块板子，都代表着某个人已经投入时间解决过的一个问题。

下一次当你设计飞控、机械键盘或机械臂时，你可以从全球数千名工程师已经完成的工作出发。

而当你找到了他们尚未实现的解决方案时，也可以把自己的成果贡献回去。

***

## 9. 回到 HackRF One 的三英寸管子问题 / Back to the HackRF One Tube Question

### English Original

Remember the engineer trying to fit a HackRF One inside a three-inch tube?

Here’s the actual response they received.

> Yes, the HackRF One PCB is 120mm x 75mm, and yes it could be made smaller with some design effort.

We’d love to see the next reply.

“I made one. Here’s the board.”

[Explore Circuit World →](https://heypcb.ai/world)

### 中文翻译

还记得那位想把 HackRF One 放进三英寸管子里的工程师吗？

下面是他收到的真实回复：

> 是的，HackRF One PCB 的尺寸是 120 mm × 75 mm；如果投入一些设计工作，它确实可以被做得更小。

我们很期待看到下一条回复：

“我做了一个。这是板子。”

[探索 Circuit World →](https://heypcb.ai/world)

***

## 三、流程总结 / Process Summary

这篇内容描述的硬件协作流程可以概括为：

1. **提出 Issue**：例如希望把 HackRF One 放进三英寸管子，或让 Pocket Drone 支持六个电机。
2. **Fork / Remix 设计**：复制已有 PCB 工程，在浏览器中通过提示词或手动编辑形成变体。
3. **生成 Pull Request**：把新增电机驱动、走线、板框和元器件等改动整理成可审查的差异。
4. **进行硬件级 Review**：讨论电流承载、电源余量、器件数量、结构安装、螺旋桨碰撞等制造前问题。
5. **合并或继续 Remix**：原作者可以接受改进，社区也可以基于某个变体继续分叉。
6. **回馈社区**：当设计者解决了原项目尚未解决的问题后，再把新设计或修改提交回去。

***

## 四、相关链接 / Links

- 原推文 / Original post：<https://x.com/heypcbai/status/2134062353029480502>
- X 长文 / Article：<https://x.com/i/article/2134054259864043520>
- HackRF One PCB 文件：<https://github.com/greatscottgadgets/hackrf/blob/main/hardware/hackrf-one/hackrf-one.kicad_pcb>
- GitHub Issue #836：<https://github.com/greatscottgadgets/hackrf/issues/836>
- Issue 中的回复评论：<https://github.com/greatscottgadgets/hackrf/issues/836#issuecomment-787530513>
- Circuit World 中的 HackRF：<https://heypcb.ai/world/b/ace4557c4f0f>
- Circuit World 首页：<https://heypcb.ai/world>

## 五、配图原图 / Image Sources

1. 封面图：<https://pbs.twimg.com/media/HZ20rsUboAAVmG4.jpg>
2. HackRF GitHub 与 Circuit World 页面：<https://pbs.twimg.com/media/HZ2zl69bcAAEir0.jpg>
3. GitHub 与 Circuit World 工作流对比：<https://pbs.twimg.com/media/HZ2zl68aYAAdlD7.jpg>
4. Pocket Drone Remix 列表：<https://pbs.twimg.com/media/HZ2zl7oa0AApz8L.jpg>
5. Pull Request #14 硬件差异：<https://pbs.twimg.com/media/HZ2zl7nbQAAz2M-.jpg>
6. Circuit World 浏览页：<https://pbs.twimg.com/media/HZ2zl7vawAIl-jO.jpg>
