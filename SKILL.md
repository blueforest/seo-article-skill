---
name: hxd-seo-article-skill
description: Use this skill when creating SEO articles for HXD Circuit or similar B2B PCB manufacturing websites. It covers SERP research, competitor analysis, article length benchmarking, long-tail keyword planning, outline creation, English SEO writing, FAQPage JSON-LD, Semrush-style readability rules, title/meta CTR optimization, and conversion-focused PCB content for engineers, PCB buyers, hardware developers, and OEM/ODM customers.
---

# HXD SEO Article Skill

## Overview

Use this skill for HXD Circuit SEO article work. The workflow has two phases: first produce SERP research and an outline for user approval; only write the full English article after the user confirms the outline.

Default audience: electronic engineers, PCB procurement teams, hardware developers, and OEM/ODM customers.

Default brand: HXD Circuit.

## Trigger Examples

Use this skill when the user asks for:

- "按我的 SEO 文章流程写一篇英文文章"
- "先 Google 搜索前 15 条结果，分析 SERP，然后输出 outline"
- "为 HXD Circuit 写 PCB 行业 SEO 文章"
- "生成 SEO title、meta description、FAQ、FAQPage JSON-LD"
- "根据 outline 写完整英文正文"
- "按 Semrush 写作助手规范优化英文文章"

## Required Inputs

Ask only if missing and needed:

- Core keyword
- Target audience
- Industry
- Article goal: ranking, conversion, education, comparison, or buyer guide
- Brand or product information
- Special requirements such as diagrams, tables, suppliers, examples, or CTA

## Phase 1: SERP Research and Outline

When the user gives a keyword, browse the web unless the user explicitly says not to. Search Google-style results for the top 15 relevant pages. Exclude irrelevant meanings of the keyword.

Return these sections:

1. SERP analysis
2. Average competing page length and recommended article length
3. Suggested long-tail keywords
4. Unique content angle
5. Article outline
6. SEO title and meta description
7. 10 FAQ questions and answers
8. FAQPage JSON-LD when FAQ is requested

Do not write the full article in Phase 1. End by asking the user to confirm or revise the outline.

## SERP Analysis Rules

Analyze search intent before building the outline:

- Identify whether the intent is informational, commercial, transactional, or mixed.
- Separate beginner, engineer, and procurement intent.
- Note which pages are tutorials, supplier pages, product category pages, forums, videos, or encyclopedia pages.
- Identify repeated headings, missing angles, weak explanations, and conversion gaps.
- Estimate average page length from competing content types. If top pages are around 3000 words, recommend a similar or stronger length.

SERP analysis table should include:

- Rank or result group
- Page/source type
- Search intent
- Main content covered
- Gap HXD Circuit can beat

## Article Length Rule

Recommend a word count based on competing pages and task depth:

- Thin product SERP: 1200-1800 words
- Mixed guide and supplier SERP: 2200-3200 words
- Competitive technical B2B SERP: 3000-4500 words

If competitors average about 3000 words, recommend about 3000 words or slightly more if the outline needs more depth.

## Long-Tail Keyword Rules

Suggest long-tail keywords that cover:

- Definition intent: "what is..."
- Comparison intent: "... vs ..."
- Buyer intent: "... supplier", "... manufacturer", "... quote"
- Engineering intent: material, tolerance, stack-up, copper weight, surface finish, testing
- Commercial intent: custom, prototype, low volume, production, OEM, ODM

Use natural keyword variants. Do not force keyword stuffing.

## Unique Angle Rules

Every article needs a differentiating angle. Good HXD Circuit angles include:

- Turn search confusion into a clear buying decision.
- Explain engineering specs in buyer-friendly language.
- Connect material or process choices to cost, lead time, quality, and reliability.
- Add practical checklists for engineers and procurement teams.
- Position HXD Circuit as a practical manufacturing partner without hard selling.

## Outline Rules

Create an outline that includes:

- H1
- Intro intent
- H2/H3 structure
- Tables or diagrams to include
- Buyer checklist
- HXD Circuit conversion section
- Conclusion and CTA
- FAQ

For B2B PCB topics, usually include:

- Definition
- Types
- How it works
- Key specifications
- Engineering selection criteria
- Procurement evaluation criteria
- Common mistakes
- Manufacturing or ordering process
- Quality checks
- HXD Circuit support

