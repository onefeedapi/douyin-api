# 抖音视频搜索 API 与评论互动分析 · Douyin video search API and comments per 1,000 views

[中文教程](README.zh-CN.md) · [English guide](README.en.md)

[Export sample.json to CSV in Chrome · 离线导出表格](https://github.com/onefeedapi/social-data-exporter)

想连续观察同一账号？用[达人作品追踪](https://github.com/onefeedapi/douyin-creator-library)保存两期清单，再用[评论增量导出](https://github.com/onefeedapi/douyin-comment-inbox)核对新问题。多个话题下的同一作品只需分析一次，见[话题交集样例](https://github.com/onefeedapi/creator-desk/tree/main/hashtag-overlap)。

For repeat checks, compare two [creator snapshots](https://github.com/onefeedapi/douyin-creator-library) and isolate [new comments](https://github.com/onefeedapi/douyin-comment-inbox). Check [hashtag overlap](https://github.com/onefeedapi/creator-desk/tree/main/hashtag-overlap) to avoid processing the same clip twice.


[免费注册并领取试用额度](https://onefeedapi.com/console/?utm_source=github&utm_medium=referral&utm_campaign=douyin-api&utm_content=readme_zh&capability=douyin.videos.search) · [查看定价](https://onefeedapi.com/zh/pricing/?utm_source=github&utm_medium=referral&utm_campaign=douyin-api&utm_content=readme_zh) · [Sign up for trial credit](https://onefeedapi.com/en/console/?utm_source=github&utm_medium=referral&utm_campaign=douyin-api&utm_content=readme_en&capability=douyin.videos.search) · [Pricing](https://onefeedapi.com/pricing/?utm_source=github&utm_medium=referral&utm_campaign=douyin-api&utm_content=readme_en)

Compare comments per thousand views on recent videos. 用每千次播放的评论数比较视频。播放数为零或不可用时不推算。

[中文接口说明](https://onefeedapi.com/zh/apis/douyin/videos/search/?utm_source=github&utm_medium=referral&utm_campaign=douyin-api) · [API reference](https://onefeedapi.com/apis/douyin/videos/search/?utm_source=github&utm_medium=referral&utm_campaign=douyin-api)

<!-- task-install -->

## 播放量核对 · Reconcile a video batch

[查看技能说明 · Review instructions](https://github.com/onefeedapi/skills/tree/main/douyin-batch-metrics)

```sh
npx skills add onefeedapi/skills --skill douyin-batch-metrics
```

只用已有样本。请求 A、B、C，结果顺序 C、A，A 播放为零。按原编号还原，明确 B 缺失、A 为零。

Match returned IDs C and A to the requested order A, B, C. Preserve zero plays for A. B is missing. Do not retry it.

<details>
<summary>其他任务 · Choose one command</summary>

[抖音直播间开播状态核对 · douyin-live-check](https://github.com/onefeedapi/skills/tree/main/douyin-live-check)

`npx skills add onefeedapi/skills --skill douyin-live-check`

</details>

<!-- /task-install -->

## [抖音博主作品清单](https://onefeedapi.com/zh/apis/douyin/users/videos/list/?utm_source=github&utm_medium=referral&utm_campaign=douyin-api&utm_content=videos)

用主页中的用户标识，不能填展示名。置顶视频可能在后续页再次出现，按作品 ID 去重。播放量缺失保留空白。 示例两页 4 条输入去重后输出 3 条。

```sh
cd examples/videos
python3 runner.py --steps 1
python3 runner.py
python3 -m unittest -q
```

默认离线，结果在用户目录 .onefeedapi-examples/douyin-api-videos/demo。真实采集需自行设置 ONEFEED_API_KEY，复制 input.json 为 own.json 并替换 id。每页上限 $0.002，两页最多 $0.004。用相同命令续取，游标过期会停止。

`python3 runner.py --live --run batch01 --input own.json --budget 0.004 --steps 2`

## [抖音视频评论导出](https://onefeedapi.com/zh/apis/douyin/videos/comments/list/?utm_source=github&utm_medium=referral&utm_campaign=douyin-api&utm_content=comments)

同一句“哪里买”出现在两条不同评论里，应保留两条。翻页重复的是评论 ID，不能按文本去重。 示例两页 4 条输入去重后输出 3 条。

```sh
cd examples/comments
python3 runner.py --steps 1
python3 runner.py
python3 -m unittest -q
```

默认离线，结果在用户目录 .onefeedapi-examples/douyin-api-comments/demo。真实采集需自行设置 ONEFEED_API_KEY，复制 input.json 为 own.json 并替换 id。每页上限 $0.002，两页最多 $0.004。用相同命令续取，游标过期会停止。

`python3 runner.py --live --run batch01 --input own.json --budget 0.004 --steps 2`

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

仅显式使用 `--live` 才发起查询。每次运行只取一页，不会自动翻页或重试。上限单位为美元。失败请求不扣费，成功返回空列表可能计费，请核对回执。单页样本不能代表全平台。

Each live run creates a new request. Successful empty pages may use credits. Failed requests are free. Check the receipt before running again. Never share credentials or raw customer records in issues.

**[抖音视频的讨论密度](https://onefeedapi.com/zh/apis/douyin/videos/search/?utm_source=github&utm_medium=referral&utm_campaign=douyin-api&utm_content=field_note)**

一条视频有 50 条评论和 2 万次播放，即每千次播放 2.5 条评论。比较时保留播放量，方便识别小样本。

Show views next to the ratio. Five comments on a tiny sample can skew a ranking.
