---
title: 多语言
description: 了解和风天气支持的语言和本地化代码，以及如何用这些代码查询数据。
aliases:
- "/docs/start/language/"
translationKey: res-lang
---

和风天气支持多种语言。开发者可以传递 [BCP 47](https://www.rfc-editor.org/rfc/rfc5646.html) 和 [IANA 语言子标签注册表](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry) 支持的语言代码，不区分大小写，必须使用短横线 `-` 作为连接符。

## 默认语言 {#default-language}

多语言是可选项，默认值是所在国家或地区的官方语言，如不存在官方语言或有多种官方语言，我们将选择其中最为流行或使用人数较高的语言。

## 回退顺序 {#fallback-order}

并非所有数据支持全部多语言设置，如果一些数据无法响应你的语言设置时，将按照下列规则回退到下一个所支持的语言：

**没有设置**多语言时，回退顺序是：

```text
1. 官方语言

2. 英语
```

**设置**了一个指定语言时，回退顺序是：

```text
1. 指定语言

2. 指定语言的基础语言

3. 官方语言

4. 英语
```

## 混合的语言 {#mixed-language-responses}

同一次响应可能包含多种语言。API 会按请求语言本地化有译文的字段，但人工撰写的内容或自然语言描述的内容可能会以原文返回。

例如，查询纽约的天气预警并指定 `lang=zh-hans` 时，预警事件名称可以显示为简体中文，而发布机构撰写的预警详情仍为英语。

## 支持的语言 {#supported-language}

以下是和风天气支持的语言和本地化选项，适用于大部分标准字段。API 也可能返回列表之外的语言，比如当地语言的预警信息或城市名称。

{{< language-table >}}
