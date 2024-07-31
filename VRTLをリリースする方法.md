

1. `vmimi-relay-timeline/releases` をベースに `vmimi-relay-timeline/release-2024.X.X-vrtl.X`ブランチを生やす
2. `package.json` `misskey-js/package.json` を更新する
3. `CHANGELOG-VRTL.md` にバージョンマーカーを追記する
4. commit `Release 2024.7.0-vrtl.1`
4. PRを作成
5. CIが通ったのを確認して squish merge
6. `v2024.X.X-vrtl.X` の形式で tag を作成する
7. 必要に応じて各種フォークにも投げる