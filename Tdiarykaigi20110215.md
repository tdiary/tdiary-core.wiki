# tDiary開発者会議20110215

(どんどん更新してください)

## 話したことと决めたこと
(アジェンダのコピペなので、改変希望)

### 開発方針系:
* tdiary-core/masterにマージされてしまったtestableの経緯と現状についての申し開き
* テストしやすくするための作戦を進めていく途中で悩んでいることを聞いてください
* 「セクションごとのPerma Linkは必要か?」議論
  * セクションごとに表示すると、ツッコミが日別であることと矛盾する（はてなダイアリーの例は避けたい）
  * 日記のオーナーがどう思うかだけでなく、読者がどう思うかまで含めて仕様を考えていきたい
  * セクションアンカーを使わずにURL（のパス部分）だけPermalinkを実現するのはどうか

###開発系
* tdiary.rb はそろそろ分割したいなあ
  * テストしやすく〜(ryの部分で出てくるかも。
* ほとんどのコードを ruby 1.9 ベースに移行して1.8で動かす時にのみcompatible.rb を使うようにしたい
  * 何か問題あったっけ?
* Rack環境での複数日記運用手法(←おれが知りたい)
  * kakutani.com は複数日記が動いているらしい

###プロジェクト運営系:
* tDiary.orgのホスティング移行と管理チーム結成
* (↑に関連して)セキュリティ・チーム結成
* tDiary-users の管理者募集
* debian のパッケージメンテナンスについて
  * github に持って行ったけどパッケージ更新の頻度とかどうする
  * gem を同梱するときの注意点的なもの
* githubのissuesをお試しで使ってみるぞ!

## 関連リソース

### アジェンダ(tdiary-devel)
<http://sourceforge.net/mailarchive/message.php?msg_id=27049778>

### "testable tDiaryの作業経緯と現状、今後の展望についてのご相談" by kakutani
<http://www.slideshare.net/kakutani/tdiarykaigi-20110215>

### togetter のtweet
<http://togetter.com/li/101442>
