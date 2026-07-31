

# China City Weather Query MCP Service

A Model Context Protocol (MCP) service for querying weather in Chinese cities based on the Amap (Gaode) API. This service allows users to retrieve real-time weather conditions and multi-day weather forecasts for cities across China with simple requests.

## Features

- Retrieve accurate weather data for Chinese cities using the Amap Weather API
- Supports querying real-time weather conditions
- Supports querying 3-4 day weather forecasts
- Features intelligent city name recognition, supporting queries at the city and district/county levels
- Supports city name search functionality
- Implemented as a standard MCP service, making it easy to integrate into AI applications

## Installation Instructions

### Prerequisites

- Amap Developer API Key (must be configured via environment variable)

### Installation Steps

1. Clone or download this repository
2. Navigate to the project directory
3. Install dependencies using uv:

```bash
uv venv
source .venv/bin/activate
uv add "mcp[cli]" httpx
```

## Usage

### Start the MCP Service

If you need to manually start the service to test it with a custom client, run the following command in your terminal:

```bash
uv run weather.py
```

### Using the Integrated MCP Service

#### Using in Claude Desktop

To use this in Claude Desktop, add the server configuration by opening the Claude Desktop app configuration file in a text editor. The default path is typically `~/Library/Application Support/Claude/claude_desktop_config.json`. Create the file if it does not exist.

```python
{
    "mcpServers": {
        "amap-weather-mcp-server": {
            "command": "uv",
            "args": [
                "--directory",
                "/ABSOLUTE/PATH/TO/PARENT/FOLDER/weather",
                "run",
                "weather.py"
            ],
            "env": {
                "AMAP_API_KEY": "YOUR_API_KEY_HERE"
            }
        }
    }
}
```

#### Using in Cherry Studio

Configure it as shown below:
![in-cherrystudio](https://r2.nyaashino.com/docs/imgs/amap-weather-mcp-server/use-in-cherrystudio.png)

### Calling the Service

The MCP service provides three main tool functions for weather queries:

1. `get_current_weather`: Retrieves the current weather conditions for a city
2. `get_weather_forecast`: Retrieves the weather forecast for the next few days
3. `search_city`: Searches for city names

Example of calling the service using an MCP client:

```python
from mcp.client import Client

# Connect to the service
client = Client("amap-weather-mcp-server")

# Query real-time weather
current_weather = await client.get_current_weather("北京市")
print(current_weather)

# Query weather forecast
forecast = await client.get_weather_forecast("上海市")
print(forecast)

# Search for city names
cities = await client.search_city("广州")
print(cities)
```

## API Reference

### get_current_weather

Retrieves real-time weather data for a specified city.

**Parameters:**

- `city`: The name of a Chinese city, which should include administrative division identifiers such as province/city/county, e.g., "北京市" (Beijing), "上海市" (Shanghai), "海珠区" (Haizhu District), etc.

**Returns:**
A formatted string containing real-time weather information for the city, including:

- City name
- Weather conditions
- Temperature
- Wind direction
- Wind strength
- Humidity
- Publication time

### get_weather_forecast

Retrieves the weather forecast (for the next 3-4 days) for a specified city.

**Parameters:**

- `city`: The name of a Chinese city, which should include administrative division identifiers such as province/city/county, e.g., "北京市" (Beijing), "上海市" (Shanghai), "浙江省杭州市" (Hangzhou, Zhejiang Province), etc.

**Returns:**
A formatted string containing weather forecast information for the city, including:

- City name
- Dates for the coming days
- Day and night weather conditions
- Day and night temperatures
- Day and night wind direction and strength

### search_city

Searches for matching city names based on a keyword.

**Parameters:**

- `keyword`: A keyword for the city name. It is recommended to include administrative division identifiers such as province/city/county, e.g., "广州市" (Guangzhou), "海珠区" (Haizhu District), etc.

**Returns:**
A string containing a list of matching city names.

## Data Sources

This service uses the weather data API provided by the Amap Open Platform:

- Real-time Weather Data API: <https://restapi.amap.com/v3/weather/weatherInfo>
- City Code Data: AMap_adcode_citycode.csv

## Notes

- This service only supports weather queries for cities in mainland China
- The Amap API may have rate limits on requests
- City name recognition supports direct input of city or district/county names (it is recommended to include administrative division identifiers such as "City", "County", "District", etc.)
- Environment variables must be configured correctly, otherwise API requests will fail

## License

[MIT License](LICENSE)
