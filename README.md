# Smart-Rider-Copilot
基于 OpenClaw 架构的个人外卖智能助手，支持智能接单评估、实时多点路线优化、私人避坑知识库、防超时动态预警等。


# 🛵 Smart Rider Copilot (智能骑手副驾)

基于 OpenClaw 架构打造的**个人外卖配送智能 AI 助手**。
通过结合 iOS 原生快捷指令、OwnTracks 后台定位与高德地图 API，为外卖骑手提供**智能接单评估**、**多单动态路径规划（TSP）**、**实时防超时预警**以及**私人避坑知识库**，旨在最大化骑手的单位时间收益并降低超时率。

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Python](https://img.shields.io/badge/python-3.10%2B-green.svg)
![iOS](https://img.shields.io/badge/iOS-Shortcuts-black.svg)

## ✨ 核心特性 (Features)

1. **📱 零代码侵入终端**：借助 iPhone 快捷指令与 Siri，实现骑行过程中的全语音交互，无需频繁触控屏幕。
2. **📍 永不掉线的无感定位**：集成 OwnTracks 作为独立 Node，绕过 iOS 杀后台机制，以极低功耗实时同步骑手 GPS 坐标。
3. **🧠 动态多单串联规划 (VRP/TSP)**：手里捏着 5 个单不知道先送哪个？助手基于高德骑行算路 API，瞬间为你计算出全局最优的防超时路线。
4. **🛡️ 私人避坑知识库**：“某小区不让进电梯”、“某商家出餐极慢”。一键语音录入你的送单经验，下次接单自动触发 ETA 预警冗余。

## 🏗️ 系统架构 (Architecture)

*(基于中心化云网关与分布式终端节点的调度架构)*
```mermaid
graph TD
    %% 定义样式
    classDef cloud fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    classDef device fill:#f3e5f5,stroke:#4a148c,stroke-width:2px;
    classDef api fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px;
    classDef db fill:#fff3e0,stroke:#e65100,stroke-width:2px;

    %% 手机终端层 (iOS Device)
    subgraph iOS_Device ["📱 骑手终端 (iPhone Node)"]
        A1[OwnTracks App] -->|后台静默上报 实时GPS| B1(Location Webhook)
        A2[iOS 快捷指令/Siri] -->|语音输入/接单指令| B2(Command Webhook)
        A2 <-->|唤醒导航/语音播报| A3[高德地图 App]
    end
    class iOS_Device device

    %% 云端网关层 (Cloud Gateway)
    subgraph Cloud_Gateway["☁️ OpenClaw Gateway (国内云服务器)"]
        B1
        B2
        
        B1 --> C1{定位管理器 Location Manager}
        C1 -->|WGS84 转 GCJ02| C2[实时坐标缓存]
        
        B2 --> C3{意图解析调度 Agent Dispatcher}
        
        C3 --> D1[算路引擎 Routing Engine]
        C3 --> D2[防超时监控 ETA Monitor]
        
        C2 --> D1
        C2 --> D2
    end
    class Cloud_Gateway cloud

    %% 外部服务层 (External APIs)
    subgraph External_Services["🌐 外部服务层 (APIs)"]
        E1[高德地图开放平台]
        E2[大语言模型 DeepSeek/Qwen]
    end
    class External_Services api

    D1 <-->|骑行测距/批量算路| E1
    C3 <-->|复杂调度/策略决策| E2

    %% 存储层 (Databases)
    subgraph Databases["🗄️ 存储层 (Data Storage)"]
        F1[(PostGIS 空间数据库)]
        F2[(本地避坑经验库 Vector DB)]
    end
    class Databases db

    C2 -->|轨迹沉淀| F1
    D1 <-->|查询周边禁停/慢出餐点| F2
    C3 -->|写入新经验| F2
```

## 🚀 部署指南 (Getting Started)

### 1. 环境准备
* 一台中国大陆的云服务器 (建议 2C4G，Ubuntu 22.04)
* Python 3.10+
* 注册 [高德地图开放平台](https://lbs.amap.com/) 并获取 Web 服务 API Key
* iPhone 手机一台，并安装[OwnTracks](https://owntracks.org/) 和“快捷指令” App。

### 2. 云端 Gateway 部署
\`\`\`bash
# 克隆仓库
git clone https://github.com/YourUsername/Smart-Rider-Copilot.git
cd Smart-Rider-Copilot

# 安装依赖
pip install -r requirements.txt

# 配置环境变量 (请参考 .env.example 修改为你的真实配置)
cp .env.example .env

# 启动服务
python gateway_server.py
\`\`\`

### 3. iOS 终端配置
1. **配置 OwnTracks**：将模式设置为 `HTTP`，URL 指向你云服务器的 `/api/location` 接口，开启持续定位。
2. **导入快捷指令**：点击[此处链接 (待补充你的iCloud分享链接)] 下载并导入本项目定制的 iOS 快捷指令。
3. **唤醒词设置**：建议将唤醒词设置为“嘿Siri，接单规划”。

## 📂 目录结构 (Directory Structure)

\`\`\`text
Smart-Rider-Copilot/
├── gateway/                 # 云端核心逻辑
│   ├── api_server.py        # Webhook 接收端 (FastAPI/Flask)
│   ├── route_engine.py      # TSP多点算路引擎 (对接高德API)
│   ├── agent_dispatcher.py  # AI调度与意图识别
│   └── geo_utils.py         # WGS84与GCJ02坐标转换工具
├── database/                # 本地经验库模型
├── ios_shortcuts/           # iOS 快捷指令配置文件/图文教程
├── tests/                   # 单元测试
├── .env.example             # 环境变量示例
├── requirements.txt         # 依赖清单
└── README.md
\`\`\`

## ⚠️ 声明与合规 (Disclaimer)
* 本项目仅作个人技术研究与效率提升使用，不涉及对平台（美团/饿了么等）的数据抓取或逆向工程。
* **安全第一**：骑行请严格遵守交通法规，AI 计算的路线仅供参考，切勿盲目追求速度而忽视安全！

## 🤝 贡献 (Contributing)
欢迎提交 Pull Request 或 Issue 讨论！如果你有更好的算路算法或避坑逻辑，期待你的分享。
