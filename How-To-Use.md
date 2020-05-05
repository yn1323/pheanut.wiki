## アセット
|種類|配置フォルダ|
|-|-|
|フォント|`assets/font`|
|画像|`assets/image`|
|BGM・効果音|`assets/sound`|

## 画面サイズ
- `src/store/state.js`
   - layout.isMobile モバイルレイアウト設定
   - layout.width モバイル以外の画面幅
   - layout.height モバイル以外の画面高さ

## デバッグ
### デバッググリッドを表示する
- `src/store/state.js`
   - debug.isDebug デバッグ表示
### デバッググリッドの色を変更
- `src/store/state.js`
   - debug.gridColor デバッググリッドの色