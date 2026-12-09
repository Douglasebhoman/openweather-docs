# Quick Reference

A handy summary of everything you need to use the OpenWeather API.

## Base URL
```
https://api.openweathermap.org/data/2.5/weather
```

## Full Request Example

Copy this line and replace `YOUR_API_KEY` with your own key:
```
https://api.openweathermap.org/data/2.5/weather?q=London,uk&appid=YOUR_API_KEY&units=metric
```

## Required Parameters

| Parameter | Description |
|-----------|-------------|
| q, or lat and lon | City name (for example London or London,uk), or coordinates |
| appid | Your API key |

## Optional Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| units | metric, imperial or standard | standard |
| lang | Language for descriptions | en |

## Status Codes

| Code | Meaning |
|------|---------|
| 200 | Success |
| 401 | Invalid API key |
| 404 | City not found |
| 429 | Rate limit exceeded |
| 500 | Server error |

## Useful Links

- [OpenWeather API Docs](https://openweathermap.org/current)
- [Your API Keys](https://home.openweathermap.org/api_keys)
- [OpenWeather Pricing](https://openweathermap.org/price)

!!! tip
    Bookmark this page for quick access whenever you are working
    with the OpenWeather API.