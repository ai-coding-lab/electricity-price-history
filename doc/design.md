# electricity-price-history — 設計書

## ディレクトリ構成

```
electricity-price-history/
├── PROMPT.md                 # 要求仕様
├── README.md                 # プロジェクト説明
├── CONVERSATION.md           # 設計判断記録
├── Dockerfile                # nginx:alpine ベース
├── docker-compose.yml        # ポート 8888
├── nginx.conf                # 静的配信設定
├── .gitignore
├── doc/
│   └── design.md             # 本ドキュメント
└── src/
    ├── index.html            # メインアプリ
    ├── summary.html          # 動画冒頭用サマリー
    └── narration-script.json # ナレーション原稿
```

## 使用ライブラリ

| ライブラリ | バージョン | 用途 |
|-----------|----------|------|
| Chart.js  | 4.4.0    | 折れ線グラフ描画（CDN） |
| nginx     | alpine   | 静的ファイル配信 |

## データフロー（コンテナレベル）

```mermaid
flowchart LR
    Browser -->|HTTP :8888| nginx
    nginx -->|静的ファイル| HTML[index.html / summary.html]
    HTML -->|CDN| ChartJS[Chart.js 4.4.0]
```

## データフロー（モジュールレベル）

```mermaid
flowchart TD
    ANNUAL[年別CPIデータ\n2014-2024, 11点] --> GEN[generateMonthly]
    SEASONAL[季節変動オフセット\n12ヶ月パターン] --> GEN
    GEN --> MONTHLY[月別データ\n132点]

    ANNUAL --> ANIM[アニメーションエンジン\nsetInterval]
    MONTHLY --> ANIM

    ANIM -->|ステップごとに| CHART[Chart.js\nline chart]
    ANIM -->|HUD更新| HUD[年/指数/変化率表示]
    ANIM -->|警告判定| WARN[Warning HUD\n2022/2023/2024]
    ANIM -->|バー更新| BARS[比較バー\n賃金 vs 電気代]
```

## アニメーション仕様

| モード | インターバル | データ点数 | 合計時間 |
|--------|------------|----------|---------|
| ANNUAL  | 720ms | 11点（2014-2024） | 約8秒 |
| MONTHLY | 75ms  | 132点（2014/01-2024/12） | 約10秒 |

## 色設計

| 状態 | 指数範囲 | カラー |
|------|---------|--------|
| 安定期 | ≤ 101 | `#00bfff`（シアン） |
| 上昇期 | 101 < x ≤ 115 | `#ffd700`（黄） |
| 急騰期 | > 115 | `#ff0040`（赤） |
| 賃金ライン | — | `#00ff88`（緑、破線） |
| 警告HUD | — | `#ff0040`（点滅） |

## 警告演出タイミング

| 年 | 警告テキスト |
|----|------------|
| 2022 | ⚠️ PRICE SURGE DETECTED |
| 2023 | 🔴 CRITICAL INCREASE — RECORD PRICES |
| 2024 | 💀 HISTORICAL HIGH — +43.8% FROM 2020 |

各警告発動時に画面フラッシュ（赤ビネット）を同時実行。
