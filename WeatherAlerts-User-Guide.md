## Overview

The **WeatherAlerts** script monitors weather conditions from a MySQL database and sends email alerts when predefined thresholds are crossed. Alerts are configured in a JSON file, allowing flexible customization.

## Features

- Monitors weather parameters such as temperature, heat index, rainfall, and pressure.
- Detects increases, decreases, and missing data updates.
- Implements cooldown periods to avoid frequent notifications.
- Sends alerts via email using Gmail API authentication.
- Supports multiple weather stations.

## Installation

### Prerequisites

- Python 3.x
- Required Python libraries:
  ```bash
  pip install pymysql google-auth google-auth-oauthlib google-auth-httplib2 google-auth-transport-requests google-api-python-client
  ```
- A configured MySQL database containing weather data.
- A Gmail account with OAuth2 authentication setup.

### File Setup

- **WeatherAlert.py**: Main script to run alerts.
- **WeatherAlertConf.json**: Configuration file defining alert rules.
- **db_config.json**: Stores database connection details (must be placed in `/etc/wconditions/`).
- **credentials.json**: OAuth2 credentials for Gmail API (must be placed in `/etc/wconditions/`).

## Configuration

### Database Configuration (db_config.json)

Example format:

```json
{
  "dbConfigs": {
    "db1": {
      "weatherStation": "Villebon-sur-Yvette",
      "timezone": "Europe/Paris",
      "latitude": 48.7000,
      "longitude": 2.2325,
      "host": "192.168.17.10",
      "username": "yyyyy",
      "password": "xxxxx",
      "database": "VillebonWeatherReport",
      "tabledwc": "DayWeatherConditions",
      "tablewc": "WeatherConditions",
      "NormalsDB": "ClimateNormals",
      "DefaultNormals": "1991_2020",
      "DefaultNormalsCity": "ParisMontsouris"
    },
    "db2": {
      "weatherStation": "Béthune",
      "timezone": "Europe/Paris",
      "latitude": 50.5346,
      "longitude": 2.6307,
      "host": "192.168.17.10",
      "username": "yyyyy",
      "password": "xxxxxxxx",
      "database": "BethuneWeatherReport",
      "tabledwc": "DayWeatherConditions",
      "tablewc": "WeatherConditions",
      "NormalsDB": "ClimateNormals",
      "DefaultNormals": "1991_2020",
      "DefaultNormalsCity": "LilleLesquin"
    }
  }
}
```

### Alert Configuration (WeatherAlertConf.json)

Example alert:

```json
{
  "name": "HeatIndex Danger",
  "weather_field": "WC_heatIndex",
  "weather_unit": "°C",
  "alert_type": "increase",
  "threshold": 41,
  "time_ago": "0m",
  "enabled": true,
  "message": "Heat Index exceeded 41°C: Heat exhaustion likely; heatstroke possible.",
  "cooldown": 60,
  "stations": ["db1"],
  "recipients": ["your_email@gmail.com"]
}
```

- **name**: Alert name.
- **weather_field**: Database field to monitor.
- **alert_type**: `increase`, `decrease`, or `no_update`.
- **threshold**: Value to trigger alert.
- **time_ago**: Time window for comparison (e.g., `1h` for 1 hour ago).
- **enabled**: `true` to activate the alert.
- **message**: Custom message in email notification.
- **cooldown**: Minimum time (in minutes) before the same alert is sent again.
- **stations**: List of weather stations.
- **recipients**: Email addresses to notify.
- **exclude_hours**: List of hours to exclude (e.g., `[6, 9]` to ignore sunrise cooling periods).
- **exclude_months**: List of months to exclude (e.g., `[12, 1, 2]` to ignore winter months).

## Running the Script

To execute the script manually:

```bash
python3 WeatherAlert.py
```

For debug mode:

```bash
python3 WeatherAlert.py --debug
```

## Email Notifications

When an alert is triggered, an email is sent with:

- Alert name
- Affected weather station
- Weather parameter and threshold
- Current and past values
- Reason for triggering the alert

## Logging

The script logs activities using Python's logging module. Logs include alerts triggered, cooldown status, and database queries.

## Troubleshooting

- Ensure the database connection is correctly configured.
- Check `token.json` for valid Gmail API authentication.
- Verify that alerts are enabled and the cooldown period has expired.
- Run the script in debug mode for detailed logs.

## Automating Execution

To run the script periodically, use a cron job:

```bash
crontab -e
```

Add the following line to execute the script every 10 minutes:

```bash
*/10 * * * * /usr/bin/python3 /path/to/WeatherAlert.py
```

## License

This software is licensed under the GNU General Public License (GPL-3.0).



