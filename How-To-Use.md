# アセット
|種類|配置フォルダ|
|-|-|
|フォント|`assets/font`|
|画像|`assets/image`|
|BGM・効果音|`assets/sound`|

# 画面サイズ
- `src/store/state.js`
   - layout.isMobile モバイルレイアウト設定
   - layout.width モバイル以外の画面幅
   - layout.height モバイル以外の画面高さ

# デバッグ
### デバッググリッドを表示する
- `src/store/state.js`
   - debug.isDebug デバッグ表示
### デバッググリッドの色を変更
- `src/store/state.js`
   - debug.gridColor デバッググリッドの色

# フォント
フォント使用時は別途Config.jsの[設定](https://github.com/yn1323/pheanut/wiki/Config)が必要
### アイコンフォントの使い方
[FontAwesome](https://fontawesome.com/)から好きなアイコンを選択
```
Label({
   text: String.fromCharCode('0xf17b')
   fontFamily: 'FontAwesome_brands' ※
})...
```
※: フォントの種類に応じて以下を使い分けること
- FontAwesome_brands
- FontAwesome_solid
- FontAwesome_regular

### ドット絵フォントの使い方
```
Label({
   text: 'ドット絵フォント'
   fontFamily: 'dotfont' 
})...
```