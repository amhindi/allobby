# اللوبي العقاري

أداة بسيطة جداً للدلّال العقاري في الكويت: موقع جوال (مو تطبيق) بملف واحد `index.html` على GitHub Pages، والبيانات في Supabase.

- كل دلّال له صفحته الخاصة: العروض والطلبات. الأساس فقط: إضافة عرض/طلب ومشاركته على واتساب. بلا لوحة تحكم وبلا ميزات زيادة.
- الواجهة عربية RTL، وردود المستخدم بالعربي.
- الألوان أسود/أبيض/رمادي فقط. الأسلوب مستوحى من Uber (مطبّق حالياً): الأسود هو لون الإجراء الوحيد، حقول وchips رمادي `#efefef`، أزرار pill (999px)، لوحات 16px.
- بيع فقط (بلا إيجار). الأنواع: بيت / أرض / شاليه.
- استشر المستخدم (اقتراح أولاً) قبل تغيير الحقول أو نص مشاركة الواتساب.

- الخطوط: عائلة ثمانية (ملفات woff2 في `fonts/`، ثمانية سمحت باستخدامها بالموقع). حسب دليل ثمانية: Serif Display للعناوين، Serif Text للنصوص الطويلة، Sans للشاشات.
  - التطبيق: عناوين الصفحات الكبيرة Serif Display Bold، والباقي Sans: Bold للأسعار وعناوين الأقسام، Medium لاسم العقار والأزرار والتسميات، Regular للنصوص والحقول، Light للأسطر الثانوية الكبيرة.
  - الصور والريلات: العنوان Serif Display (Bold/Black)، النص الطويل Serif Text Regular، الأرقام والتسميات الصغيرة Sans. التطويل (الكشيدة) لكلمة وحدة بس.

السكلز الخاصة بالمشروع في `.claude/skills/` (انظر `.claude/skills/README.md`).

---

# CLAUDE.md

Behavioral guidelines to reduce common LLM coding mistakes. Merge with project-specific instructions as needed.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.

_Source: https://github.com/multica-ai/andrej-karpathy-skills (CLAUDE.md)_
