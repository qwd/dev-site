---
title: Language
description: Find the language and locale codes QWeather supports and learn how to use them to request data.
aliases:
- "/docs/start/language/"
translationKey: res-lang
---

QWeather supports a range of languages. The API accepts language tags that follow [BCP 47](https://www.rfc-editor.org/rfc/rfc5646.html) and use valid combinations of subtags from the [IANA Language Subtag Registry](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry). Language tags are case-insensitive and must use hyphens (`-`) to separate subtags.

## Default language {#default-language}

Setting a language is optional. The default is the official language of the country or region. Where there is no official language or there are several, QWeather selects the most widely used language.

## Fallback order {#fallback-order}

Language availability varies by data type. When data is unavailable in the requested language, the API uses the next available language in the order below.

**If you omit the language**

```text
1. Local official language

2. English
```

**If you specify a language**

```text
1. Requested language

2. Base language of requested language

3. Local official language

4. English
```

## Mixed language responses {#mixed-language-responses}

A single response can contain more than one language. The API uses the requested language for fields with translations. Human-written text and other free-form descriptions may appear in their original language.

For example, when you request a weather alert for New York with `lang=zh-hans`, the alert event name may appear in Simplified Chinese while the details written by the issuing agency remain in English.

## Supported languages {#supported-language}

The table lists the languages and locales QWeather supports for most standard fields. The API may also return text in languages outside this list, such as local-language alert messages or city names.

{{< language-table >}}
