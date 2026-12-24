# altstore-source

mikuta0407 のアプリを配布する [AltStore PAL](https://altstore.io) のソースです。

AltStore で次の URL をソースとして追加してください。

```
https://mikuta0407.github.io/altstore-source/source.json
```

## アプリ

- [mRemote](https://github.com/mikuta0407/mRemote) — iPhone・iPad から RDP と SSH でつなぐアプリ
- [SubDeck](https://github.com/mikuta0407/SubDeck) — Subsonic・Navidrome サーバーで音楽を聴くアプリ
- [NP21i](https://github.com/mikuta0407/NP21i) — iPhone・iPad で動く PC-98 エミュレータ（MIDI 対応）
- [HalfRack](https://mikuta0407.github.io/altstore-source/apps/halfrack/) — 手持ちのソフトウェア音源を鳴らす MIDI プレーヤー（MIDI 入力対応）

## 構成

- `source.json`: ソース本体。GitHub Pages から配信します
- `apps/<app>/`: アイコンとスクリーンショット
- Releases: Apple が公証した ADP。タグ `<app>-<version>-<build>` ごとに `manifest.json`・`signature`・各 variant と各 delta(アップデート用の差分)の ipa を置き、`source.json` の `assetURLs` から参照します
