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

## 1. 产品简介
​「自便」是一款自主、便捷的“卡片式”知识点抽背应用。先选卡，再抽背，记没记牢，一测便知。

## 2. 产品定位
本产品面向备考人群，提供以卡片式抽背为核心的知识点自测工具，帮助用户检验知识掌握情况、发现薄弱知识点，并据此调整自身的背诵安排。

## 3. 设计理念
**自主**：用户完全掌握学习主动权，可以自由选择背诵时间与内容。不采用间隔重复算法，不强制复习，不干预用户的日常学习安排。

**便捷**：采用移动端优先的界面设计，操作逻辑直观清晰。用户只需访问网站即可开始学习，无需额外配置，开箱即用。

## 4. 核心使用流程

1. **选择抽背内容**：用户从「卡组仓库」中选择需要抽背的卡组
3. **开始抽背任务**：用户开始抽背，依次完成以下操作：
   - 卡片正面查看题目（Question）
   - 用户主动回忆内容
   - 卡片反面查看答案（Answer）
   - 评价背诵情况：认识、模糊、忘记
   - 进入下一张卡片
4. **完成本轮抽背**：当本轮抽背的全部卡片均完成后，本次抽背任务结束。
