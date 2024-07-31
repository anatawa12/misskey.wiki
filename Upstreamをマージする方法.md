1. `vmimi-relay-timeline/generic` をベースに `vmimi-relay-timeline/merge-XXXX.X.X`ブランチを生やす
2. upstreamをマージ
4. PRを作成
5. CIが通ったのを確認して通常 merge
6. `vmimi-relay-timeline/merge-generic` を `/generic` をベースに作る
7. `vmimi-relay-timeline/releases`をマージ
8. PR作成 to `vmimi-relay-timeline/releases`
5. CIが通ったのを確認して通常 merge

リリースや各フォークに投げる