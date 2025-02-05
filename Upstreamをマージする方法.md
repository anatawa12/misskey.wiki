下にスクリプトがあります

1. `vmimi-relay-timeline/releases` をベースに `vmimi-relay-timeline/merge-$VERSION`ブランチを生やす
2. upstream tagをマージ。バージョン番号はupstreamに追従
4. PRを作成
5. CIが通ったのを確認して通常 merge
1. `vmimi-relay-timeline/releases`ベースに`release-$VERSION` ブランチ作成
2. `package.json` `misskey-js/package.json` を更新する
3. `CHANGELOG-VRTL.md` にバージョンマーカーを追記する
4. commit `Release 2024.7.0-vrtl.1`
5. CIが通ったのを確認してsquish merge
6. `v2024.X.X-vrtl.X` の形式で tag を作成する
7. 必要に応じて各種フォークにも投げる

update-vrtl.sh としてあると思う

```bash
#!/bin/bash
VERSION=2025.2.0

VRTL_VERSION="$VERSION-vrtl.1"

git fetch anatawa12
git fetch anatawa12
git switch --no-track -c vmimi-relay-timeline/merge-$VERSION anatawa12/vmimi-relay-timeline/releases
git merge $VERSION

while [ -f '.git/MERGE_HEAD' ]; do
  printf 'it looks there is merge conflict. please resolve conflict and commit merge with `git merge --continue`, and then input enter'
  read -r ignored
done

git push -u anatawa12 vmimi-relay-timeline/merge-$VERSION
echo "PR Link: https://github.com/anatawa12/misskey/compare/vmimi-relay-timeline/releases...anatawa12:misskey:vmimi-relay-timeline/merge-${VERSION}?expand=1&title=Merge%20${VERSION}"

BEFORE_PR_HASH="$(git rev-parse anatawa12/vmimi-relay-timeline/releases)"

while [ "$BEFORE_PR_HASH" = "$(git rev-parse anatawa12/vmimi-relay-timeline/releases)" ]; do
  printf 'Manually Process PR Now and enter to continue'
  printf "You have to MERGE the PR instead of SQUISH."
  read -r ignored
  git fetch anatawa12
done

git switch --no-track -c release-$VRTL_VERSION anatawa12/vmimi-relay-timeline/releases

# update version names
sed -i.bak "s/\"$VERSION\"/\"$VRTL_VERSION\"/" package.json
sed -i.bak "s/\"$VERSION\"/\"$VRTL_VERSION\"/" packages/misskey-js/package.json

rm package.json.bak
rm packages/misskey-js/package.json.bak

# update CHANGELOG-VRTL.md
sed -i.bak "/VV Please add changelog here VV/a\\
\\
--- $VRTL_VERSION released at this time ---\\
" CHANGELOG-VRTL.md

rm CHANGELOG-VRTL.md.bak

git add package.json packages/misskey-js/package.json CHANGELOG-VRTL.md

# confirm changes
printf 'Check the contents of the Changes'
read -r ignored

# commit and push
git commit -m "Release $VRTL_VERSION"
git push -u anatawa12 HEAD

echo "PR Link: https://github.com/anatawa12/misskey/compare/vmimi-relay-timeline/releases...anatawa12:misskey:release-$VRTL_VERSION?expand=1&title=Release%20${VRTL_VERSION}"

BEFORE_PR_HASH="$(git rev-parse anatawa12/vmimi-relay-timeline/releases)"

while [ "$BEFORE_PR_HASH" = "$(git rev-parse anatawa12/vmimi-relay-timeline/releases)" ]; do
  printf 'Process Manual Release PR Now and enter to continue\n'
  printf "You have to SQUISH the PR instead of MERGE."
  read -r ignored
  git fetch anatawa12
done

git tag "v$VRTL_VERSION" anatawa12/vmimi-relay-timeline/releases
git push anatawa12 "v$VRTL_VERSION"

printf "Release %s is done\n" "$VRTL_VERSION"
```

リリースや各フォークに投げる