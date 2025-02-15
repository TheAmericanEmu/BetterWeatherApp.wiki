# Hourly_Forecast Class Documentation

The `Hourly_Forecast` class represents an hourly weather forecast, inheriting from the `Day_Forecast` class. This class includes additional attributes like dew point, relative humidity, and the hour index for more detailed forecast data.

## Table of Contents
- [Overview](#overview)
- [Attributes](#attributes)
- [Methods](#methods)
  - [__init__()](#init)
  - [dew_point_to_c()](#dew_point_to_c)
  - [__str__()](#str)
- [Example Usage](#example-usage)
- [License](#license)

---

## Overview

The `Hourly_Forecast` class extends the functionality of the `Day_Forecast` class by adding hourly-specific data such as the dew point and relative humidity. This class also provides methods to convert temperature values to Celsius and a string representation to describe the hourly forecast.

---

## Attributes

In addition to the attributes inherited from `Day_Forecast`, the `Hourly_Forecast` class includes:

- **hr_index** (`int`): The hour index within the day (0 for midnight, 1 for 1am, etc.).
- **dew_point** (`float`): The dew point temperature in Fahrenheit.
- **relative_humidity** (`int`): The relative humidity percentage.

---

## Methods

### `__init__(self, **kwargs) -> None`

The constructor initializes the `Hourly_Forecast` object with additional hourly-specific attributes.

**Arguments:**
- `dewpoint` (dict): Dew point temperature data, with a `value` key representing the dew point in Kelvin.
- `relativeHumidity` (dict): Relative humidity data, with a `value` key representing the humidity percentage.

The constructor also calculates the `hr_index`, representing the hour index within the day (0 for midnight, 1 for 1am, etc.), and converts the dew point from Kelvin to Fahrenheit.

---

### `dew_point_to_c(self) -> float`

Converts the dew point temperature from Fahrenheit to Celsius.

**Returns:**
- `float`: Dew point temperature in Celsius.

---

### `__str__(self) -> str`

Returns a string representation of the hourly forecast, including the forecast details such as temperature, chance of rain, and time.

**Returns:**
- `str`: A formatted string containing the forecast details, such as time, temperature, and chance of rain.

---

## Example Usage

```python
from dateutil import parser
from hourly_forecast import Hourly_Forecast

# Creating an Hourly_Forecast object with sample data
hourly_forecast_temp = Hourly_Forecast(**{
    "number": 1,
    "name": "Today",
    "startTime": "2025-02-15T06:00:00-06:00",
    "endTime": "2025-02-15T18:00:00-06:00",
    "isDaytime": True,
    "temperature": 28,
    "probabilityOfPrecipitation": {
        "unitCode": "wmoUnit:percent",
        "value": 20
    },
    "windSpeed": "15 to 20 mph",
    "windDirection": "N",
    "icon": "https://api.weather.gov/icons/land/day/snow,20?size=medium",
    "shortForecast": "Slight Chance Light Snow",
    "detailedForecast": "A slight chance of freezing drizzle before 7am, then a slight chance of snow between 7am and 2pm. Cloudy. High near 28, with temperatures falling to around 20 in the afternoon. North wind 15 to 20 mph, with gusts as high as 35 mph. Chance of precipitation is 20%. New snow accumulation of less than half an inch possible.",
    "dewpoint": {
        "value": 271.9
    },
    "relativeHumidity": {
        "value": 75
    }
})

# Print the hourly forecast
print(hourly_forecast_temp)

# Get the dew point in Celsius
print(hourly_forecast_temp.dew_point_to_c())
