# IPTV Hub migration

The old daily scraping and direct-playlist deployment pipeline is retired. The new **official World TV viewing directory** is designated for https://mindforgekids.io/iptv/ and served by the MindForgeKids Cloudflare Pages project. The directory uses only reviewed official provider watch-page links. It does not assume that an HTTP-accessible stream is authorized for rehosting or embedding. The existing aggregator source and historic data are retained for reference only; do not run the legacy scraper or publish its playlist data.

## Why this changed

GitHub Actions runs [Dec 7](https://github.com/ms170888/iptv-hub/actions/runs/47886195194), [Dec 9](https://github.com/ms170888/iptv-hub/actions/runs/48390086432), and [Dec 16](https://github.com/ms170888/iptv-hub/actions/runs/49695843413) built and uploaded the artifact but failed at deploy-pages when it could not find github-pages. [Upstream issue #451](https://github.com/actions/deploy-pages/issues/451) reports an intermittent artifact-visibility race with consecutive upload and deploy steps. The exact internal cause of these runs is not proven; production will no longer depend on that pipeline. Keeping a large mixed-source scraper running also cannot establish that the streams are authorized for reuse.

## One-time old-site migration

1. Verify https://mindforgekids.io/iptv/ loads the curated directory.
2. Merge this migration change on master; the old scheduled pipeline is removed.
3. If the old GitHub Pages address is still serving the earlier site, run the new workflow manually on master and select **publish_redirect** only after verifying the destination.
4. The workflow validates and publishes exactly two HTML migration files in migration/ (index and 404 only). No scraped data, JS, video, playlist or other repository files are included. Upload and deploy use separate jobs per [GitHub Pages custom workflow documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages). The manual Pages deploy can still fail due to the upstream visibility issue, so verify the legacy URL afterwards; if it fails, leave the new Cloudflare site unaffected and disable the old GitHub Pages site instead after approval. Do not re-run the old scraper.

The new Cloudflare page is independent of this legacy redirect. No new account, key, secret, purchase, cron or source scraper is required. Existing source/history is preserved.
