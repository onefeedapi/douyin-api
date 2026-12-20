# Douyin video search API and comments per 1,000 views

[简体中文](README.zh-CN.md) · [OneFeedAPI](README.md)

Review recent videos for one query. The first example has 30 comments over 2,000 views, or 15 per thousand. The second lacks a view count, so it stays unranked. The script computes the ratio locally.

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

[Sign up for trial credit](https://onefeedapi.com/en/console/?utm_source=github&utm_medium=referral&utm_campaign=douyin-api&utm_content=guide_en) · [Pricing](https://onefeedapi.com/pricing/?utm_source=github&utm_medium=referral&utm_campaign=douyin-api&utm_content=guide_en)
