# Weather_Class Documentation

The `Weather_Class` is a Python class that fetches and processes weather data from the [National Weather Service (NWS) API](https://www.weather.gov/documentation/services-web-api). This class retrieves weather forecast data based on the provided latitude and longitude coordinates and generates `Day_Forecast` and `Hourly_Forecast` objects.

## Table of Contents
- [Overview](#overview)
- [Attributes](#attributes)
- [Methods](#methods)
  - [__init__()](#init)
  - [__gen_forecast()](#gen_forecast)
  - [print_day_forecast()](#print_day_forecast)
  - [get_forecast()](#get_forecast)
- [Example Usage](#example-usage)
- [License](#license)

---

## Overview

The `Weather_Class` fetches weather data from the NWS API using latitude and longitude coordinates. It retrieves both 12-hour and hourly forecast data, processes it into `Day_Forecast` or `Hourly_Forecast` objects, and provides methods to print or retrieve this forecast data.

This class is ideal for integrating NWS weather data into applications that need to show forecast details for a specific location.

---

## Attributes

- **properties_page** (`dict`): The properties page data retrieved from the NWS API, containing forecast metadata.
- **hr12_forecast_page** (`dict`): The 12-hour forecast data retrieved from the NWS API.
- **hr12_forecast** (`list`): A list of `Day_Forecast` objects representing the 12-hour forecast periods.
- **hourly_forecast_page** (`dict`): The hourly forecast data retrieved from the NWS API.
- **hourly_forecast** (`list`): A list of `Hourly_Forecast` objects representing the hourly forecast periods.

---

## Methods

### `__init__(self, lat: float, long: float) -> None`

The constructor initializes the `Weather_Class` object, fetching weather data from the NWS API using the provided latitude and longitude coordinates.

**Arguments:**
- `lat` (`float`): Latitude of the location.
- `long` (`float`): Longitude of the location.

The constructor retrieves the weather properties page and makes subsequent API requests to get 12-hour and hourly forecast data. It processes these data into `Day_Forecast` and `Hourly_Forecast` objects.

---

### `__gen_forecast(self, periods: list, isHourly: bool = False) -> list`

Generates forecast data objects (either `Day_Forecast` or `Hourly_Forecast`) from the API response.

**Arguments:**
- `periods` (`list`): A list of forecast periods from the NWS API.
- `isHourly` (`bool`, optional): Flag indicating whether the forecast is hourly. Defaults to `False`.

**Returns:**
- `list`: A list of `Day_Forecast` or `Hourly_Forecast` objects.

---

### `print_day_forecast(self, index: int) -> None`

Prints the forecast for a given day, including hourly forecasts.

**Arguments:**
- `index` (`int`): The index of the day forecast to print.

This method prints the 12-hour forecast for the specified index and includes hourly forecast details if available.

---

### `get_forecast(self, index: int) -> dict`

Retrieves the forecast for a given day, including hourly forecasts.

**Arguments:**
- `index` (`int`): The index of the day forecast to retrieve.

**Returns:**
- `dict`: A dictionary containing the 12-hour forecast (`12Hour`) and hourly forecasts (`Hourly`) for the specified day index.

---

## Example Usage

```python
from weather_class import Weather_Class

# Create a Weather_Class object with latitude and longitude
weather = Weather_Class(lat=39.7392, long=-104.9903)

# Print the day forecast for the first day (index 0)
weather.print_day_forecast(index=0)

# Retrieve the forecast for the first day (index 0)
forecast_data = weather.get_forecast(index=0)
print(forecast_data)
