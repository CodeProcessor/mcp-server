# MCP Servers

A collection of [Model Context Protocol (MCP)](https://modelcontextprotocol.io) servers built with [FastMCP](https://github.com/jlowin/fastmcp).

## Servers

| Server | Port | Description |
|--------|------|-------------|
| [weather](#weather) | 8008 | US weather alerts and forecasts via the National Weather Service API |
| [tesseract-ocr](#tesseract-ocr) | 8010 | OCR text extraction from images using Tesseract |

---

## Weather

**Directory:** `weather/`
**Requirements:** Python 3.12+

Provides real-time weather data for the United States using the [National Weather Service API](https://www.weather.gov/documentation/services-web-api). Coverage is limited to US locations and territories.

### Tools

#### `get_alerts(state: str)`
Get active weather alerts for a US state.

- `state`: Two-letter state code (e.g. `CA`, `NY`, `TX`)

#### `get_forecast(latitude: float, longitude: float)`
Get the weather forecast for a specific location.

- `latitude`: Decimal degrees latitude
- `longitude`: Decimal degrees longitude

### Setup

```bash
cd weather
uv sync
```

### Running

**HTTP server (recommended):**
```bash
just run-weather
# or
uv run fastmcp run weather.py:mcp --transport http --port 8008 --host 0.0.0.0
```

**stdio (for VS Code / Claude Desktop):**
```json
{
  "servers": {
    "weather": {
      "type": "stdio",
      "command": "uv",
      "args": ["--directory", "/path/to/mcp-server/weather", "run", "weather.py"]
    }
  }
}
```

---

## Tesseract OCR

**Directory:** `tesseract-ocr/`
**Requirements:** Python 3.13+, [Tesseract](https://github.com/tesseract-ocr/tesseract) installed on the system

Extracts text from images using Tesseract OCR. Accepts images as base64-encoded strings or direct URLs.

### System Dependency

Tesseract must be installed separately before running this server:

```bash
# Ubuntu / Debian
sudo apt install tesseract-ocr

# macOS
brew install tesseract
```

### Tools

#### `ocr_image_from_base64(base64_image: str, language: str = "eng")`
Run OCR on a base64-encoded image.

- `base64_image`: Base64-encoded image data
- `language`: Tesseract language code (default: `eng`)

#### `ocr_image_from_url(image_url: str, language: str = "eng")`
Run OCR on an image fetched from a URL.

- `image_url`: HTTP/HTTPS URL pointing to an image
- `language`: Tesseract language code (default: `eng`)

### Setup

```bash
cd tesseract-ocr
uv sync
```

### Running

**HTTP server (recommended):**
```bash
just run-ocr
# or
uv run fastmcp run ocr.py:mcp --transport http --port 8010 --host 0.0.0.0
```

---

## Prerequisites

- [uv](https://docs.astral.sh/uv/getting-started/installation/) — Python package manager
- [just](https://just.systems/) — command runner (optional, for convenience commands)

## Quick Start

```bash
# List available commands
just

# Run both servers (in separate terminals)
just run-weather
just run-ocr
```

## License

See [LICENSE](LICENSE).
