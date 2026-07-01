# 🎮 坦克大战 (Battle City)

一个使用纯 HTML5 Canvas + JavaScript 实现的经典坦克大战游戏。

## 🕹️ 游戏特色

- **经典玩法**：重温红白机经典坦克大战
- **4种地图布局**：每关随机切换不同风格的地图
- **道具系统**：速度⚡、火力★、生命♥、护盾🛡
- **粒子特效**：爆炸和射击的粒子效果
- **音效反馈**：基于 Web Audio API 的简易音效
- **难度递增**：敌人速度和数量随关卡提升
- **双发模式**：收集火力道具可升级为双发

## 🎯 操作说明

| 按键 | 功能 |
|------|------|
| ↑↓←→ / WASD | 移动坦克 |
| 空格 | 开火 |
| P | 暂停/继续 |
| R | 重新开始 |

## 🏆 游戏规则

1. 保护地图底部的基地🦅不被摧毁
2. 消灭关卡中所有敌方坦克即可过关
3. 击毁砖墙和敌人有几率掉落道具
4. 基地被毁或生命耗尽则游戏结束

## 🚀 运行方式

直接在浏览器中打开 `index.html` 即可开始游戏。

```bash
# 或者使用任意 HTTP 服务器
npx serve .
# 或
python -m http.server 8000
```

## 📁 项目结构

```
tank-battle/
├── index.html    # 游戏主文件（包含 HTML/CSS/JS）
└── README.md     # 项目说明
```

## 🛠️ 技术栈

- HTML5 Canvas
- Vanilla JavaScript (ES6+)
- Web Audio API
- 零依赖，纯前端实现

🤖 Generated with [Claude Code](https://claude.com/claude-code)
