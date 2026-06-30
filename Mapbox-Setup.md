# Mapbox Setup

The WNTR Map View integrates water distribution networks with real-world geographic data using Mapbox. This guide explains how to configure Mapbox for the geographic network visualization feature.

The map view is implemented in `src/components/hydraulic/WNTRMapViewer.tsx`, alongside the other WNTR visualizers (`WNTRSimulationViewer.tsx`, `WNTRIntermediateViewer.tsx`, `WNTRSimpleViewer.tsx`). It is one of the rendering modes available for a loaded EPANET network, next to the standard graph view.

## Features

- **Geographic network visualization**: display hydraulic networks on real-world maps
- **Multiple base maps**: Streets, Satellite, Outdoors, Light, and Dark themes
- **Network overlay**: visualize nodes (junctions, tanks, reservoirs) and links (pipes, pumps, valves) on top of the map
- **Simulation results**: color-coded pressure and flow visualization
- **Interactive elements**: click on network elements for detailed information
- **Export to GeoJSON**: export network data in geographic format

## Setup Instructions

### 1. Create a Mapbox Account

1. Visit [Mapbox sign-up](https://account.mapbox.com/auth/signup/)
2. Sign up for a free account
3. Verify your email address

### 2. Get Your Access Token

1. Log in to your [Mapbox account](https://account.mapbox.com/)
2. Navigate to the [Access Tokens page](https://account.mapbox.com/access-tokens/)
3. Copy your default public token or create a new one

### 3. Configure the Application

1. Create a `.env` file in the project root if it doesn't already exist (you can start from `.env.example`):
   ```bash
   cp .env.example .env
   ```

2. Add your Mapbox token to `.env`:
   ```env
   VITE_MAPBOX_ACCESS_TOKEN=your_mapbox_access_token_here
   ```

3. (Optional) Configure the default map center and zoom:
   ```env
   VITE_DEFAULT_MAP_LNG=-70.9
   VITE_DEFAULT_MAP_LAT=42.35
   VITE_DEFAULT_MAP_ZOOM=9
   ```
   These three variables are optional — if omitted, the application falls back to the same defaults shown above.

4. Restart the development server:
   ```bash
   npm run dev
   ```

`VITE_MAPBOX_ACCESS_TOKEN` is required for network visualization; see the "Configuration" wiki page for the full list of environment variables used by Boorie.

## Usage

1. Open a hydraulic project and navigate to the WNTR Network section
2. Use the toggle to switch between "Graph View" and "Map View"
3. Load an EPANET `.inp` file
4. The network is automatically overlaid on the map once coordinates are available

## Map Controls

- **Pan**: click and drag to move the map
- **Zoom**: use the mouse wheel or the zoom controls
- **Rotate**: right-click and drag to rotate
- **Network toggle**: use the layers control to show/hide the network overlay
- **Base map**: change the map style in settings (Streets, Satellite, etc.)

## Coordinate Systems

The map view positions networks based on, in order of priority:

1. Geographic bounds specified in the network data (coordinates embedded in the EPANET `.inp` file)
2. The default center configured via `VITE_DEFAULT_MAP_LNG` / `VITE_DEFAULT_MAP_LAT`
3. Automatic scaling/fitting based on network extent

For accurate geographic placement, make sure your EPANET model includes proper coordinate information (most EPANET tools can export real-world coordinates in the `[COORDINATES]` section of the `.inp` file).

## Troubleshooting

### Token Not Working
- Make sure there are no leading/trailing spaces in the token value
- Check that the `.env` file is in the project root
- Verify the token starts with `pk.` (public token)

### Map Not Loading
- Check the browser/DevTools console for errors
- Ensure you have internet connectivity (Mapbox tiles are fetched remotely)
- Try clearing the browser cache, or restart the Electron app

### Network Not Visible
- Click the layers control to make sure the network overlay is enabled
- Confirm the `.inp` file loaded successfully (check the WNTR panel status)
- Adjust overlay opacity in the map settings

## Free Tier Limits

Mapbox's free tier currently includes generous monthly allowances for map loads, tile requests, and geocoding requests, which is typically sufficient for development and small-scale usage. Check [Mapbox's current pricing page](https://www.mapbox.com/pricing) for up-to-date limits, since these are controlled by Mapbox and may change independently of this guide.

## Security Note

- Never commit your `.env` file to version control (it is already covered by `.gitignore`)
- For production builds/distribution, prefer scoped, restricted Mapbox tokens over your account's default token
- Treat the Mapbox token like any other credential — rotate it if it is ever exposed
