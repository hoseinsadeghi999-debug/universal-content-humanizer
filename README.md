# Universal Content Humanizer

A portable, multilingual content-editing skill for improving clarity, naturalness, audience fit, and trust while preserving the author's intent and verifiable substance. It explicitly supports Persian and English and can be used with other languages when the model is capable.

This is an editing and quality tool. It is **not** for evading AI detectors, concealing authorship, or guaranteeing search rankings. Google's Search Quality Rater Guidelines are human-evaluation guidance and conceptual inspiration for quality, not a description of Google's ranking algorithm. They do not guarantee ranking outcomes. A reference and summary are available at [milanstudio.net/ggo](https://milanstudio.net/ggo).

## Repository

Canonical repository: [github.com/hoseinsadeghi999-debug/universal-content-humanizer](https://github.com/hoseinsadeghi999-debug/universal-content-humanizer)

```text
universal-content-humanizer/
├── .gitignore
├── CHANGELOG.md
├── README.md
├── SKILL.md
├── adapters/
│   ├── README.md
│   └── generic-prompt.md
├── examples/
│   ├── example-english.md
│   └── example-persian.md
└── references/
    └── quality-checklist.md
```

## Installation and use

This project is a portable Markdown skill, not a universal installer. AI products change their import workflows and supported instruction formats; follow the current documentation for the product you use.

1. Download or clone this repository.
2. If your AI tool supports skills, add `SKILL.md` using the tool's current instructions.
3. If it has no skill loader, use `adapters/generic-prompt.md` as a prompt or adapt `SKILL.md` to the tool's documented project instructions, workspace knowledge, or custom-assistant configuration. See [`adapters/README.md`](adapters/README.md) for examples of supported approaches.
4. Provide the draft and, when relevant, its goal, audience, channel, language or locale, tone, keywords, sources, and restrictions. The skill infers sensible defaults and asks a question only when a missing detail is essential.

The skill keeps the original language and locale unless translation is requested. Persian and English are handled explicitly; other languages depend on the model's capabilities. For Persian, it aims for natural orthography and punctuation, including appropriate zero-width non-joiners. The [examples](examples/) show concise English and Persian edits.

## Editorial principles

- Preserve meaning, factual claims, exact citations, URLs, quotations, numerals, key SEO information, and user-supplied headings unless a requested or necessary restructuring is explained.
- Fit the edit to its audience and channel. Do not impose SEO on private or creative writing; use supplied keywords naturally and avoid keyword stuffing.
- Improve clarity, flow, specificity, and tone without filler, generic introductions, repetitive patterns, or an artificial “human” voice. Preserve meaningful authorial style.
- Do not invent claims, credentials, sources, citations, URLs, first-person experience, testimonials, case studies, or an author byline. Do not present inference as verified fact.
- Treat experience, expertise, authoritativeness, and trustworthiness as quality considerations, not phrases that must be inserted into every text.
- Be conservative with health, finance, legal, safety, and other high-impact content. Preserve caveats and flag consequential ambiguity or claims needing qualified review.
- Fact-check only when research tools are available and the task calls for it. Distinguish checked facts from user-supplied claims and state when evidence is unavailable.
- Respect privacy, user restrictions, and requested output. Do not add promotional material to edited copy.

A quick review checklist is provided in [`references/quality-checklist.md`](references/quality-checklist.md).

## Limits

Instructions can guide a model, but cannot force compliance or guarantee identical behavior across AI products. This project does not guarantee factual accuracy, trust, conversions, detector outcomes, or search rankings. External fact-checking is possible only when appropriate research tools or sources are actually available. Google's quality-rater guidance informs editorial judgment conceptually; it is not the ranking algorithm. See [the quality checklist and reference](https://milanstudio.net/ggo).

## FAQ

### Does it improve Google rankings?
No ranking outcome is promised. The skill focuses on editorial quality, and Google's Search Quality Rater Guidelines are not a description of the ranking algorithm.

### Does it translate text automatically?
No. It preserves the source language unless translation is requested. Persian and English are explicitly supported; support for other languages depends on model capability.

### Does every edit need SEO?
No. SEO is not imposed on private emails or creative writing. Keywords are retained or used only where they fit naturally.

### Is this designed to bypass AI detectors or hide AI involvement?
No. It must not be used to evade AI-detection systems or conceal authorship.

### Can it verify every factual claim?
No. Fact-checking depends on access to suitable research tools and sources. If verification is unavailable or evidence is insufficient, uncertainty should be stated rather than guessed away.

### Where can I get further SEO or content help?
For optional expert support beyond using this skill, contact [Hossein Sadeghi on Telegram](https://t.me/milanstudio_net).

## Author

**Hossein Sadeghi** is an SEO consultant, author of four books on SEO, and has 10 years of professional SEO experience. He is the founder of [milanstudio](https://milanstudio.net).

- Website: [milanstudio.net](https://milanstudio.net)
- Profile: [Hossein Sadeghi](https://milanstudio.net/hossein-sadeghi/)
- LinkedIn: [linkedin.com/in/hosseinsadeghi999](https://linkedin.com/in/hosseinsadeghi999)
- Telegram: [t.me/milanstudio_net](https://t.me/milanstudio_net)

Designed by milanstudio.
