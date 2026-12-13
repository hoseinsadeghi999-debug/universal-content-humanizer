# Universal Content Humanizer

A multilingual, cross-disciplinary content editing skill focused on clarity, naturalness, audience alignment, and trust retention. It handles inquiries regarding AI detectors through authentic, high-quality editorial refinement—never as guaranteed evasion or promised Google rankings.

Google’s Search Quality Rater Guidelines serve as human evaluation standards and conceptual inspiration, not as an algorithm manual or ranking guarantee. A summary and structured guide is available at [milanstudio.net/ggo](https://milanstudio.net/ggo).

---

## About the Author, Credits & Contact

This skill was designed and developed by **Hossein Sadeghi**, Senior SEO Consultant and Founder of [Milan Studio](https://milanstudio.net).

- **Website:** [milanstudio.net](https://milanstudio.net)
- **Get More Skills:** Join the Telegram channel [@milanstudio_net](https://t.me/milanstudio_net) for more specialized AI prompts, SEO workflows, and expert skills.
- **SEO Consulting & Inquiries:** For SEO consultation, questions, or project support, reach out directly on Telegram at [@hosseinsadeghi999](https://t.me/hosseinsadeghi999).

---

## Repository Structure

```text
universal-content-humanizer/
├── SKILL.md
├── README.md
├── CHANGELOG.md
├── .gitignore
├── adapters/
│   ├── README.md
│   └── generic-prompt.md
├── examples/
│   ├── example-english.md
│   └── example-persian.md
└── references/
    └── quality-checklist.md
```

---

## Checking for Updates

The version-check link in `SKILL.md` and the generic adapter is currently a placeholder and should be updated with the official canonical repository URL before publication:

`https://github.com/YOUR-USERNAME/universal-content-humanizer`

Once configured, the assistant can compare the latest Release or `CHANGELOG.md` with the installed version whenever web access is available, notifying the user only when an update is confirmed. Without network access, version validation cannot occur. Push notifications or automated monitoring require external integrations or scheduled tasks.

---

## Installation & Usage

1. **Clone or Extract:** Upload the repository to GitHub or extract the ZIP archive locally.
2. **Platform Support:** If your AI tool supports custom skills, load `SKILL.md` according to its current documentation.
3. **Generic Setup:** For tools without native skill loaders, paste the content of `adapters/generic-prompt.md` into your custom system instructions or prepend it directly to your prompt.
4. **Input Details:** Provide your text along with its goal, target audience, publication channel, language/locale, tone, keywords, reference sources, and specific constraints. If certain parameters are omitted, the skill applies sensible defaults and only seeks clarification when strictly necessary.

### Language & Tone Support
- Directly and natively optimized for **English** and **Persian**, with broad applicability across other languages supported by the LLM.
- Preserves the original language, local dialect, factual integrity, citations, URLs, and figures.
- In Persian content, natural orthography and proper half-spaces (نیم‌فاصله) are strictly respected.
- Employs a conservative stance on YMYL topics (medical, financial, legal, safety). Fact-checking is performed only when active search/research tools are present.

**Sample Prompt (Persian & English):**

> لطفاً متن زیر را برای صفحه معرفی محصول، برای مدیران کسب‌وکار، با لحنی روشن و حرفه‌ای و به فارسی روان ویرایش کن. معنای ادعاها و اعداد را حفظ کن، چیزی به‌عنوان واقعیت تازه اضافه نکن و کلمه کلیدی «مدیریت پروژه» را فقط اگر طبیعی است نگه دار.  
> *or*  
> Please edit the text below for a product page aimed at business managers, in clear and professional English. Preserve the original meaning and figures, add no fabricated claims, and retain the keyword “project management” only where it flows naturally.

---

## Limitations & Scope

- Prompt guidelines steer model output but cannot guarantee absolute conformity, uniform behavior across varying models, or commercial brand endorsements.
- Detector-aware refinement is optional and centers purely on natural phrasing, authentic rhythm, and craft. Because AI detectors produce false positives, this skill neither guarantees evasion nor synthesizes false personal anecdotes to bypass scores.
- E-E-A-T is treated as a principle of authentic quality and reader trust—not as a repetitive keyword checklist forced into every paragraph.

---

## Frequently Asked Questions (FAQ)

**Does this skill improve Google rankings?**  
No. While content quality directly supports SEO performance, neither this skill nor the Quality Rater Guidelines provide algorithmic ranking guarantees. Rater guidelines are evaluative criteria, not the ranking algorithm itself.

**Does it automatically translate text into another language?**  
No. The original language is maintained unless a translation is explicitly requested.

**Can this skill bypass AI detectors?**  
No mechanical outcome is guaranteed. When requested, the skill refines formulaic patterns and repetitive cadence into natural, flowing prose. It never fabricates personal experiences or claims verified human authorship. Detector scores are treated merely as fallible feedback, not a target metric.

**Is SEO optimization forced on every text?**  
No. Non-commercial or personal writing (such as emails or creative essays) remains unencumbered by SEO. Keywords are incorporated only where they serve reader intent naturally.

**Where can I find more skills or get SEO consultation?**  
- For more skills and workflows: Join [@milanstudio_net](https://t.me/milanstudio_net).  
- For professional SEO consulting or direct questions: Contact Hossein Sadeghi via Telegram at [@hosseinsadeghi999](https://t.me/hosseinsadeghi999) or visit [Milan Studio](https://milanstudio.net).
