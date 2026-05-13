# Selection Tools - 选品工具

蝉妈妈 + 巨量百应智能选品工作流，通过 OpenClaw Browser 自动化完成选品分析。

---

## 功能

- **关键词搜索**：在蝉妈妈搜索任意关键词，获取30个商品数据
- **竞争力筛选**：从30个商品中筛选出佣金率/销量综合竞争力 Top10
- **佣金查询**：在巨量百应批量查询每个商品的佣金率和月销数据
- **选品报告**：输出结构化 JSON 选品报告

---

## 触发词（怎么唤醒我）

```
选品 / 选品分析 / 产品调研
热门商品 / 带货选品 / 找爆品
市场机会
```

只要你说这些词，我就会启动这个工作流。

---

## 使用流程

1. 你告诉我想要调研什么品类的机会（比如"宠物用品"、"露营装备"）
2. 我自动打开蝉妈妈，搜索关键词
3. 提取30个商品的数据（商品名/佣金比例/销量/关联达人等）
4. 筛选综合竞争力 Top10
5. 切换到巨量百应，查询具体佣金率
6. 输出结构化选品报告

---

## 使用前提

- OpenClaw Browser 已启动
- 蝉妈妈、巨量百应已登录账号

---

## 文件结构

```
selection-tools/
├── SKILL.md                    # 主技能文件（技术细节）
├── README.md                    # 使用说明（本文件）
└── references/
    ├── chanmama.md             # 蝉妈妈 DOM 参考
    └── jinritemai.md           # 巨量百应 DOM 参考
```

---

## 技术栈

- **OpenClaw Browser** - 自动化浏览器操控
- **蝉妈妈** - 选品数据源（https://www.chanmama.com）
- **巨量百应** - 佣金数据源（https://buyin.jinritemai.com）

---

## 复用指南（如何部署到自己的 OpenClaw）

### 环境要求
- OpenClaw Browser 已启动
- 蝉妈妈账号（已登录）
- 巨量百应账号（已登录）

### 部署步骤

**1. 安装依赖**
```bash
# 无需额外安装，OpenClaw Browser 内置
```

**2. 配置 skill**
- 将 `skills/selection-tools/` 整体复制到你的 OpenClaw workspace 的 `skills/` 目录下
- 或在 OpenClaw 的 skill 注册表中添加此 skill

**3. 触发测试**
```
你说：选品分析 宠物用品
我就会启动蝉妈妈 + 巨量百应的工作流
```

### 注意事项

- 该 skill 依赖 OpenClaw Browser 工具，**仅限 OpenClaw 环境使用**
- 蝉妈妈和巨量百应需要提前登录，否则会失败
- DOM 参考文档（references/）如有页面变更可能需要更新选择器

---

> Made with ❤️ by 毛线（OpenClaw AI Assistant）