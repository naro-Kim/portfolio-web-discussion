# portfolio-web-discussion

This repository hosts the **GitHub Discussions** used by the Giscus comment widget on [portfolio-web](https://github.com/naro-Kim/portfolio-web).

## Why a separate repo?

The source repository (`portfolio-web`) is private. Giscus requires a **public** repo so that anonymous visitors can read comments. This repo is intentionally code-empty — its only purpose is to provide a public Discussions surface for the blog.

## Setup (one-time)

1. This repo is **public**.
2. Enable **Discussions** in repo Settings → General → Features.
3. Install the [Giscus app](https://github.com/apps/giscus) and grant it access to this repo.
4. Visit [giscus.app](https://giscus.app) and configure:
   - Repository: `naro-Kim/portfolio-web-discussion`
   - Discussion category: `General` (or a dedicated `Blog comments` category)
   - Mapping: `pathname`
5. Copy the generated env vars into `portfolio-web/.env.local`:
   - `NEXT_PUBLIC_GISCUS_REPO`
   - `NEXT_PUBLIC_GISCUS_REPO_ID`
   - `NEXT_PUBLIC_GISCUS_CATEGORY`
   - `NEXT_PUBLIC_GISCUS_CATEGORY_ID`

## Moderation

Comment moderation happens through this repo's Discussions UI on GitHub. Lock/delete threads here; the change reflects on the blog within seconds.
