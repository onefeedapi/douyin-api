# Douyin video search API and comments per 1,000 views

[简体中文](README.zh-CN.md) · [OneFeedAPI](README.md)

## Compare Douyin clips with different reach

From the repository root, run this offline check with Python 3. No key or network access is needed.

```sh
python3 report.py --input sample.json
```

The first video received 30 comments across 2,000 views. The report shows 15 comments per 1,000 views. The second clip has six comments but no view count. Leave its rate blank and exclude it from a ranking.

For a spreadsheet, open [sample.json](sample.json) in the [Chrome exporter](https://github.com/onefeedapi/social-data-exporter) and save CSV. The extension exports the original fields after ID deduplication. Python computes the report above.

[API parameters and pricing](https://onefeedapi.com/apis/douyin/videos/search/) · Apify listings (availability varies) · [Trend list](https://apify.com/onefeedapi/douyin-trends) · [Video links](https://apify.com/onefeedapi/douyin-video-media-links)

For repeat checks, compare two [creator snapshots](https://github.com/onefeedapi/douyin-creator-library) and isolate [new comments](https://github.com/onefeedapi/douyin-comment-inbox). Check [hashtag overlap](https://github.com/onefeedapi/creator-desk/tree/main/hashtag-overlap) to avoid processing the same clip twice.


Review recent videos for one query. The first example has 30 comments over 2,000 views, or 15 per thousand. The second lacks a view count, so it stays unranked. The script computes the ratio locally.

<!-- task-install -->

## Reconcile a video batch

[Review instructions](https://github.com/onefeedapi/skills/tree/main/douyin-batch-metrics)

```sh
npx skills add onefeedapi/skills --skill douyin-batch-metrics
```

Match returned IDs C and A to the requested order A, B, C. Preserve zero plays for A. B is missing. Do not retry it.

<details>
<summary>Other tasks — choose one command</summary>

[douyin-live-check](https://github.com/onefeedapi/skills/tree/main/douyin-live-check)

`npx skills add onefeedapi/skills --skill douyin-live-check`

</details>

<!-- /task-install -->

## [Douyin creator archive](https://onefeedapi.com/apis/douyin/users/videos/list/?utm_source=github&utm_medium=referral&utm_campaign=douyin-api&utm_content=videos)

Use the profile identifier. A pinned video can appear twice. Keep the first snapshot per video and leave unavailable views blank. Four sample records across two pages produce three rows.

```sh
cd examples/videos
python3 runner.py --steps 1
python3 runner.py
python3 -m unittest -q
```

Offline by default. See ~/.onefeedapi-examples/douyin-api-videos/demo. To opt in, set ONEFEED_API_KEY and replace id in a copy of input.json named own.json. Cap per page $0.002. Repeat the same command to resume. Expired cursors stop the export.

`python3 runner.py --live --run batch01 --input own.json --budget 0.004 --steps 2`

## [Douyin video comments](https://onefeedapi.com/apis/douyin/videos/comments/list/?utm_source=github&utm_medium=referral&utm_campaign=douyin-api&utm_content=comments)

Keep identical questions from different commenters. Only collapse repeated comment IDs across pages. Four sample records across two pages produce three rows.

```sh
cd examples/comments
python3 runner.py --steps 1
python3 runner.py
python3 -m unittest -q
```

Offline by default. See ~/.onefeedapi-examples/douyin-api-comments/demo. To opt in, set ONEFEED_API_KEY and replace id in a copy of input.json named own.json. Cap per page $0.002. Repeat the same command to resume. Expired cursors stop the export.

`python3 runner.py --live --run batch01 --input own.json --budget 0.004 --steps 2`

## Try the example and check the result

Run from the repository root.
```sh
python3 report.py
```
First record from the [input fixture](sample.json).
```json
{
  "id": "01",
  "metrics": {
    "views": 2000,
    "comments": 30
  }
}
```
Computed report excerpt
```json
{
  "video": "01",
  "url": null,
  "comments_per_1000_views": 15.0
}
```

## Endpoint reference

- [Douyin video search](https://onefeedapi.com/apis/douyin/videos/search/?utm_source=github&utm_medium=referral&utm_campaign=douyin-api&utm_content=reference_en)

Use only public data you are authorized to process. Sample records are fictional. Live calls may incur charges. Review the price and set a budget before requesting another page.

[Sign up for trial credit](https://onefeedapi.com/en/console/?utm_source=github&utm_medium=referral&utm_campaign=douyin-api&utm_content=guide_en&capability=douyin.videos.search) · [Pricing](https://onefeedapi.com/pricing/?utm_source=github&utm_medium=referral&utm_campaign=douyin-api&utm_content=guide_en)
