# Weather MCP Server

A Model Context Protocol (MCP) server that provides current weather data for any location using latitude and longitude coordinates.

## Features

- Get current weather conditions for any location
- Temperature data (actual and "feels like")
- Humidity percentage
- Wind speed
- Precipitation and rain data
- Day/night detection
- Uses Open-Meteo API for reliable weather data

## Installation

1. Clone this repository
2. Install dependencies:
   ```bash
   npm install
   ```

## Usage

### As an MCP Server

The server can be used with any MCP-compatible client. Configure your MCP client to use this server:

```json
{
  "mcpServers": {
    "weather-server": {
      "command": "node",
      "args": ["/path/to/weather-mcp/weather.js"]
    }
  }
}
```

### Available Tools

#### `get_weather`

Get current weather data for a given location.

**Parameters:**

- `latitude` (number): Latitude coordinate
- `longitude` (number): Longitude coordinate

**Returns:**

- Current temperature (Fahrenheit)
- Apparent temperature (feels like)
- Relative humidity (percentage)
- Wind speed (mph)
- Precipitation data (inches)
- Day/night status

## Example

```javascript
// Example usage in an MCP client
const weatherData = await mcpClient.callTool("get_weather", {
  latitude: 40.7128,
  longitude: -74.006,
});

console.log(weatherData.structuredOutput);
```

## API Reference

The server uses the Open-Meteo API (https://open-meteo.com/) which provides:

- Free weather data
- No API key required
- High accuracy
- Global coverage

## Dependencies

- `@modelcontextprotocol/sdk`: MCP server framework
- `openmeteo`: Weather API client
- `zod`: Schema validation

## License

ISC

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## Support

For issues and questions, please open an issue on the GitHub repository.
