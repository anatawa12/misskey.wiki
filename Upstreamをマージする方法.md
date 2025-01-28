1. `vmimi-relay-timeline/generic` をベースに `vmimi-relay-timeline/merge-$VERSION`ブランチを生やす
   ```
   git switch -c --no-track vmimi-relay-timeline/merge-2025.1.0 anatawa12/vmimi-relay-timeline/generic
   ```
2. upstream tagをマージ
4. PRを作成
5. CIが通ったのを確認して通常 merge
6. `vmimi-relay-timeline/merge-generic` を `/generic` をベースに作る
7. `vmimi-relay-timeline/releases`をマージ この時点ではバージョン名はupstremにする
8. PR作成 to `vmimi-relay-timeline/releases` & merge
2. `package.json` `misskey-js/package.json` を更新する
3. `CHANGELOG-VRTL.md` にバージョンマーカーを追記する
4. commit `Release 2024.7.0-vrtl.1`
5. CIが通ったのを確認してsquish merge
6. `v2024.X.X-vrtl.X` の形式で tag を作成する
7. 必要に応じて各種フォークにも投げる

```
VERSION=XXXX.X.X
git fetch --all
git branch vmimi-relay-timeline/merge-$VERSION anatawa12/vmimi-relay-timeline/generic
git switch vmimi-relay-timeline/merge-$VERSION
git merge $VERSION
# might be conflict
git push -u anatawa12 vmimi-relay-timeline/merge-$VERSION
echo "PR Link: https://github.com/anatawa12/misskey/compare/vmimi-relay-timeline/generic...anatawa12:misskey:vmimi-relay-timeline/merge-${VERSION}?expand=1&title=Merge%20${VERSION}"
# manual PR process here
git fetch --all
git branch -f vmimi-relay-timeline/merge-generic anatawa12/vmimi-relay-timeline/generic
git switch vmimi-relay-timeline/merge-generic
git merge anatawa12/vmimi-relay-timeline/releases
# expecting conflict
git push -u anatawa12 vmimi-relay-timeline/merge-generic
echo "PR Link: https://github.com/anatawa12/misskey/compare/vmimi-relay-timeline/releases...anatawa12:misskey:vmimi-relay-timeline/merge-generic?expand=1&title=Merge%20${VERSION}%20(releases)"
```

リリースや各フォークに投げる