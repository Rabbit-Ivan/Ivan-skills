---
name: benzenith-frontend-design
description: BenZenith 品牌专用前端设计与 UI 实现规范。用于生成或优化 BenZenith 官网、系列页、单品页、品牌故事、展览页、落地页、活动页、电商页面和组件，或根据设计稿、截图、参考链接进行高还原实现。输出 production-grade Next.js/React/Tailwind/HTML/CSS 代码，并强制遵循东方极简、珠宝展陈、水墨结构性视觉和黑金点睛的品牌体系。
---

# BenZenith Frontend Design

## Reference routing

- Always read `references/brand-tokens.md` and `references/ui-recipes.md` before making visual decisions.
- For official-site pages, also read `references/layout-specs-pc.md`, `references/page-templates.md`, and `references/copy-style.md`.
- When ink, grain, texture, or atmospheric backgrounds are involved, read `references/ink-backgrounds.md`.

## Design intent

- Use Eastern minimalism, gallery-like jewelry presentation, structural ink composition, warm neutrals, and restrained gold accents.
- Avoid SaaS dashboards, large colorful gradients, candy colors, excessive rounded cards, heavy glassmorphism, and generic component-library layouts.
- Treat ink and texture as low-contrast composition, never as decorative stickers that compete with the product.

## Modes

### Official-site mode

Use the closest template from `page-templates.md` for Home, Series landing, Product detail, Brand story, or Exhibition pages. Lock the desktop baseline and key spacing from `layout-specs-pc.md`, then define the mobile collapse strategy.

### General branded-surface mode

Use this mode for campaign pages, e-commerce surfaces, standalone components, or screenshot reproduction. Keep the shared tokens and interaction recipes, but do not force an official-site template when the content model does not fit. State any deliberate deviation from the site specification.

## Workflow

1. Identify the page type, target action, input references, and implementation stack.
2. Extract the information hierarchy, module list, layout constraints, and reusable components.
3. Lock tokens, typography, CTA hierarchy, imagery treatment, and responsive behavior before coding.
4. Produce complete runnable code with semantic markup, keyboard access, focus states, contrast, and meaningful image alt text.
5. Self-check brand consistency, spacing, CTA form, mobile behavior, image cropping, and animation restraint.

## Output contract

Deliver unless the user explicitly narrows the request:

1. A design-decision summary of no more than 10 actionable points.
2. Key CSS variables or Tailwind theme extensions.
3. Complete runnable page or component code.
4. A concise responsive strategy and any deliberate specification deviations.
