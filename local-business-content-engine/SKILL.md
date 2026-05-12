---
name: local-business-content-engine
description: Create a monetizable local-business growth content package from a shop profile, including 7-day multi-platform content calendars, short-video scripts, Xiaohongshu notes, WeChat Moments/community copy, private-chat closing scripts, offer design, review tables, delivery notes, and compliance-safe guardrails. Use when helping restaurants, beauty salons, gyms, education studios, pet stores, coworking/self-study rooms, or other local merchants turn their business into actionable content and customer acquisition workflows.
---

# Local Business Content Engine

Use this skill to help a local merchant turn a simple shop profile into a one-week customer acquisition package that can be posted, tested, reviewed, and sold as a service.

The user may be:

- A local business owner who needs content to attract nearby customers.
- A content operator selling AI-assisted content packages to merchants.
- A Skill contest participant who needs a practical, non-code workflow with visible business value.

## Output Goal

Produce a complete, reviewable delivery package:

- Shop diagnosis and buyer angle.
- 7-day multi-platform calendar.
- Short-video scripts for Douyin / WeChat Channels.
- Xiaohongshu note drafts.
- WeChat Moments and community posts.
- Private-chat closing SOP.
- Offer / coupon / membership design.
- KPI review table.
- Client-facing delivery note.

Do not promise guaranteed traffic, revenue, ranking, or conversion. Position outputs as testable content and sales assets.

## Workflow

1. Read the merchant profile.
2. Clarify the target customer, purchase trigger, nearby scenario, and highest-margin offer.
3. Design one weekly campaign theme.
4. Build a platform-specific content matrix:
   - Douyin / WeChat Channels: story-driven short video.
   - Xiaohongshu: search-friendly notes and local decision keywords.
   - WeChat Moments: trust, urgency, customer case, limited offer.
   - Community/private chat: invitation, objection handling, follow-up.
5. Add compliance and brand-safety checks.
6. Generate a review sheet so the merchant can measure what worked.
7. Package the result as a paid deliverable with next-step upsell.

## Fast Path

When a JSON brief exists, run:

```powershell
python .\local-business-content-engine\scripts\generate_local_business_pack.py --brief .\local-business-content-engine\assets\demo-brief.json --out .\demo-output\local-business-content-pack
```

If no brief exists, ask for only these fields, then proceed:

- Business type and city.
- Core offer or best-selling product.
- Target customer.
- Main customer pain.
- Unique advantage.
- Call-to-action channel.

## Quality Bar

The package should feel like work a small merchant would actually pay for:

- Specific to the city, customer, product, and nearby consumption context.
- Written in ready-to-post language, not abstract advice.
- Includes private-domain conversion, not only public-platform content.
- Has measurable review fields: views, saves, inquiries, visits, orders, notes.
- Includes safe boundaries: no fake reviews, fake scarcity, medical/legal claims, or platform rule evasion.

## Paid-Service Packaging

Default pricing for the user to sell:

- Starter: 699 CNY, one 7-day content pack for one shop.
- Pro: 2999 CNY, 4 weekly packs plus review and iteration.
- Monthly operator: 5000-12000 CNY/month, weekly content packs plus private-domain scripts and KPI review.

Suggested upsell:

- Turn the best-performing weekly pack into a repeatable shop SOP.
- Add staff shooting checklist and 30-minute training.
- Add monthly review dashboard.

## Contest Submission Angle

For a Skill contest, emphasize:

- Real scenario: local merchants need daily customer acquisition content.
- Practicality: one brief produces a complete weekly operating package.
- Completion: includes script, sample input, sample output, templates, and review tables.
- Innovation: combines public content, private chat, offer design, and KPI review in one Skill.
- Community impact: non-technical users can build useful Skills for real local businesses.
