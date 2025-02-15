# Day_Forecast Class Documentation

The `Day_Forecast` class represents a daily weather forecast, including various attributes such as temperature, wind speed, precipitation probability, and more. This class is part of a weather forecasting system that processes data from APIs such as the National Weather Service API.

## Table of Contents
- [Overview](#overview)
- [Attributes](#attributes)
- [Methods](#methods)
  - [__init__()](#init)
  - [__wind_speed_to_tuple()](#_wind_speed_to_tuple)
  - [temp_in_c()](#temp_in_c)
  - [__str__()](#str)
- [Example Usage](#example-usage)
- [License](#license)

---

## Overview

The `Day_Forecast` class processes daily weather forecast data and provides attributes and methods to interact with the forecast details. It handles various data points, such as temperature, wind speed, chance of rain, and more.

---

## Attributes

The `Day_Forecast` class has the following attributes:

- **index** (`int`): The numerical index of the forecast.
- **name** (`str`): The name of the day (e.g., "Today").
- **effect_startTime** (`datetime`): The start time of the forecast effect, parsed from ISO 8601 format.
- **effect_endTime** (`datetime`): The end time of the forecast effect, parsed from ISO 8601 format.
- **isDaytime** (`bool`): Indicates whether it is daytime (True) or nighttime (False).
- **temperature** (`int`): The temperature in Fahrenheit.
- **chance_of_rain** (`int`): The probability of precipitation, represented as a percentage.
- **wind_speed** (`tuple`): A tuple representing the wind speed range (low, high). If only one value is provided, the second value is set to `-1`.
- **wind_direction** (`str`): The direction of the wind (e.g., "N" for North).
- **summary** (`str`): A short summary of the forecast (e.g., "Slight Chance Light Snow").
- **full_forecast** (`str`): A detailed forecast description providing more context (e.g., "A slight chance of snow between 7am and 2pm...").
- **hourly_forecast** (`list`): A list of hourly forecast data (currently empty by default).

---

## Methods

### `__init__(self, **kwargs) -> None`

The constructor initializes the `Day_Forecast` object with the provided keyword arguments. These arguments include weather-related information such as temperature, wind speed, chance of rain, and more.

**Arguments:**
- `number` (int): The index of the forecast.
- `name` (str): The name of the day.
- `startTime` (str): The start time of the forecast in ISO 8601 format.
- `endTime` (str): The end time of the forecast in ISO 8601 format.
- `isDaytime` (bool): Indicates if it is daytime.
- `temperature` (int): Temperature in Fahrenheit.
- `probabilityOfPrecipitation` (dict): Dictionary containing precipitation probability information.
- `windSpeed` (str): Wind speed range (e.g., "15 to 20 mph").
- `windDirection` (str): Wind direction.
- `shortForecast` (str): A short description of the forecast.
- `detailedForecast` (str): A detailed forecast description.

---

### `__wind_speed_to_tuple(self, value: str) -> tuple`

Converts a wind speed string into a tuple representing a range. If only one wind speed value is provided, the second value is set to `-1`.

**Arguments:**
- `value` (str): Wind speed as a string (e.g., "15 to 20 mph").

**Returns:**
- `tuple`: A tuple containing the low and high wind speed values.

---

### `temp_in_c(self) -> float`

Converts the temperature from Fahrenheit to Celsius.

**Returns:**
- `float`: The temperature in Celsius.

---

### `__str__(self) -> str`

Returns a string representation of the forecast, including the day's name and the full forecast description.

**Returns:**
- `str`: A formatted string containing the day's name and full forecast description.

---

## Example Usage

```python
from dateutil import parser
from day_forecast import Day_Forecast

# Creating a Day_Forecast object with sample data
day_forecast_temp = Day_Forecast(**{
    "number": 1,
    "name": "Today",
    "startTime": "2025-02-15T06:00:00-06:00",
    "endTime": "2025-02-15T18:00:00-06:00",
    "isDaytime": True,
    "temperature": 28,
    "temperatureUnit": "F",
    "temperatureTrend": "",
    "probabilityOfPrecipitation": {
        "unitCode": "wmoUnit:percent",
        "value": 20
    },
    "windSpeed": "15 to 20 mph",
    "windDirection": "N",
    "icon": "https://api.weather.gov/icons/land/day/snow,20?size=medium",
    "shortForecast": "Slight Chance Light Snow",
    "detailedForecast": "A slight chance of freezing drizzle before 7am, then a slight chance of snow between 7am and 2pm. Cloudy. High near 28, with temperatures falling to around 20 in the afternoon. North wind 15 to 20 mph, with gusts as high as 35 mph. Chance of precipitation is 20%. New snow accumulation of less than half an inch possible. Little or no ice accumulation expected."
})

# Print the forecast
print(day_forecast_temp)

# Get the temperature in Celsius
print(day_forecast_temp.temp_in_c())
