## ふつうにmergeするフォークの場合

nirila buisoとか

1. 各種マージ済フォークの`develop`相当のコミットに`vmimi-relay-timeline/forks/<fork-name>`ブランチを生やす
2. `git merge anatawa12/vmimi-relay-timeline/generic`をする
3. (if needed) コンフリクト解消
3. (if needed) changelogの内容を転記
   この際、`fix`は`Fix` `chore`は`Enhance` `feat`は`Feat`で行う
4. git push
5. PR作成

## Squish Mergeするフォークの場合
1. 前回のsquishマージコミットに`vmimi-relay-timeline/forks/<fork-name>`ブランチを生やす
2. 前回のマージするときの`anatawa12/vmimi-relay-timeline/generic` ブランチのコミットを `git merge` する。この際に常にHEADを使う
2. `git merge anatawa12/vmimi-relay-timeline/generic`をする
3. (if needed) コンフリクト解消
4. git push
5. PR作成
