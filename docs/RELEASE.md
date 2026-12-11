# Publication checklist

1. Review representative English and Persian articles with a musician familiar with the relevant radif. Confirm preferred transliterations, attribution, the website’s reuse terms and any publisher/contact disclosure appropriate to the final host. Recheck Qaṭar Digital Library’s manuscript catalog in a regular browser.
2. Review changes on a branch. Run the build and checker in [README.md](../README.md) with `PREVIEW` unset. Confirm the canonical origin, robots file, sitemap, English and Persian layouts, themes, and links to the applications, Wiki and contact page.
3. Merge approved changes into `main`. The **Publish Persian Music Scales** workflow checks the build and uploads `dist` as a Pages artifact. Only the deployment job receives `pages: write` and `id-token: write`. For manual redeployment, use **Run workflow** on `main`.
4. Check the [public gateway](https://persianmusicscales.github.io/), `/en/`, `/fa/`, a nested article, legacy redirects and `/sitemap.xml`. Confirm that both independent applications remain reachable. Preserve the existing Google Sites URLs, attribution and listening links.
5. Record the deployed commit. To roll back, revert the release change on `main` and confirm that the new build and Pages deployment succeed. Repeat the public checks.

## Ongoing review

Collect field performance data only if a privacy-compatible method is chosen and disclosed. Seek review from Persian-speaking performers and teachers. Obtain documented media permissions before embedding any recordings. Request independent validation before adding claims about recognition accuracy. Consider French once a translator and ongoing editor are available.
