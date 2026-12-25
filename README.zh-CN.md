# 抖音视频搜索 API 与评论互动分析

[English](README.en.md) · [OneFeedAPI](README.md)

[Export sample.json to CSV in Chrome · 离线导出表格](https://github.com/onefeedapi/social-data-exporter)

想连续观察同一账号？用[达人作品追踪](https://github.com/onefeedapi/douyin-creator-library)保存两期清单，再用[评论增量导出](https://github.com/onefeedapi/douyin-comment-inbox)核对新问题。多个话题下的同一作品只需分析一次，见[话题交集样例](https://github.com/onefeedapi/creator-desk/tree/main/hashtag-overlap)。


搜索同一关键词的最新视频时，先看播放量是否存在。样例 01 有 2,000 次播放、30 条评论，每千次播放对应 15 条评论。样例 02 缺少播放量，脚本保留空值。

<!-- task-install -->

## 播放量核对

[查看技能说明](https://github.com/onefeedapi/skills/tree/main/douyin-batch-metrics)

```sh
npx skills add onefeedapi/skills --skill douyin-batch-metrics
```

只用已有样本。请求 A、B、C，结果顺序 C、A，A 播放为零。按原编号还原，明确 B 缺失、A 为零。

<details>
<summary>其他任务，按需选择一条命令</summary>

[抖音直播间开播状态核对](https://github.com/onefeedapi/skills/tree/main/douyin-live-check)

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

## 示例与结果核对

在仓库根目录运行。
```sh
python3 report.py
```
以下是 [样例输入](sample.json) 中的第一条记录。
```json
{
  "id": "01",
  "metrics": {
    "views": 2000,
    "comments": 30
  }
}
```
脚本计算结果节选
```json
{
  "video": "01",
  "url": null,
  "comments_per_1000_views": 15.0
}
```

## 相关接口与参数

- [抖音视频搜索](https://onefeedapi.com/zh/apis/douyin/videos/search/?utm_source=github&utm_medium=referral&utm_campaign=douyin-api&utm_content=reference_zh)

仅使用已授权的公开数据。样例中的记录是虚构的。实时请求可能计费，翻页前请查看单次费用并设置预算。

[免费注册并领取试用额度](https://onefeedapi.com/console/?utm_source=github&utm_medium=referral&utm_campaign=douyin-api&utm_content=guide_zh&capability=douyin.videos.search) · [查看定价](https://onefeedapi.com/zh/pricing/?utm_source=github&utm_medium=referral&utm_campaign=douyin-api&utm_content=guide_zh)
