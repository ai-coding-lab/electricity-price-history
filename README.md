# electricity-price-history

Animated visualization of Japan's electricity price index (CPI) over 10 years (2014–2024).

## Features

- Animated line chart with per-segment color coding (cyan → yellow → red)
- Real-time countup display: year, CPI index, % vs 2020
- Warning HUD with screen flash on price surges (2022–2024)
- Annual / Monthly toggle with replay
- Wage index comparison bars

## Run

```bash
docker compose up --build
```

Open: http://localhost:8888

## Data Sources

- 総務省統計局 消費者物価指数（電気代）2020年基準
- 厚生労働省 毎月勤労統計調査 賃金指数
