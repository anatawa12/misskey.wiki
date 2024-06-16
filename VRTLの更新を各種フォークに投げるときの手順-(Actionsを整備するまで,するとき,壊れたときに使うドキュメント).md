## ふつうにmergeするフォークの場合

対象サーバー

- [にりらみすきー部](https://misskey.niri.la/) ([source](https://github.com/niri-la/misskey.niri.la/)) (nirila, with changelog) (VRTL本家)
- [ぶいちゃ.social](https://buicha.social/) ([source](https://github.com/i544c-me/buicha-social-misskey)) (buiso, no changelog)
- [Resonite.love](https://misskey.resonite.love/) ([source](https://github.com/resonite-love/misskey)) (resonite, no changelog, branch:r[esonite-master](https://github.com/resonite-love/misskey/tree/resonite-master))

1. 各種マージ済フォークの`develop`相当のコミットに`vmimi-relay-timeline/forks/<fork-name>`ブランチを生やす
2. `git merge anatawa12/vmimi-relay-timeline/generic`をする
3. (if needed) コンフリクト解消
3. (if needed) changelogの内容を転記
   この際、`fix`は`Fix`、`chore`/`feat`は`Enhance`で行う。なお順番は`Enhance`がさき`Fix`があと
4. git push
5. PR作成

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

## PRのテンプレート

title: Upgrade vmimi relay timeline to 2024.X.X-vrtl.X

What

```
Vmimi Relay Timelineを更新します

主な変更点は`CHANGELOG-VRTL.md`を参照してください。
```
