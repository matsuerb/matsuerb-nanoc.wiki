# Matsue.rb定例会R07.09 あしあと

* Matsue.rb定例会に参加したみなさんの活動内容をこちらにお書きください。
* 内容はインターネットで公開されますので公開しても良い情報だけにしましょう。公開先は以下です。
    * https://www.facebook.com/groups/matsuerb
* リモートで参加した人も遠慮なくこちらにお書きください。

テンプレート
コピペして使ってください。

名前 (ニックネームでもOK)

* ひとこと自己紹介
* 今日やりたいこと or やったこと その1
    * なにかわかったこと
    * 疑問点
    * 随時追記する
* 今日やりたいこと or やったこと その2
    * ...

## 佐田明弘

* 松江Ruby会議12の公式サイトの準備
* Neovim のプラグインの設定をする作業

## たかおさん

* @takaokouji
* 現地参加です。
* 今日は、CoderDojoしまね 松江会場を同時に行いますので、主にそちらにいます。

## いしかわ

* https://github.com/ishikawa999

* やること
  * Kaigi on Railsのスケジュールを見て、どのセッション見るか決めたり予習とかする
  * 時間が余ったらRedmineのissueみる

## さかぐち

* [@hamajyotan](https://github.com/hamajyotan)
* ちょっとだけ暑さが収まった気がしましたがまだ暑いですね
* やること
  * Rails World 2025 のキーノートとか色々みてみる。

## かんやま

* [@skeleton1998](https://github.com/skeleton1998)

* やること
  * RubyXLで確認したbefore_write_xmlに関する動作の確認
    * 先頭行でセルが存在しない列はその列全体が存在しない列としてみなされ、範囲外になってしまい、読み込めなくなる問題
  * MicrosoftExcel2021以降に追加された実行結果がスピルとなる関数に与えるワークシート操作に関する調査
    * RubyXLでの現象調査
      * XMLでcellのパラメータにcm, vmを含むセルを変更時に、metadataを正しく制御できてないようで、ワークシートを開いた際に破損したデータとして認識される。

## 西田雄也

- [@nishidayuya](https://github.com/nishidayuya)
- やったこと
    - rabbit.gemを見てました．
        - https://github.com/rabbit-shocker/rabbit/issues/178 を参考にirbで音を鳴らしてみた．
        - [過去の発表資料](https://github.com/nishidayuya/rabbit-slide-nishidayuya-2025-04-18-tokium_mybest_drinkup_at_rubykaigi2025-play_sound_on_rabbit/blob/v2025.4.18.0/dj.rb#L42-L43) でも使ってみようとした．
        - rabbit.gemにgtk4.gemを使わせるには [環境変数RABBIT_GTKを設定する](https://github.com/rabbit-shocker/rabbit/blob/4.0.1/lib/rabbit/gtk.rb#L17-L22) ことがわかった．
