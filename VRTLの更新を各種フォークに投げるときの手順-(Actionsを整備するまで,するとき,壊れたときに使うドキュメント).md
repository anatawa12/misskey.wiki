## ふつうにmergeするフォークの場合

対象サーバー

- [にりらみすきー部](https://misskey.niri.la/) ([source](https://github.com/niri-la/misskey.niri.la/)) (nirila, with changelog) (VRTL本家)
- [ぶいちゃ.social](https://buicha.social/) ([source](https://github.com/i544c-me/buicha-social-misskey)) (buiso, no changelog)
- [Resonite.love](https://misskey.resonite.love/) ([source](https://github.com/resonite-love/misskey/tree/resonite-master)) (resonite, no changelog)
- [めうる.み](https://mewl.me/) ([source](https://github.com/m-hayabusa/misskey/tree/mewlme_v13)) (mewlme, no changelog)
- [バーチャルケモミミ！](https://virtualkemomimi.net/) (めうる.みと共通)

1. 各種マージ済フォークの`develop`相当のコミットに`vmimi-relay-timeline/forks/<fork-name>`ブランチを生やす
   もし前のリリースがマージされてなかったらそれを流用するとコンフリクトが減ってお得
2. `git merge anatawa12/vmimi-relay-timeline/releases`をする
3. (if needed) コンフリクト解消。バージョン名はupstreamに。
3. (if needed) changelogの内容を転記
   この際、`fix`は`Fix`、`chore`/`feat`は`Enhance`で行う。なお順番は`Enhance`がさき`Fix`があと
4. git push
5. PR作成

push-to-vrtl.shってファイルでローカルにもあるはず

```sh
#!/bin/bash

VERSION=v2025.1.0-vrtl.2
REMOTE=m-hayabusa

case "$REMOTE" in
	niri-la)
		REMOTE_DEV=develop
		;;
	buiso)
		REMOTREMOTE_DEVE_DEV=custom
		;;
	resonite)
		REMOTE_DEV=resonite-master
		;;
	m-hayabusa)
		REMOTE_DEV=mewlme_v13
		;;
	*)
		echo "Unknown remote: $REMOTE"
		exit 1
		;;
esac

REMOTE_REPO="$(git remote get-url "$REMOTE")"
REMOTE_REPO="${REMOTE_REPO%.git}"

MERGE_BRANCH="vmimi-relay-timeline/forks/${REMOTE}"

git fetch --all


git branch -D "$MERGE_BRANCH" || true

if [ -f "$(git rev-parse --git-dir)/refs/remotes/anatawa12/$MERGE_BRANCH" ]; then
  echo "There is remote branch. reusing that"
  git switch -c "$MERGE_BRANCH" "anatawa12/$MERGE_BRANCH"
else
  echo "There is no remote branch. creating from $REMOTE/$REMOTE_DEV"
  git switch -c --no-track "$MERGE_BRANCH" "$REMOTE/$REMOTE_DEV"
fi

git merge "$VERSION"

sleep 1

while [ -f '.git/MERGE_HEAD' ]; do
  printf 'it looks there is merge conflict. please resolve conflict and commit merge with `git merge --continue`, and then input enter'
  read -r ignored
done

git push --force -u anatawa12 HEAD

echo ""
echo "Open following link to continue on github"
echo "templete for PR message:"
echo "Vmimi Relay Timelineを更新します"
echo ""
echo '主な変更点は`CHANGELOG-VRTL.md`を参照してください。'
echo ""
echo "${REMOTE_REPO}/compare/${REMOTE_DEV}...anatawa12:misskey:${MERGE_BRANCH}?expand=1&title=Merge%20${VERSION}"
```

<!--
## Squish Mergeするフォークの場合

対象サーバー

- [めうる.み](https://mewl.me/) ([source](https://github.com/m-hayabusa/misskey/tree/mewlme_v13)) (mewlme, no changelog)
- [バーチャルケモミミ！](https://virtualkemomimi.net/) (めうる.みと共通)

1. 前回のsquishマージコミットに`vmimi-relay-timeline/forks/<fork-name>`ブランチを生やす
2. 前回のマージするときの`anatawa12/vmimi-relay-timeline/generic` ブランチのコミットを `git merge -s ours <hash>` する。(常にHEADを使うためours)
3. `git merge` でフォークのブランチをマージする
2. `git merge anatawa12/vmimi-relay-timeline/generic`をする
3. (if needed) コンフリクト解消
4. git push
5. PR作成
-->

## PRのテンプレート

title: Upgrade vmimi relay timeline to 2024.X.X-vrtl.X

What

```
Vmimi Relay Timelineを更新します

主な変更点は`CHANGELOG-VRTL.md`を参照してください。
```
