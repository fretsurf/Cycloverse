# Ride Score: an iPhone widget made with Claude

A Home Screen widget that rates cycling conditions from 0 to 100, hour by hour, for commuting and for recreation. It also shows what is pulling the score down.

## What you need

- An iPhone or iPad with iOS 26.4 or later
- The newest Claude app
- A Claude Pro, Max or Ultra plan (widgets are in beta)

Widgets can't be shared directly, so you ask Claude to make your own.

## 1. Send Claude this prompt

Fill in the [brackets] with your own commute first.

> Make me an iPhone Home Screen widget that rates cycling conditions from 0 to 100, hour by hour from 6 AM to 8 PM, using the weather where I am: feels-like temperature, rain, wind, gusts, air quality, UV and daylight. Give one score for commuting and one for recreation.
>
> My commute is [minutes] each way on workdays. I leave home between [start] and [end], and I'd like the best time to head back between [start] and [end]. Recreation is for weekends and US holidays: find the best 2 hours.
>
> Show an icon for what lowers each hour's score, and the points lost for my next ride.

## 2. Add it to your Home Screen

1. Open the Claude app once and allow the widget's access to location and weather if its card asks.
2. Touch and hold the Home Screen, tap **Edit**, then **Add Widget**.
3. Choose **Claude**, swipe to **Widgets** in the size you want, and tap **Add Widget**.
4. Tap **Choose**, then tap your widget.

## 3. Make it yours

Ask for changes in the same chat, in plain words. Two that shaped this one:

- "Can we do hour by hour rating instead of the bicycle image?"
- "How can we highlight major causes that affect the score negatively, e.g. rain, wind or cold?"

## How the score works

Each hour starts at 100 and loses points for each condition.

| Condition | Starts to cost points |
|---|---|
| Feels-like temperature | Below 40 °F or above 90 °F |
| Rain | Any chance or amount, more as it rises |
| Wind | Above about 7 mph |
| Gusts | Above about 19 mph |
| Air quality | Above 50 AQI |
| UV index | Above 5 |
| Darkness | Any hour without daylight |

- **Commute** scores weigh rain more heavily.
- **Recreation** scores weigh heat, cold, wind, air quality and darkness more heavily.
- **Dangerous conditions cap the score at 10:** storms, ice, feels-like 32 °F or below or 98 °F or above, and AQI above 200.
- **Snow, or gusts of about 40 mph or more, cap it at 20.**
- **Major causes** are those that cost 8 points or more.

To get the same scoring, paste this section into your prompt too. The score is a rough guide, so check the conditions yourself before you ride.

## Weather data

Forecast and air quality come from [Open-Meteo](https://open-meteo.com), which needs no key.
