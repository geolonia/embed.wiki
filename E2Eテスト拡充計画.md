# E2E テスト拡充計画

## 現状分析

### 既存E2Eテスト (3ファイル / 8テストケース)

| ファイル | テスト数 | 内容 |
|---------|---------|------|
| `e2e/basic.spec.ts` | 4 | 基本表示、デフォルト中心座標、コンソールエラー無し、Shadow DOM内Attribution |
| `e2e/map.spec.ts` | 2 | コントロール無し状態でのMap生成、タイル描画(WebGLピクセル検証) |
| `e2e/external-style.spec.ts` | 2 | 外部スタイルURL表示、リクエスト検証 |

### HTMLテストページ (4ファイル)

| ファイル | 用途 |
|---------|------|
| `docs/e2e/basic.html` | scriptタグのAPIキー、`.geolonia`クラス |
| `docs/e2e/data-key.html` | `data-key`属性でのAPIキー指定 (**未使用**) |
| `docs/e2e/nocontrol.html` | 全コントロール無効 |
| `docs/e2e/external-style.html` | 外部スタイルURL |

### ユニットテストでカバー済みの領域

- `keyring.ts`: APIキーパース、ステージ設定、スタイル判定
- `parse-atts.ts`: デフォルト属性パース
- `util.ts`: `isURL`, `getContainer`, `getStyle`, `getOptions`, `parseControlOption`, `sanitizeDescription` 等
- `simplestyle.ts`: GeoJSON読み込み、クラスタ、`fitBounds`

### ユニットテストでカバーされていない領域 (E2Eで埋めるべきギャップ)

- `geolonia-map.ts` (430行) — コンストラクタ、transformRequest、コントロール、マーカー、ポップアップ、3D、ジェスチャー、エラーハンドリング
- `render.ts` (122行) — DOM走査、遅延読み込み、プラグインシステム、MutationObserverクリーンアップ
- `simplestyle-vector.ts` (258行) — ベクトルタイル描画全般
- `embed.ts` (58行) — `window.geolonia`公開、グローバル初期化
- `embed-core.ts` (23行) — 副作用なしエントリ

---

## テスト拡充計画

### 優先度 P0: 基本機能の網羅

#### 1. `data-*` 属性による地図設定 (`e2e/data-attributes.spec.ts`)

**HTMLページ**: `docs/e2e/data-attributes.html` (新規)

| # | テストケース | 検証内容 |
|---|------------|---------|
| 1.1 | `data-lat` / `data-lng` で中心座標を指定 | `map.getCenter()` が指定値と一致 |
| 1.2 | `data-zoom` でズームレベルを指定 | `map.getZoom()` が指定値と一致 |
| 1.3 | `data-min-zoom` / `data-max-zoom` | ズーム範囲が制限される |
| 1.4 | `data-bearing` / `data-pitch` | 回転・傾きが適用される |
| 1.5 | `data-hash="on"` | URL hashにズーム/座標が反映される |
| 1.6 | `data-lang` でスタイル言語切替 | スタイルURLに言語パラメータが含まれる |
| 1.7 | `data-style` でGeoloniaスタイル名指定 | `geolonia/basic-v2` 等の論理名がCDN URLに解決 |
| 1.8 | `data-key` でAPIキー指定 | 既存 `data-key.html` を活用。タイルリクエストにキーが含まれる |

#### 2. マーカーとポップアップ (`e2e/marker-popup.spec.ts`)

**HTMLページ**: `docs/e2e/marker.html`, `docs/e2e/popup.html` (新規)

| # | テストケース | 検証内容 |
|---|------------|---------|
| 2.1 | デフォルトマーカー表示 (`data-marker="on"`) | `.maplibregl-marker` 要素が存在 |
| 2.2 | マーカー非表示 (`data-marker="off"`) | マーカー要素が存在しない |
| 2.3 | カスタムマーカー色 (`data-marker-color`) | SVGのfill色が指定色と一致 |
| 2.4 | ポップアップ表示 (`data-open-popup="on"`) | ページロード時にポップアップが開いている |
| 2.5 | ポップアップ内容 (`data-custom-marker-inner`) | 指定HTMLがポップアップ内に表示 |
| 2.6 | マーカークリックでポップアップ開閉 | クリックイベントでポップアップのtoggle |

