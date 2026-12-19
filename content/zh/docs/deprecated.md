---
title: 已弃用的产品文档
description: 已弃用产品的开发文档。
url: "/docs/deprecated/"
translationKey: legacy-overview
type: legacy-docs
---

这里保留了已经弃用但依然提供服务的API/SDK文档。对于已经停止服务的产品，将不再提供开发文档。

### Android SDK v4

- 最后版本: 4.20
- 停服日期: 2026-09-01
- 升级至: [Android SDK v5](https://github.com/qwd/qweather-android-sdk)
- [下载文档](https://dl.qweather.com/sites/dev/qweather-sdk-v4-android-doc-zh.md)

### iOS SDK v4

- 最后版本: 4.20
- 停服日期: 2026-09-01
- 升级至: [iOS SDK v5](https://github.com/qwd/qweather-ios-sdk)
- [下载文档](https://dl.qweather.com/sites/dev/qweather-sdk-v4-ios-doc-zh.md)

### WebAPI v7

下列 WebAPI v7 的服务已经弃用或停止服务

| API | endpoint | 停服日期 | 公告 |
|---|---|---|---|
| 空气质量 | `/v7/air/now`<br>`/v7/air/5d` | 2026-06-01 | [查看](https://blog.qweather.com/announce/aqi-webapi-v7-is-about-to-close-in-mid-2026/) |
| 太阳辐照 | `/v7/solar-radiation/{hours}` | 2026-09-01 | [查看](https://blog.qweather.com/announce/solar-radiation-webapi-v7-discontinue/) |
| 天气预警 | `/v7/warning/now` | 2026-10-01 | [查看](https://blog.qweather.com/announce/weather-warning-webapi-v7-discontinue/) |
| 格点天气预报 | `/v7/grid-weather/now`<br>`/v7/grid-weather/{days}`<br>`/v7/grid-weather/{hours}` | 2027-06-01 | [查看](https://blog.qweather.com/announce/weather-forecast-webapi-v7-discontinue/) |
| 城市天气预报 | `/v7/weather/now`<br>`/v7/weather/{days}`<br>`/v7/weather/{hours}` | 2027-06-01 | [查看](https://blog.qweather.com/announce/weather-forecast-webapi-v7-discontinue/) |
| 空气质量时光机 | `/v7/historical/air` | 2027-06-30 | [查看](https://blog.qweather.com/announce/time-machine-webapi-v7-discontinue/) |
| 天气时光机 | `/v7/historical/weather` | 2027-06-30 | [查看](https://blog.qweather.com/announce/time-machine-webapi-v7-discontinue/) |

[下载 WebAPI v7 文档](https://dl.qweather.com/sites/dev/qweather-webapi-v7-deprecated-zh.md)
