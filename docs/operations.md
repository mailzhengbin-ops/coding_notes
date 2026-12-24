## 规范驱动开发（SDD）
```text
docs/
├── README.md
│
├── product/
│   ├── overview.md
│   └── pages/
│       ├── app/
│       │   ├── homepage.md
│       │   ├── deck-selection.md
│       │   ├── statistics.md
│       │   ├── mistake-book.md
│       │   └── settings.md
│       │
│       └── admin/
│           ├── dashboard.md
│           ├── user-management.md
│           ├── deck-management.md
│           └── system-settings.md
│
└── domain/
    ├── content-management.md
    ├── user-permission.md
    └── recitation.md
```

# Product Overview

## 1. 产品简介（Introduction）

自便抽背是一个以主动回忆为核心的知识点抽背应用，帮助用户自主检验知识掌握情况，了解自身背诵效果。

## 2. 产品定位（Positioning）

明确产品希望成为什么样的工具，以及核心价值。

## 3. 目标用户（Target Users）

明确产品的服务对象，例如：
- Guest（游客）
- Registered User（注册用户）
- Admin（管理员）

## 4. 设计理念（Design Principles）

明确产品设计应遵循的核心原则：
- 自由
- 便捷

## 5. 核心功能（Core Features）

概括产品具备的核心能力：
- 卡组管理
- 章节管理
- 知识抽背
- 错题本
- 学习统计
- 用户管理

## 6. 产品结构（Product Structure）

概括产品的页面组织：

### App
- 背诵页
- 选卡页
- 统计页
- 错题本
- 设置页

### Admin
- 管理仪表盘
- 用户管理
- 卡组管理
- 系统设置

## 设计理念

### 自由

用户完全掌握学习主动权，自由选择背诵时间与内容；不采用间隔重复算法，不强制复习，不干预用户的日常学习安排。

### 便捷

界面设计采用移动端优先，操作逻辑直观清晰，只需访问网站即可开始学习。无需额外配置，开箱即用。





