---
name: github-new-repo-toplist
description: Find recently created open-source GitHub repositories, rank them by current Star count, verify repository and license status, summarize missing descriptions from README files, and present a readable Top N table. Use for requests about newly created popular GitHub projects, recent repository Star rankings, GitHub new-project discovery, recurring GitHub hot-project reports, or changes since a previous ranking.
---

# GitHub New Repository Toplist

Produce a reproducible ranking of recently created GitHub repositories. Distinguish public source visibility from verified open-source licensing.

## Resolve the scope

1. Use the user's date range when provided.
2. Otherwise use a rolling 30-day window ending on the current date.
3. Default to Top 10 unless the user requests another count.
4. State the window, timezone, and retrieval time in the result.

## Retrieve candidates

1. Prefer the connected GitHub repository search capability.
2. Query `created:START_DATE..END_DATE` with `sort=stars` and `order=desc`.
3. Retrieve at least twice the requested count, up to 100, so invalid candidates can be removed without shortening the list.
4. If the high-level search result omits metadata, fetch the approved GitHub REST resource directly:
   `https://api.github.com/search/repositories?q=created%3ASTART_DATE..END_DATE&sort=stars&order=desc&per_page=COUNT`
5. Treat Star values as a point-in-time snapshot; never reuse cached counts as current values.

## Verify each candidate

Keep a repository only when all applicable checks pass:

- `visibility` is `public` or `private` is `false`.
- `fork` is `false`.
- `archived` and `disabled` are `false`.
- `created_at` falls inside the requested window.
- The repository has an open-source license in API metadata, a `LICENSE` file, or an explicit open-source license statement in its README.

Do not equate `public` with open source. If licensing cannot be verified, skip the candidate and continue down the search results. If fewer than the requested count can be verified, return the verified subset and explain the shortfall.

## Build descriptions

1. Use the repository `description` when present.
2. If missing or uninformative, read the first relevant section of the default-branch README.
3. Write a neutral one-sentence Chinese summary when the user writes in Chinese; otherwise match the user's language.
4. Do not infer capabilities from the repository name alone.

## Rank and report

Re-sort the verified repositories by the latest `stargazers_count` immediately before reporting. Use this table shape unless the user requests another format:

| 排名 | 项目名称 | 项目地址 | 简介 | Star | 创建日期 |
|---:|---|---|---|---:|---|

Use clickable canonical GitHub URLs. Format large Star counts with thousands separators. Add a concise note that counts change continuously and describe the exact inclusion rules.

## Handle recurring runs

When prior run memory or a saved snapshot exists:

1. Read it before searching.
2. Compare repository identity, rank, and Star count.
3. Call out new entries, dropped entries, rank movement, and Star growth.
4. Update the snapshot with the query window, retrieval time, ordered repository list, and Star counts.

Do not claim a change when no comparable prior snapshot exists.

## Failure handling

- If direct CLI or shell network access is blocked, use the connected GitHub fetch/search tools instead of abandoning the task.
- If GitHub reports incomplete search results or rate limiting, disclose it and avoid presenting the ranking as exhaustive.
- If README content is unavailable, label the description as unavailable rather than guessing.
