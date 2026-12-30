# uBlacklist-SERPINFO-for-Booth  
https://booth.pm/ でuBlacklistが機能するようにするためのSERPINFO。  
ほぼ自分用なので無保証、サポートなしだよ。  
Boothやpixivの公式とは一切関係ない非公式のものだよ。  

----
## AI使用の範囲とか  
コーディングにはMuseを使用。  
動作チェック等に関しては人間の手で確認。  
  
  
## 使い方  
- 1: ブラウザ拡張機能[uBlackList](https://github.com/iorate/ublacklist/)を導入する。  

- 2: 下記どちらかの手順で導入。  
  - 2-a: **購読リンクから追加**  
[( ˘ω˘ )](https://ublacklist.github.io/serpinfo/subscribe?url=https%3A%2F%2Fraw.githubusercontent.com%2FExusia-01%2FuBlacklist-SERPINFO-for-Booth%2Fmain%2Fbooth_SERPINFO.yml)←このリンクを押して購読

  - 2-b: **手動追加**  
uBlackListの設定画面を開いて「その他の検索エンジン」の項目を開き「追加」ボタンを押し下記URLを入力。  
```
https://github.com/Exusia-01/uBlacklist-SERPINFO-for-Booth/raw/refs/heads/main/booth_SERPINFO.yml
```
  
SERPINFO設定を同期機能で別ブラウザから設定引っ張ってきた場合「その他の検索エンジン」内で「アクセス許可を更新する」を押しておくこと。  
何か動いてないってときはアクセス許可が与えられてるか確認を忘れずに。

----

SERPINFO Docs： https://ublacklist.github.io/ja/docs/serpinfo

----
# 雑記  
## ブロックリスト追加とか
サムネ右上あたりにブロックボタンが追加される、例外としてBetterBoothがカバーしてないページではショップ名右側にボタンが追加される。  
uBlacklistの設定で **「サイト全体をブロックするルールを追加する」** の設定をOFFにしてないとブロックボタン押した時``*://*.booth.pm/*``が指定された状態のブロックルール追加画面が出るんで、**そのまま追加すると全部消し飛ぶので気をつけてね。**  
ショップ単位ブロックなら `` *://<ショップドメイン>.booth.pm/* `` をブロックリストに追加すればそこが出してる商品もまとめて消える。  
特定の商品を個別にブロックするなら `` *://*.booth.pm/*/items/<商品ID> `` とすれば個別ブロック可能。    


## BetterBoothとの比較    
あっちじゃカバーしきれてない各種おすすめ欄とかトピックページとか注目のリンク以下の奴とかにも対応してる。  
あとブロックリストのリポジトリ立ててやれば共有ブロックリストが作れる。

## 仕様とか
- 「フォローしているショップの新着」は誤操作防止でブロックボタンを非表示にしてある。ブロック処理の介入はされているので、フォローしてるショップだけど特定商品のブロックはやってるよってケースでも問題なく使えるよ。  
- BetterBoothとの干渉を防ぐ為にあっち側がブロックボタン生やす介入してる所は被らないように作ってる、そのせいでページによってブロックボタンの挿入位置に統一性が無くなってしまった。
----
# オヌヌメリスト
まだリスト作成者いないかも  
誰かいい感じのリスト作ってたらリンク貼る。

----
# [License](https://github.com/Exusia-01/uBlacklist-SERPINFO-for-Booth/blob/main/LICENSE.txt)  
MIT No Attribution License (MIT-0)  
https://opensource.org/license/mit-0
