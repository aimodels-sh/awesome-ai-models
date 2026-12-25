# Contributing to Awesome aimodels.sh

Thanks for helping keep this list useful. This repository is the community-maintained awesome list for [aimodels.sh](https://aimodels.sh).

**Add our badge to any public page on your official website or docs domain (for example a docs page, an /mcp or integrations page, a partners or about page, or the footer; a GitHub README alone does not qualify) before opening your PR to get listed for free (Verified Fast-Track).** Make sure the badge is live before you submit, and include the live page URL in the PR description so we can verify it and merge right away.

Standard community review stays open as a secondary path: established major AI labs and providers, and open-weight model projects with broad adoption, meaning 100 or more GitHub stars, can still submit without a badge.

## Scope

Only actual AI models and the official providers that serve them are listed. Model directories, aggregators that are not providers, and competing lists are declined.

## Quality bar

- The model is publicly released and available through an official API, hosted provider, or downloadable weights.
- It has official documentation or a model card from its provider.
- Specs such as context window, modality, and license should match the provider's documentation.
- One entry per model; no duplicates, affiliate links, URL shorteners, or tracking parameters.
- Descriptions are one factual sentence in plain English.

**Submissions are reviewed by a maintainer, and listing is not guaranteed.**

## Review paths

There are two review paths. Verified Fast-Track comes first.

| Path | Who it is for | Review |
| --- | --- | --- |
| **Verified Fast-Track** (free, with badge) | Any submission, including newer and early-stage models | Fast-track review, inclusion, and Verified status on aimodels.sh |
| **Standard community review** (secondary) | Established major AI labs and providers, and open-weight model projects with broad adoption, meaning 100 or more GitHub stars | Free, reviewed in the normal queue |

- **Verified Fast-Track (free, with badge):** Newer or early-stage models and providers, including open-weight releases with fewer than 100 GitHub stars, get fast-track review, inclusion, and Verified status by placing the monochrome **Listed on aimodels.sh** badge on any public page on your project's official website or docs domain, for example a docs page, an /mcp or integrations page, a partners or about page, or the footer (not a GitHub README), and including the live URL of that page in the pull request or issue.
- **Standard community review (secondary)** is for established major AI labs and providers, and open-weight model projects with broad adoption, meaning 100 or more GitHub stars. No badge is needed for this path.

The badge can go on any public page of your official website or docs domain.

## Add a model by pull request

1. Fork this repository and create a branch.
2. Add your entry to the right category in `README.md`, in alphabetical order, using this format:

   ```md
   - [Name](https://example.com) - One factual sentence describing what it does.
   ```

   Do not add an `aimodels.sh` listing page link to a new entry. Listing pages can return 404 until the listing is published on aimodels.sh, so maintainers add that link.
3. Categories currently used: Frontier & General-Purpose Models, Reasoning Models, Coding Models, Open-Weight Models, Video Models, Image Models, Audio Models.
4. Open a pull request using the PR template and complete the checklist, including the official website or docs URL and, for the Verified badge path, the live badge page URL.

## Add a model by issue

Prefer not to open a PR? Use the [submission form](https://github.com/aimodels-sh/awesome-ai-models/issues/new?template=submit.yml) with the name, URL, category, and a one-line description. You can also submit directly on [aimodels.sh](https://aimodels.sh/submit).

## Verified badge

Add the badge before opening your PR to get listed for free (Verified Fast-Track). Preview:

Place the monochrome **Listed on aimodels.sh** badge on any public page on your project's official website or docs domain, for example a docs page, an /mcp or integrations page, a partners or about page, or the footer. A GitHub README alone does not qualify for fast-track review or Verified status.

<p>
  <img src="badges/listed-light.svg" alt="AIModels" width="139" height="38">
  &nbsp;&nbsp;
  <img src="badges/listed-dark.svg" alt="AIModels" width="139" height="38">
</p>

```md
<a href="https://aimodels.sh">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/aimodels-sh/awesome-ai-models/main/badges/listed-dark.svg">
    <img alt="AIModels" src="https://raw.githubusercontent.com/aimodels-sh/awesome-ai-models/main/badges/listed-light.svg" width="139" height="38">
  </picture>
</a>
```

Keep the badge linked to `https://aimodels.sh`. After adding the badge, include the live URL of the page that hosts it in your pull request or issue (or in the **Badge URL** field of the submission form).

## Automated checks

Maintainers run a read-only check (`scripts/validate_pr.py`). It confirms that new `README.md` entries follow the list format, that no new aimodels.sh listing page links are added, that badge snippets keep linking to `https://aimodels.sh`, and that no banned words are introduced.

## Review process

- Maintainers check that links work, the model is in scope, it fits a category, and the description is accurate.
- Submissions that are out of scope, such as directories or products that are not actual models, are declined publicly with a short explanation and closed.
- Entries with spam, dead links, or misleading descriptions are closed with a short explanation.
- Verified listings are expected to keep the badge live on the submitted page.
- Suggest corrections to existing entries the same way, by pull request or issue.

## Code of conduct

Be respectful and constructive. Keep discussions focused on improving the list.
