# 三体 · Three-Body

**实时生成艺术｜Real-time Generative Art**  
支持 Windows 桌面、游戏手柄与 PC VR。

本项目通过计算机模拟，实时生成三颗球体以万有引力为基础的混沌运动，并通过加入有限约束，使“三体”系统得以持续运行。观众可以在虚拟空间中自由移动，从不同角度观看球体运动、逐渐积累的发光轨迹及其水面倒影。

系统初始条件的微小差异会在持续演化中逐渐放大，使每次运行都展开不同的视觉过程。作品以物理机制为基础，对运动约束、光色和轨迹进行了面向视觉体验的设计。本项目不是科学用途的真实物理模拟，也不用于精确预测天体运动。



## 下载体验

**[下载 Windows 测试版](https://github.com/Jim010010/three-body-chaotic-motion/releases/latest)**

当前程序版本为 **2.0.1**，新增普通游戏手柄控制，改进 VR 与桌面控制切换，并更新启动所需的运行依赖。

下载后请完整解压，保留全部文件和文件夹。

- **桌面／游戏手柄观看**：运行 `Start-Desktop.cmd`。
- **VR 观看及控制切换**：先完成头显 PC 串流连接，再运行 `ThreeBody.exe`。运行期间保持头显连接。
- 点击“开始体验”或按开始键后，等待两秒，球体开始运动。

## 体验选项

- **色调**：能量激发、蓝调。
- **显示内容**：只显示三体、只显示轨迹、二者同时显示。
- **轨迹形态**：随能量变化、均匀。
- **界面语言**：中文、English。

## 操作方式

**键盘与鼠标**

WASD 移动，鼠标观察，空格暂停／继续，M 打开选项。菜单中用方向键选择和切换，Enter 确认，Esc 退出程序。

**游戏手柄**

左摇杆移动，右摇杆观察，A 开始／暂停／确认，B 或 Start 打开或关闭选项。方向键操作菜单，开始画面可按 Y 切换语言。按键名称采用 Xbox 布局。

**VR 手柄**

左摇杆移动，右摇杆左右转向，右手柄 A 开始／暂停／确认，B 打开选项。用右手柄射线指向按钮，扣动扳机选择。在菜单中选择“继续体验”返回，选择“退出到桌面”退出程序。

已建立 VR 会话时，可通过操作键鼠、游戏手柄或 VR 手柄切换控制方式，VR 输入优先。

## 运行环境

- 64 位 Windows，建议使用已更新的 Windows 11。
- 支持 DirectX 12／Shader Model 6 的显卡，以及适用于该型号的近期稳定版驱动。
- 首次运行前，安装包内 `Engine/Extras/Redist/en-us/vc_redist.x64.exe` 提供的 Microsoft Visual C++ x64 运行库。
- VR 需要完成头显 PC 串流连接，并选择与连接方式匹配的活动 OpenXR 运行时。PICO 可使用 PICO Connect，Quest 可使用 Meta Quest Link 或其他 PC VR 串流方式。

详细配置和操作说明见压缩包内的 `README.md`。

---

## English

**Three-Body** is a real-time generative artwork built with Unreal Engine 5, supporting Windows desktop viewing, gamepad controls and PC VR.

The project simulates the chaotic motion of three spheres governed primarily by Newtonian gravity. A limited set of constraints sustains the system’s ongoing motion. Viewers can move freely through the virtual space, observing the spheres, their accumulating luminous trails and their reflections on the water.

Slight differences in initial conditions grow over time, allowing each run to unfold into a different visual sequence. The artwork draws on physical mechanisms, with motion constraints, light, color and trails shaped for the visual experience.This project is not a scientifically accurate physical simulation and is not intended to precisely predict celestial motion.

### Download and launch

**[Download the Windows demo](https://github.com/Jim010010/three-body-chaotic-motion/releases/latest)**

The current application version is **2.0.1**, adding gamepad controls, improving VR/desktop handoff and updating runtime dependencies.

Extract the complete ZIP before running.

- **Desktop or gamepad**: run `Start-Desktop.cmd`.
- **VR with desktop/gamepad handoff**: connect the headset through PC streaming first, then run `ThreeBody.exe`. Keep the headset connected.
- The spheres begin moving two seconds after starting the experience.

Use WASD and the mouse for desktop viewing. With a gamepad, use the left stick to move, the right stick to look, A to begin/pause/confirm, and B or Start for options. In VR, use the left thumbstick to move, the right thumbstick to turn, A to begin/pause/confirm, and B for options. Point and pull the trigger to select menu buttons.

Options include Energy Excitation or Blue Tone, bodies/trails/both, energy-driven or uniform trails, and English/Chinese.

A 64-bit Windows PC, a DirectX 12 / Shader Model 6 compatible GPU, a recent stable graphics driver and the included Microsoft Visual C++ x64 runtime are required. PC VR also requires working headset streaming and a matching active OpenXR runtime. See the included `README.md` for setup details.
