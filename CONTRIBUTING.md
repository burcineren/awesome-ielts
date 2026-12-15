# Contributing to Awesome IELTS

Thank you for contributing to `awesome-ielts`. This repository aims to maintain a curated, trustworthy, and legally compliant collection of IELTS preparation resources and study documentation.

Please review these guidelines before opening a Pull Request or Issue.

## Ways to Contribute

1. **Add a Resource**: Submit a verified website, podcast, YouTube channel, official book, app, or tool to `README.md`.
2. **Improve Documentation**: Clarify explanations, update exam policies (such as One Skill Retake or test format changes), or expand practice frameworks inside `docs/`.
3. **Fix Broken Links or Outdated Entries**: Update redirected URLs, flag discontinued services, or remove dead links.
4. **Suggest a Resource via Issue**: If you prefer not to edit Markdown directly, open an issue using the [Suggest a Resource](.github/ISSUE_TEMPLATE/suggest-resource.md) template.

## Mandatory Resource Formatting

Every resource entry in `README.md` and `docs/` must use this exact single-line format:

```markdown
- [Resource Name](https://example.com) - Objective 1-sentence description explaining what it offers and target level. `Free` `Website` `Both`
```

### Required Metadata Tags

Each entry must include all three metadata tags in the exact order shown below:

| Position | Category | Allowed Values |
| :--- | :--- | :--- |
| 1 | **Pricing** | `Free`, `Freemium`, `Paid` |
| 2 | **Format** | `Official`, `Website`, `YouTube`, `Podcast`, `Tool`, `Book` |
| 3 | **Module** | `Academic`, `General`, `Both` |

### Style and Ordering Rules

- **Alphabetical Order**: Insert new entries in alphabetical order by `Resource Name` within their respective category or subsection.
- **Objective Tone**: Write neutral, factual descriptions. Avoid promotional language, exclamation marks, and superlatives (e.g., "best ever", "amazing", "guaranteed Band 9").
- **Sentence Structure**: Keep the description to a single sentence starting with a capital letter and ending with a period before the tags.
- **Canonical URLs**: Use clean HTTPS URLs without tracking parameters (`?utm_source=...`), URL shorteners, or referral codes.
- **International English**: Write all entries and documentation updates in clear, standard English.

## Pull Request Process

1. Fork the repository and create a dedicated branch (e.g., `add-resource-bbc-learning-english` or `update-writing-guide`).
2. Make **one logical change per Pull Request** (e.g., adding one resource or updating one guide section).
3. Verify that your Markdown renders cleanly, all links resolve with HTTP 200, and entries remain alphabetically sorted.
4. Update the Table of Contents in `README.md` if you add or rename a heading.
5. Open a Pull Request explaining **why** the resource or documentation update adds value for IELTS candidates.

## Strict Rejection Criteria

Pull Requests and resource suggestions will be declined without merge if they include any of the following:

- **Copyright Infringement / Piracy**: Links to pirated Cambridge IELTS books, unauthorized PDF mirrors, leaked exam papers, or unofficial "actual test" dumps.
- **Affiliate or Referral Links**: Links containing referral codes, affiliate IDs, or UTM tracking strings.
- **Paywalled Spam & Self-Promotion**: Low-effort landing pages, generic tutoring directories, or newly created blogs without substantial, verifiable free educational value.
- **Unverified Score Guarantees**: Services claiming to "guarantee Band 8+" or sell exam certificates/answers.
- **Duplicate Entries**: Resources already listed in the repository under another section unless a distinct, non-overlapping purpose is demonstrated.
- **Broken or Insecure Links**: HTTP-only URLs (when HTTPS is available), dead domains, or sites requiring account creation just to view basic landing information.

## Updating Documentation (`docs/`)

When editing files in `docs/`:

- Keep exam facts aligned with official IELTS partners (British Council, IDP, and Cambridge University Press & Assessment).
- Preserve clear heading hierarchies so relative links and Markdown tables remain readable.
- Cite official criteria terminology accurately (e.g., *Task Achievement*, *Task Response*, *Coherence and Cohesion*, *Lexical Resource*, *Grammatical Range and Accuracy*, *Fluency and Coherence*, *Pronunciation*).