#### 3. コントロールウィジェット (`e2e/controls.spec.ts`)

**HTMLページ**: `docs/e2e/controls.html` (新規、各コントロールのon/off組み合わせ)

| # | テストケース | 検証内容 |
|---|------------|---------|
| 3.1 | デフォルトでナビゲーションコントロール表示 | `.maplibregl-ctrl-zoom-in` 存在 |
| 3.2 | `data-navigation-control="off"` で非表示 | ナビゲーション要素が無い |
| 3.3 | `data-fullscreen-control="on"` | フルスクリーンボタンが表示 |
| 3.4 | `data-scale-control="on"` | スケールバーが表示 |
| 3.5 | `data-geolocate-control="on"` | 位置情報ボタンが表示 |
| 3.6 | コントロール位置指定 (`data-navigation-control="top-left"`) | 指定位置にコントロールが配置 |
| 3.7 | GeoloniaコントロールにGeoloniaロゴが表示 | `.geolonia-ctrl` 内にロゴ画像 |

---

### 優先度 P1: 認証とデータ表示

#### 4. APIキー認証フロー (`e2e/authentication.spec.ts`)

**HTMLページ**: `docs/e2e/auth-missing-key.html` (新規)

| # | テストケース | 検証内容 |
|---|------------|---------|
| 4.1 | scriptタグのクエリパラメータからAPIキー取得 | タイルリクエストURLに`key=`パラメータ |
| 4.2 | `data-key` 属性によるAPIキー上書き | `data-key`の値がリクエストに使用される |
| 4.3 | セッションIDがタイルリクエストに付与 | リクエストURLに`session=`パラメータ |
| 4.4 | Geoloniaドメイン以外のURLにはキーを付与しない | 外部タイルURLにkey/sessionが無い |

#### 5. GeoJSON / SimpleStyle表示 (`e2e/geojson.spec.ts`)

**HTMLページ**: `docs/e2e/geojson-inline.html`, `docs/e2e/geojson-url.html` (新規)

| # | テストケース | 検証内容 |
|---|------------|---------|
| 5.1 | `data-geojson` URLでGeoJSON読み込み | ソースとレイヤーが追加される |
| 5.2 | インラインGeoJSON (CSS selector指定) | GeoJSON要素からデータ取得・描画 |
| 5.3 | クラスタ表示 (`data-cluster="on"`) | クラスタレイヤーが存在 |
| 5.4 | ポイントクリックでSimpleStyleポップアップ | `title`/`description`がポップアップに表示 |
| 5.5 | GeoJSON取得失敗時のエラーハンドリング | コンソールエラーがあるがクラッシュしない |

#### 6. ベクトルタイル / SimpleStyleVector (`e2e/vector-tiles.spec.ts`)

**HTMLページ**: `docs/e2e/simple-vector.html` (新規)

| # | テストケース | 検証内容 |
|---|------------|---------|
| 6.1 | `data-simple-vector` でベクトルタイル読み込み | ベクトルソースが追加される |
| 6.2 | 自動ズーム (fitBounds) | タイル読み込み後にboundsが調整される |
| 6.3 | フィーチャークリックでポップアップ | ベクトルタイルのフィーチャーでポップアップ表示 |

---

### 優先度 P2: ライフサイクルとエッジケース

#### 7. 遅延読み込み (`e2e/lazy-loading.spec.ts`)

**HTMLページ**: `docs/e2e/lazy-loading.html` (新規、ページ下部に地図配置)

