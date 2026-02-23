# Google Maps API Setup

This guide explains how to set up the Google Maps Static API for satellite imagery retrieval.

## Overview

SolarSeg uses the Google Maps Static API to fetch satellite imagery for solar panel detection. You need a valid API key with billing enabled.

## Step 1: Create a Google Cloud Project

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Click **Select a project** → **New Project**
3. Enter a project name (e.g., "solarseg")
4. Click **Create**

## Step 2: Enable the Maps Static API

1. In Google Cloud Console, go to **APIs & Services** → **Library**
2. Search for "Maps Static API"
3. Click on **Maps Static API**
4. Click **Enable**

## Step 3: Create an API Key

1. Go to **APIs & Services** → **Credentials**
2. Click **+ Create Credentials** → **API Key**
3. Copy the generated API key
4. (Recommended) Click **Edit API Key** to add restrictions:
   - Under **API restrictions**, select **Restrict key**
   - Select **Maps Static API**
   - Click **Save**

## Step 4: Enable Billing

⚠️ **Important**: The Maps Static API requires billing to be enabled.

1. Go to **Billing** in Google Cloud Console
2. Link a billing account to your project
3. Set up budget alerts (recommended)

### Pricing

As of 2024:

- **Free tier**: $200/month credit
- **Static Maps**: $2.00 per 1,000 requests (after free tier)

For typical usage:

- 1 site = 1-4 API calls (depending on zoom levels)
- 100 sites ≈ 200-400 calls ≈ $0.40-0.80

## Step 5: Configure SolarSeg

### Option A: Environment Variable

```bash
# Create .env file
cp .env.example .env

# Edit .env
GOOGLE_MAPS_API_KEY=your_api_key_here
```

### Option B: Direct in Code

```python
import os
os.environ['GOOGLE_MAPS_API_KEY'] = 'your_api_key_here'
```

### Option C: Config File

Edit `configs/demo.yaml`:

```yaml
imagery:
  provider: google
  api_key: your_api_key_here # Not recommended for shared repos
```

## Step 6: Test the API

```python
from src.data.imagery import fetch_static_tile

# Test fetch
image = fetch_static_tile(
    lat=12.9716,
    lon=77.5946,
    zoom=19,
    size=640
)

if image is not None:
    print("API working!")
else:
    print("API error - check your key")
```

Or via CLI:

```bash
python -c "
from src.data.imagery import fetch_static_tile
img = fetch_static_tile(12.9716, 77.5946, 19, 640)
print('Success!' if img is not None else 'Failed')
"
```

## API Request Format

SolarSeg makes requests in this format:

```
https://maps.googleapis.com/maps/api/staticmap?
    center={lat},{lon}
    &zoom={zoom}
    &size={size}x{size}
    &maptype=satellite
    &key={API_KEY}
```

Example:

```
https://maps.googleapis.com/maps/api/staticmap?center=12.9716,77.5946&zoom=19&size=640x640&maptype=satellite&key=YOUR_KEY
```

## Zoom Level Guide

| Zoom | GSD (equator) | Best for                      |
| ---- | ------------- | ----------------------------- |
| 18   | ~0.6 m/px     | Large sites (>1 MW)           |
| 19   | ~0.3 m/px     | Medium sites (500 kWp - 1 MW) |
| 20   | ~0.15 m/px    | Small sites (100-500 kWp)     |
| 21   | ~0.075 m/px   | Micro sites (<100 kWp)        |

SolarSeg automatically selects zoom based on claimed capacity.

## Rate Limits

- **QPS (Queries Per Second)**: 50
- **Daily limit**: None (pay as you go)

SolarSeg implements automatic rate limiting to stay under QPS.

## Troubleshooting

### "API key not valid"

- Check the key is copied correctly
- Ensure Maps Static API is enabled
- Check API key restrictions match

### "Billing not enabled"

- Link a billing account to the project
- Free tier gives $200/month credit

### "Over query limit"

- Wait a moment and retry
- Check if you've exceeded budget
- Implement request throttling

### "Request denied"

- Check API key restrictions
- Ensure Maps Static API is enabled for this key

### Black/empty images

- Location may not have satellite imagery
- Try a different zoom level
- Check if coordinates are valid

## Security Best Practices

1. **Never commit API keys** to version control
2. **Use environment variables** or secure secret storage
3. **Restrict API keys** to specific APIs and referrers
4. **Set budget alerts** to avoid unexpected charges
5. **Rotate keys** if exposed

## Alternatives

If Google Maps is not available:

| Provider   | Pros            | Cons                     |
| ---------- | --------------- | ------------------------ |
| Mapbox     | Good imagery    | Different API            |
| Bing Maps  | Free tier       | Lower resolution         |
| Planet     | High resolution | Expensive                |
| Sentinel-2 | Free            | 10m resolution (too low) |

SolarSeg is designed for Google Maps but can be adapted for other providers.