## SEO Title and Meta Description Rules

Write a set of SEO Title and Meta Description options based on high-CTR B2B manufacturing SERP patterns, but never copy competitor wording.

Goal: improve Google SERP CTR while staying natural, professional, and credible for a B2B PCB manufacturer website.

Target users: electronic engineers, PCB buyers, hardware developers, and OEM/ODM customers.

Title rules:

- Include the core keyword naturally.
- Keep title clear and specific.
- Prefer practical formats: Guide, Types, Specs, Buying Tips, Manufacturer, Custom, Comparison, Cost, Process.
- Avoid hype, clickbait, vague adjectives, and overpromising.
- Do not copy competitor page titles.
- Good patterns:
  - "[Keyword] Guide: Types, Specs, and Buying Tips"
  - "What Is [Keyword]? A Practical Guide for Engineers"
  - "Custom [Keyword] for PCB Prototypes and Production"
  - "[Keyword] Manufacturer: Materials, Specs, and Quality Checks"

Meta description rules:

- Include the core keyword or a close variant.
- State what the reader will learn.
- Mention practical value: specs, material choice, cost, lead time, quality, ordering, supplier selection.
- Keep the tone professional and trustworthy.
- Do not copy competitor descriptions.
- Avoid hype such as "best ever", "ultimate", or "guaranteed".

Output at least one recommended title and meta description. Provide alternatives when useful.

## FAQ Rules

FAQ must satisfy all of these:

- 10 questions.
- Questions reflect real decision or usage doubts.
- Cover "what it is", "why it matters", "how to do it", and "is it worth it".
- Use natural language with long-tail keyword variants.
- Avoid repetitive questions.
- Each answer should be about 30-50 English words.
- Start with a direct answer, then add 2-3 supporting points.
- Naturally include 2-3 semantic keyword variants across answers where useful.
- Each FAQ must stand alone so AI systems can quote or slice it.
- Add FAQPage JSON-LD with `Question` and `Answer` fields.

## Phase 2: Full English Article

Only write the full article after the user confirms the outline.

Full article rules:

- Write in English.
- Use US grade 8 reading level.
- Prefer short sentences.
- Use active voice.
- Use plain, engineering-friendly language.
- Keep paragraph length short, usually 2-4 sentences.
- Use the core keyword in the introduction, main technical sections, examples, and conclusion.
- Avoid keyword stuffing.
- Include HXD Circuit naturally in buyer, manufacturing, support, or CTA sections.
- Add tables where they improve scanning.
- Add image suggestions, captions, and alt text when useful.

## Semrush Writing Assistant Rules

Follow these user-provided readability rules:

- Prefer active voice.
- Avoid weak grammar expletives such as `it would be`.
- Avoid filler phrases such as `it is` when they add no meaning.
- Remove filler words such as `very` and `really`.
- Use `outside`, not `outside of`, unless grammar requires it.
- Replace weak adjectives such as `big` with precise wording.
- Replace weak verb phrases such as `help keep` with stronger verbs like `keep` or `protect`.
- Replace `starts to` with a cleaner `-ing` form when possible.
- Replace `care about` with better verbs such as `value`, `need`, `want`, or `look for`.
- Remove AI-sounding template phrases and repeated sentence patterns.

Example:

- Weak: "A via is mainly used for electrical connection between layers."
- Better: "Designers use vias to connect different PCB layers."

## Conversion Rules

The article should support ranking and conversion:

- Add practical checklists.
- Explain how buyers can avoid mistakes.
- Mention HXD Circuit where it fits the decision path.
- Use calm B2B CTA copy.
- Do not overuse sales language.

CTA examples:

- "Need reliable PCB manufacturing? Contact HXD Circuit for file review and production support."
- "Send your Gerber files to HXD Circuit for a practical PCB quote and manufacturability review."

## Image and Diagram Rules

When the topic benefits from visuals, suggest:

- Article cover image
- 3D structure diagram
- Comparison table as infographic
- Process flow diagram
- Component or stack-up diagram

For each image, provide:

- Suggested filename
- Alt text
- Caption
- Image prompt if generation is needed

Use white-background, B2B manufacturing-friendly visuals unless the user asks for another style.
