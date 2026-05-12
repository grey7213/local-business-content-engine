# local-business-content-engine

面向本地生活商家的 7 天内容获客 Skill。

它把一份门店 brief 转成完整交付包：内容日历、短视频脚本、小红书笔记、朋友圈/社群文案、私域成交话术、活动套餐和复盘表。目标不是只生成几条文案，而是把“内容发布 -> 私信承接 -> 到店转化 -> 复盘迭代”串成一个可执行流程。

## 目录

```text
local-business-content-engine/
├── local-business-content-engine/        # Skill 本体
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   ├── assets/demo-brief.json
│   ├── references/
│   └── scripts/generate_local_business_pack.py
├── demo-output/local-business-content-pack/ # 已生成的样例结果
└── docs/
    ├── forum-post.md
    ├── money-plan.md
    └── contest-notes.md
```

## 快速运行

```powershell
python .\local-business-content-engine\scripts\generate_local_business_pack.py `
  --brief .\local-business-content-engine\assets\demo-brief.json `
  --out .\demo-output\local-business-content-pack
```

运行后会生成：

- `00-summary.md`
- `01-calendar.md`
- `02-short-video-scripts.md`
- `03-xiaohongshu-notes.md`
- `04-wechat-posts.md`
- `05-private-chat-sop.md`
- `06-offer-design.md`
- `07-review-table.md`
- `08-delivery-note.md`
- `brief.used.json`

## 适用场景

- 本地商家想连续 7 天做抖音、视频号、小红书和私域内容，但不知道每天发什么。
- 内容运营服务方要快速给咖啡店、美甲店、付费自习室、健身房、宠物店等客户交付一套可执行方案。
- 个人想用 Skill 把“写文案”升级成“获客工作流交付”。

## 合规边界

这个 Skill 不做刷量、不写虚假评价、不制造假排队/假名额，不承诺考试通过、收益增长、疗效等结果。所有价格、库存、名额和客户案例都需要由商家确认后再发布。

## 参赛说明

本仓库用于 TRAE SOLO 技能创作赛投稿。论坛投稿正文在 `docs/forum-post.md`，商业化执行方案在 `docs/money-plan.md`。
