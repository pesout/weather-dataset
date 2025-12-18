# Daily weather forecast for locations in Czechia and Slovakia

The CSV dataset contains data collected from the [MET Norway API](https://api.met.no/weatherapi/locationforecast/2.0/documentation) via a cron job twice a day (at 7 AM and 2 PM). It covers four locations in the Czechia and one in Slovakia.

Each row includes time and location info, current measurements, 1-hour-ahead and 6-hour-ahead forecasts.

## Dataset statistics (current version)

- **Total observations:** 14,235
- **Time period:** December 27, 2021 to December 17, 2025
- **Weather conditions:** 21 different forecast types (clearsky, cloudy, fair, fog, various rain/sleet/snow conditions)

## Locations

| Latitude | Longitude | Altitude (m) | Country |
|----------|-----------|--------------|---------|
| 49.0854 | 16.5154 | 276 | Czechia |
| 49.7003 | 14.8976 | 387 | Czechia |
| 50.2888 | 12.1546 | 589 | Czechia |
| 50.6628 | 15.678 | 964 | Czechia |
| 49.0561 | 22.4817 | 674 | Slovakia |

## Column description

| Column Name | Description | Data Type | Example |
|------------|-------------|-----------|---------|
| id | Unique identifier combining date and time of observation | string | 20211227140012 |
| latitude | Latitude coordinate of the observation location | float | 49.0854 |
| longitude | Longitude coordinate of the observation location | float | 16.5154 |
| altitude | Elevation above sea level in meters | integer | 276 |
| time | Time of observation in HH:MM:SS format | string | 14:00:00 |
| date | Date of observation in YYYY-MM-DD format | string | 2021-12-27 |
| air_pressure | Current air pressure at station level in hPa | float | 976.81 |
| air_pressure_at_sea_level | Current air pressure normalized to sea level in hPa | float | 1010.9 |
| air_temperature | Current air temperature in degrees Celsius | float | 1.9 |
| cloud_area_fraction | Current cloud coverage as a percentage (0-100) | float | 100 |
| dew_point_temperature | Current dew point temperature in degrees Celsius | float | -11 |
| relative_humidity | Current relative humidity as a percentage | float | 37.6 |
| wind_from_direction | Current wind direction in degrees (meteorological convention) | float | 111.8 |
| wind_speed | Current wind speed in meters per second | float | 2.3 |
| precipitation_next_hour | Forecasted precipitation amount for the next hour in mm | string | 0 |
| air_pressure_in_1h | 1-hour-ahead forecast of air pressure at station level in hPa | float | 976.24 |
| air_pressure_at_sea_level_in_1h | 1-hour-ahead forecast of air pressure at sea level in hPa | float | 1010.4 |
| air_temperature_in_1h | 1-hour-ahead forecast of air temperature in degrees Celsius | float | 1.2 |
| cloud_area_fraction_in_1h | 1-hour-ahead forecast of cloud coverage as a percentage | float | 99.2 |
| dew_point_temperature_in_1h | 1-hour-ahead forecast of dew point temperature in degrees Celsius | float | -11.2 |
| relative_humidity_in_1h | 1-hour-ahead forecast of relative humidity as a percentage | float | 39 |
| wind_from_direction_in_1h | 1-hour-ahead forecast of wind direction in degrees | float | 109.1 |
| wind_speed_in_1h | 1-hour-ahead forecast of wind speed in meters per second | float | 2 |
| wind_speed_next_6h | 6-hour-ahead forecast of wind speed in meters per second | float | 1.92 |
| cloud_area_fraction_next_6h | 6-hour-ahead forecast of cloud coverage as a percentage | float | 35.4 |
| precipitation_amount_next_6h | 6-hour-ahead forecast of precipitation amount in mm | string | 0 |
| weather_text_next_6h | 6-hour-ahead weather condition as text | string | fair |