| # | テストケース | 検証内容 |
|---|------------|---------|
| 7.1 | `data-lazy-loading="on"` (デフォルト) でビューポート外の地図が未初期化 | スクロール前はcanvasなし |
| 7.2 | スクロールして表示範囲に入ると地図が初期化 | スクロール後にcanvasが出現 |
| 7.3 | `data-lazy-loading="off"` で即座に初期化 | ページロード直後にcanvas存在 |

#### 8. 複数地図 (`e2e/multiple-maps.spec.ts`)

**HTMLページ**: `docs/e2e/multiple-maps.html` (新規)

| # | テストケース | 検証内容 |
|---|------------|---------|
| 8.1 | 同一ページに複数の `.geolonia` 地図 | 全地図が独立して描画 |
| 8.2 | 異なるスタイルの地図を同時表示 | 各地図が正しいスタイルを使用 |
| 8.3 | 異なるdata属性の地図を同時表示 | 各地図が独立した設定を持つ |

#### 9. ジェスチャーハンドリング (`e2e/gesture-handling.spec.ts`)

**HTMLページ**: `docs/e2e/gesture.html` (新規)

| # | テストケース | 検証内容 |
|---|------------|---------|
| 9.1 | `data-gesture-handling="on"` でスクロールズーム無効 | ホイールイベントで地図がズームしない |
| 9.2 | `data-interactive="off"` で全操作無効 | ドラッグ・ズーム・回転が無効 |
| 9.3 | Ctrl+ホイールでズーム可能 (ジェスチャーハンドリング有効時) | Ctrl押下中はズーム動作 |

#### 10. 地図の削除とクリーンアップ (`e2e/cleanup.spec.ts`)

**HTMLページ**: `docs/e2e/cleanup.html` (新規、動的にDOMを操作)

| # | テストケース | 検証内容 |
|---|------------|---------|
| 10.1 | 地図コンテナをDOMから削除 | MutationObserverで `map.remove()` が呼ばれる |
| 10.2 | 同一コンテナに再度地図を初期化しない | `container.geoloniaMap` による重複防止 |

---

### 優先度 P3: プログラマティックAPI・プラグイン

#### 11. プログラマティック利用 (`e2e/programmatic.spec.ts`)

**HTMLページ**: `docs/e2e/programmatic.html` (新規、JavaScript で `new GeoloniaMap()`)

| # | テストケース | 検証内容 |
|---|------------|---------|
| 11.1 | `new GeoloniaMap('#map')` でCSS selectorから初期化 | 地図が描画される |
| 11.2 | `new GeoloniaMap(element)` でDOM要素から初期化 | 地図が描画される |
| 11.3 | `new GeoloniaMap({container: '#map', ...options})` | MapLibreオプションが反映 |
| 11.4 | `setStyle()` でスタイル切替 | スタイルが動的に変更される |
| 11.5 | `window.geolonia` オブジェクトの公開 | embed.js読み込み後に `window.geolonia` が存在 |

#### 12. プラグインシステム (`e2e/plugin.spec.ts`)

**HTMLページ**: `docs/e2e/plugin.html` (新規)

| # | テストケース | 検証内容 |
|---|------------|---------|
| 12.1 | `registerPlugin()` でプラグイン登録 | プラグインコールバックが全地図に対して呼ばれる |
| 12.2 | DOMContentLoaded前に登録したプラグイン | 地図描画後に実行される |
| 12.3 | プラグインが `map`, `target`, `atts` を受け取る | 引数が正しい型・値 |

#### 13. 3Dレイヤー (`e2e/3d-layers.spec.ts`)

**HTMLページ**: `docs/e2e/3d.html` (新規)

| # | テストケース | 検証内容 |
|---|------------|---------|
| 13.1 | `data-3d="on"` でpitch付き3D表示 | pitchが0でない |
| 13.2 | `visible-on-3d` メタデータのレイヤーが3Dモードで表示 | レイヤーのvisibilityがvisible |
| 13.3 | `hide-on-3d` メタデータのレイヤーが3Dモードで非表示 | レイヤーのvisibilityがnone |

