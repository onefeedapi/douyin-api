# 抖音视频搜索 API 与评论互动分析 · Douyin video search API and comments per 1,000 views

[中文教程](README.zh-CN.md) · [English guide](README.en.md)

[免费注册并领取试用额度](https://onefeedapi.com/console/?utm_source=github&utm_medium=referral&utm_campaign=douyin-api&utm_content=readme_zh) · [查看定价](https://onefeedapi.com/zh/pricing/?utm_source=github&utm_medium=referral&utm_campaign=douyin-api&utm_content=readme_zh) · [Sign up for trial credit](https://onefeedapi.com/en/console/?utm_source=github&utm_medium=referral&utm_campaign=douyin-api&utm_content=readme_en) · [Pricing](https://onefeedapi.com/pricing/?utm_source=github&utm_medium=referral&utm_campaign=douyin-api&utm_content=readme_en)

Compare comments per thousand views on recent videos. 用每千次播放的评论数比较视频。播放数为零或不可用时不推算。

[中文接口说明](https://onefeedapi.com/zh/apis/douyin/videos/search/?utm_source=github&utm_medium=referral&utm_campaign=douyin-api) · [API reference](https://onefeedapi.com/apis/douyin/videos/search/?utm_source=github&utm_medium=referral&utm_campaign=douyin-api)

## 本地运行 · Offline demo

Python 3.9+ · No key or installation required. All demo records are synthetic.

```sh
git clone https://github.com/onefeedapi/douyin-api.git
cd douyin-api
python3 report.py
python3 -m unittest
```

<details><summary>示例输出 · Sample output</summary>

```json
{
  "source": "demo",
  "items_received": 2,
  "report": [
    {
      "video": "01",
      "url": null,
      "comments_per_1000_views": 15.0
    },
    {
      "video": "02",
      "url": null,
      "comments_per_1000_views": null
    }
  ],
  "has_more": false,
  "billing": null
}
```
</details>

Use `python3 report.py --input private/page.json` to analyze a saved OneFeedAPI page locally. Keep customer data outside version control. Missing values remain unknown.

## 实时查询 · One paid page

`GET /v1/douyin/videos/search` · `douyin.videos.search`

```json
{
  "query": "城市骑行",
  "sort": "latest"
}
```

Install the [Python SDK](https://github.com/onefeedapi/onefeedapi-python) and set ONEFEED_API_KEY in your local secret manager. Check [current pricing](https://onefeedapi.com/pricing/?utm_source=github&utm_medium=referral&utm_campaign=douyin-api) first. Replace the example input with a public search term.

```sh
python3 -m pip install onefeedapi
python3 report.py --live "城市骑行" --max-price 0.02
```

仅显式使用 `--live` 才发起查询。每次运行只取一页，不会自动翻页或重试。上限单位为美元。空结果或部分异常也可能收费，请核对回执。单页样本不能代表全平台。

Each live run creates a new request. Empty pages and some errors can incur charges. Check the receipt before running again. Never share credentials or raw customer records in issues.

**[抖音视频的讨论密度](https://onefeedapi.com/zh/apis/douyin/videos/search/?utm_source=github&utm_medium=referral&utm_campaign=douyin-api&utm_content=field_note)**

一条视频有 50 条评论和 2 万次播放，即每千次播放 2.5 条评论。比较时保留播放量，方便识别小样本。

Show views next to the ratio. Five comments on a tiny sample can skew a ranking.
