## ふつうにmergeするフォークの場合

nirila buisoとか

1. 各種マージ済フォークの`develop`相当のコミットに`vmimi-relay-timeline/forks/<fork-name>`ブランチを生やす
2. `git merge anatawa12/vmimi-relay-timeline/generic`をする
3. (if needed) コンフリクト解消
3. (if needed) changelogの内容を転記
   この際、`fix`は`Fix`、`chore`/`feat`は`Enhance`で行う。なお順番は`Enhance`がさき`Fix`があと
4. git push
5. PR作成

## Squish Mergeするフォークの場合
1. 前回のsquishマージコミットに`vmimi-relay-timeline/forks/<fork-name>`ブランチを生やす
2. 前回のマージするときの`anatawa12/vmimi-relay-timeline/generic` ブランチのコミットを `git merge` する。この際に常にHEADを使う
2. `git merge anatawa12/vmimi-relay-timeline/generic`をする
3. (if needed) コンフリクト解消
4. git push
5. PR作成

## PRのテンプレート

title: Upgrade vmimi relay timeline to 2024.X.X-vrtl.X

What

```
Vmimi Relay Timelineを更新します

主な変更点は`CHANGELOG-VRTL.md`を参照してください。
```