---

## 実装方針

### ヘルパー関数の拡充 (`e2e/helper.ts`)

現状の `waitForMapLoad()` に加え、以下のヘルパーを追加:

```typescript
// 地図インスタンスをブラウザコンテキストから取得
async function getMapInstance(page: Page, selector?: string): Promise<...>

// ネットワークリクエストのインターセプト・検証
async function interceptTileRequests(page: Page): Promise<Request[]>

// 地図のロード完了 + styledata イベント待ち
async function waitForStyleLoad(page: Page, selector?: string): Promise<void>

// 特定のレイヤーが存在するか検証
async function hasLayer(page: Page, layerId: string): Promise<boolean>

// 特定のソースが存在するか検証
async function hasSource(page: Page, sourceId: string): Promise<boolean>

// ポップアップの表示確認
async function isPopupVisible(page: Page): Promise<boolean>
```

### HTMLテストページのテンプレート

各テストページは以下の構造を踏襲:

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <style>
    .geolonia { width: 100%; height: 400px; }
  </style>
</head>
<body>
  <div id="map" class="geolonia" data-...></div>
  <script src="/embed.js?geolonia-api-key=YOUR-API-KEY"></script>
</body>
</html>
```

### テスト実行の安定性

- **タイムアウト**: タイル読み込みを伴うテストは `LOAD_TIMEOUT` を適切に設定 (現状5秒、必要に応じて延長)
- **リトライ**: playwright.config.ts の retries=2 (CI) を活用
- **ネットワーク依存の分離**: 外部タイルサーバーへの依存を最小化。可能であればMSWやPlaywright routeでモック
- **並列実行**: テストページが独立しているため `fullyParallel: true` を維持

### ファイル構成 (最終イメージ)

```
e2e/
  basic.spec.ts           (既存)
  map.spec.ts             (既存)
  external-style.spec.ts  (既存)
  data-attributes.spec.ts (新規)
  marker-popup.spec.ts    (新規)
  controls.spec.ts        (新規)
  authentication.spec.ts  (新規)
  geojson.spec.ts         (新規)
  vector-tiles.spec.ts    (新規)
  lazy-loading.spec.ts    (新規)
  multiple-maps.spec.ts   (新規)
  gesture-handling.spec.ts(新規)
  cleanup.spec.ts         (新規)
  programmatic.spec.ts    (新規)
  plugin.spec.ts          (新規)
  3d-layers.spec.ts       (新規)
  helper.ts               (既存、拡充)

docs/e2e/
  basic.html              (既存)
  data-key.html           (既存)
  nocontrol.html          (既存)
  external-style.html     (既存)
  data-attributes.html    (新規)
  marker.html             (新規)
  popup.html              (新規)
  controls.html           (新規)
  auth-missing-key.html   (新規)
  geojson-inline.html     (新規)
  geojson-url.html        (新規)
  simple-vector.html      (新規)
  lazy-loading.html       (新規)
  multiple-maps.html      (新規)
  gesture.html            (新規)
  cleanup.html            (新規)
  programmatic.html       (新規)
  plugin.html             (新規)
  3d.html                 (新規)
```

---

## 実装順序

| フェーズ | 対象 | テスト数(目安) | 理由 |
|---------|------|-------------|------|
| **Phase 1** | #1 data属性, #2 マーカー/ポップアップ, #3 コントロール | ~21 | 最も使用頻度が高い機能。ユニットテスト不在 |
| **Phase 2** | #4 認証, #5 GeoJSON, #6 ベクトルタイル | ~14 | データ表示の中核機能 |
| **Phase 3** | #7 遅延読み込み, #8 複数地図, #9 ジェスチャー | ~9 | UX・パフォーマンス関連 |
| **Phase 4** | #10 クリーンアップ, #11 プログラマティック, #12 プラグイン, #13 3D | ~13 | 高度な機能・エッジケース |

**合計: 既存8 + 新規約57 = 約65テストケース**