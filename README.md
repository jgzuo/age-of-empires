# ⚔️ Age of Empires - 帝国时代

<div align="center">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Canvas](https://img.shields.io/badge/Canvas-000000?logo=html5&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

**A browser-based real-time strategy game demo inspired by Age of Empires**

一个基于浏览器的实时战略游戏demo，灵感来自帝国时代

[在线体验](https://jgzuo.github.io/age-of-empires/) · [关于本项目](#关于) · [报告问题](../../issues)

</div>

---

## 语言 / Language

[🇨🇳 中文](#中文) | [🇬🇧 English](#english)

---

## 中文

### ✨ 特性

- **🏰 经典RTS玩法**：资源采集、建筑建造、单位生产、实时战斗
- **💼 完整经济系统**：木材、食物、黄金、石头四种资源
- **🏗️ 丰富建筑类型**：城镇中心、兵营、房屋、农田、伐木场、采矿场
- **⚔️ 多样化单位**：村民、士兵、侦察兵，各具特色
- **🗺️ 实时小地图**：掌控全局，战略规划
- **🎵 沉浸音效**：采集、建造、训练、战斗音效
- **📱 响应式设计**：支持PC和移动端
- **⚡ 轻量级实现**：单文件，无依赖，即开即玩

### 🎮 游戏操作

| 操作 | 说明 |
|------|------|
| **左键点击** | 选择单位/建筑 |
| **右键点击** | 移动/攻击/采集资源 |
| **WASD / 方向键** | 移动视角 |
| **鼠标滚轮** | 缩放地图 |
| **空格** | 暂停/继续 |
| **ESC** | 返回主菜单 |

### 🎯 核心玩法

#### 1. 资源系统
- **🪵 木材** - 采集树木，用于建筑
- **🌾 食物** - 农田生产或采集，训练单位
- **💰 黄金** - 训练高级单位
- **🪨 石头** - 建造防御建筑

#### 2. 建筑系统
| 建筑 | 功能 | 人口 |
|------|------|------|
| 🏛️ 城镇中心 | 训练村民、存放资源 | +5 |
| ⚔️ 兵营 | 训练士兵、侦察兵 | - |
| 🏠 房屋 | 增加人口上限 | +5 |
| 🌾 农田 | 自动产生食物 | - |
| 🪓 伐木场 | 木材收集点 | - |
| ⛏️ 采矿场 | 石头/金矿收集点 | - |

#### 3. 单位系统
| 单位 | 成本 | 生命值 | 攻击力 | 特殊能力 |
|------|------|--------|--------|----------|
| 👨‍🌾 村民 | 🌾50 | 50 | 3 | 可采集资源、建造建筑 |
| ⚔️ 士兵 | 🌾60 💰20 | 100 | 12 | 战斗单位 |
| 🐎 侦察兵 | 🌾80 | 60 | 5 | 高速度，视野广 |

#### 4. 游戏进程
1. **初期**：采集资源，建造房屋增加人口
2. **中期**：建立兵营，训练军队
3. **后期**：扩张领土，控制战略要地

### 🚀 快速开始

#### 在线体验
访问 [GitHub Pages](https://jgzuo.github.io/age-of-empires/) 立即游玩。

#### 本地运行
```bash
# 克隆仓库
git clone https://github.com/jgzuo/age-of-empires.git

# 进入项目目录
cd age-of-empires

# 用浏览器打开 index.html
# 或使用本地服务器
python -m http.server 8000
# 然后访问 http://localhost:8000
```

### 🛠️ 技术栈

- **HTML5 Canvas** - 游戏渲染引擎
- **Vanilla JavaScript (ES6+)** - 游戏逻辑
- **Web Audio API** - 音效系统
- **CSS3** - 精美UI界面
- **RequestAnimationFrame** - 游戏循环

### 📦 项目结构

```
age-of-empires/
├── index.html          # 主游戏文件（完整实现）
├── README.md           # 项目文档（本文件）
├── about.html          # 关于页面
├── assets/             # 资源文件夹
│   └── sounds/         # 音效文件（程序生成）
└── .gitignore          # Git忽略文件
```

### 🎨 设计特点

1. **视觉设计**
   - 淡雅配色方案
   - 白色外框容器
   - 清晰的资源栏UI
   - 实时小地图

2. **游戏机制**
   - 资源管理和经济系统
   - 单位AI（自动采集、返回）
   - 建筑系统（进度条、训练队列）
   - 人口限制机制

3. **音频系统**
   - 程序生成音效
   - 无需外部音频文件
   - 动作反馈音效

### 📊 游戏数据

| 项目 | 数值 |
|------|------|
| 代码行数 | 1,500+ |
| 单位类型 | 3种 |
| 建筑类型 | 6种 |
| 资源类型 | 4种 |
| 地图尺寸 | 2000x2000 |

### 🐛 已知限制

这是一个demo版本，功能相对简化：
- 无敌方AI
- 无科技树
- 无战役模式
- 无多人联机

### 📝 开发路线

- [ ] 添加敌方AI
- [ ] 实现科技研发
- [ ] 添加更多单位类型
- [ ] 战役模式
- [ ] 多人对战
- [ ] 存档系统

### 🤝 贡献

欢迎提交 Issue 和 Pull Request！

### 📄 许可证

本项目采用 [MIT License](LICENSE) 开源协议。

### 🙏 致谢

- 灵感来源于经典游戏 [Age of Empires](https://www.ageofempires.com/) by Microsoft
- 使用 HTML5 Canvas 和 Web Audio API 开发
- 部署在 GitHub Pages

---

## English

### ✨ Features

- **🏰 Classic RTS Gameplay**: Resource gathering, building construction, unit production, real-time combat
- **💼 Complete Economy**: Four resources - Wood, Food, Gold, Stone
- **🏗️ Rich Building Types**: Town Center, Barracks, Houses, Farms, Lumber Camps, Mining Camps
- **⚔️ Diverse Units**: Villagers, Soldiers, Scouts - each with unique abilities
- **🗺️ Real-time Minimap: Strategic overview and planning
- **🎵 Immersive Audio**: Gathering, building, training, and combat sound effects
- **📱 Responsive Design**: Supports PC and mobile devices
- **⚡ Lightweight: Single-file implementation, no dependencies

### 🎮 Controls

| Action | Description |
|--------|-------------|
| **Left Click** | Select units/buildings |
| **Right Click** | Move/Attack/Gather resources |
| **WASD / Arrow Keys** | Move camera |
| **Mouse Wheel** | Zoom map |
| **Space** | Pause/Resume |
| **ESC** | Return to main menu |

### 🎯 Core Gameplay

#### 1. Resource System
- **🪵 Wood** - Gather from trees, used for buildings
- **🌾 Food** - Farm production or gathering, train units
- **💰 Gold** - Train advanced units
- **🪨 Stone** - Build defensive structures

#### 2. Building System
| Building | Function | Population |
|----------|----------|------------|
| 🏛️ Town Center | Train villagers, store resources | +5 |
| ⚔️ Barracks | Train soldiers, scouts | - |
| 🏠 House | Increase population cap | +5 |
| 🌾 Farm | Generate food | - |
| 🪓 Lumber Camp | Wood gathering point | - |
| ⛏️ Mining Camp | Stone/Gold gathering point | - |

#### 3. Unit System
| Unit | Cost | HP | Attack | Special |
|------|------|----|--------|---------|
| 👨‍🌾 Villager | 🌾50 | 50 | 3 | Can gather, build |
| ⚔️ Soldier | 🌾60 💰20 | 100 | 12 | Combat unit |
| 🐎 Scout | 🌾80 | 60 | 5 | High speed, vision |

#### 4. Game Progression
1. **Early**: Gather resources, build houses for population
2. **Mid**: Build barracks, train army
3. **Late**: Expand territory, control strategic points

### 🚀 Quick Start

#### Play Online
Visit [GitHub Pages](https://jgzuo.github.io/age-of-empires/) to play instantly.

#### Run Locally
```bash
# Clone repository
git clone https://github.com/jgzuo/age-of-empires.git

# Enter project directory
cd age-of-empires

# Open index.html in browser
# Or use local server
python -m http.server 8000
# Then visit http://localhost:8000
```

### 🛠️ Tech Stack

- **HTML5 Canvas** - Game rendering engine
- **Vanilla JavaScript (ES6+)** - Game logic
- **Web Audio API** - Sound effects
- **CSS3** - Beautiful UI
- **RequestAnimationFrame** - Game loop

### 📦 Project Structure

```
age-of-empires/
├── index.html          # Main game file (complete implementation)
├── README.md           # Project documentation (this file)
├── about.html          # About page
├── assets/             # Assets folder
│   └── sounds/         # Sound effects (programmatically generated)
└── .gitignore          # Git ignore file
```

### 🎨 Design Highlights

1. **Visual Design**
   - Elegant color scheme
   - White container frame
   - Clear resource bar UI
   - Real-time minimap

2. **Game Mechanics**
   - Resource management and economy
   - Unit AI (auto-gathering, returning)
   - Building system (progress bars, training queues)
   - Population limit mechanics

3. **Audio System**
   - Procedurally generated sound effects
   - No external audio files needed
   - Action feedback sounds

### 📊 Game Stats

| Item | Value |
|------|-------|
| Lines of Code | 1,500+ |
| Unit Types | 3 |
| Building Types | 6 |
| Resource Types | 4 |
| Map Size | 2000x2000 |

### 🐛 Known Limitations

This is a demo version with simplified features:
- No enemy AI
- No tech tree
- No campaign mode
- No multiplayer

### 📝 Development Roadmap

- [ ] Add enemy AI
- [ ] Implement technology research
- [ ] Add more unit types
- [ ] Campaign mode
- [ ] Multiplayer battles
- [ ] Save/Load system

### 🤝 Contributing

Issues and Pull Requests are welcome!

### 📄 License

This project is licensed under the [MIT License](LICENSE).

### 🙏 Acknowledgments

- Inspired by the classic game [Age of Empires](https://www.ageofempires.com/) by Microsoft
- Built with HTML5 Canvas and Web Audio API
- Hosted on GitHub Pages

---

<div align="center">

**如果喜欢这个项目，请给一个 ⭐️ Star！**

**If you like this project, please give it a ⭐️ Star!**

Made with ❤️ by [jgzuo](https://github.com/jgzuo)

</div>
