## ふつうにmergeするフォークの場合

1. 各種マージ済フォークの`develop`相当のコミットに`vmimi-relay-timeline/forks/<fork-name>`ブランチを生やす
2. `git merge anatawa12/vmimi-relay-timeline/generic`をする
3. (if needed) コンフリクト解消
4. git push
5. PR作成