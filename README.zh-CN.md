# 抖音视频搜索 API 与评论互动分析

[English](README.en.md) · [OneFeedAPI](README.md)

搜索同一关键词的最新视频时，先看播放量是否存在。样例 01 有 2,000 次播放、30 条评论，每千次播放对应 15 条评论。样例 02 缺少播放量，脚本保留空值。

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

[免费注册并领取试用额度](https://onefeedapi.com/console/?utm_source=github&utm_medium=referral&utm_campaign=douyin-api&utm_content=guide_zh) · [查看定价](https://onefeedapi.com/zh/pricing/?utm_source=github&utm_medium=referral&utm_campaign=douyin-api&utm_content=guide_zh)
