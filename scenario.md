# PicoRuby.wasmと<br>Funicularで<br>cfp-review-appをつくった話 {counter=hide}

@makicamel

<slot/>

2026.11.29. TokyuRuby会議17

# 自己紹介

- @makicamel / 川原万季
- Ruby💎とビール🍻とお酒が好き
- PicoPicoRubyやってます
- PicoRubyKaigiやりました

<img src="images/makicamel.png" x="80%" y="30%" height="15%" />

# PicoRubyKaigi Adventure Board Hackathon

- Adventure Boardのハッカソンやります
- 12/13(日) 14:00 〜 18:00
- @Fingate KAYABA イベントスペース
<img src="images/board.jpg" x="68%" y="30%" relative_height="54%" />
<font size=2>https://picopicoruby.connpass.com/event/414305/</font>

# PicoRubyKaigi 2026 Assemble

- ご参加ありがとうございました

<img src="images/site.png" x="center" y="38%" relative_height="54%" />
<at x="4.8%" y="96.5%"><font color="EC5C63" size="1">https://picorubykaigi.org</font></at>

# PicoRubyKaigi 2026 Assemble 運営

- 運営もたのしかった
- ほぼ初実行委員(*1)かつ実行委員長
  - 実行委員のみんなにはご負担をおかけしました
  - やりたいことだいたい全部やらせてもらった

<at x="4.8%" y="96.5%"><size=1>*1 正確にはPicoRuby Overflow会議が初</size></at>

# PicoRubyKaigi 2026 Assemble 運営

- "場"をつくるということ
  - TokyuRuby会議17という場もそうですね
- みんながたのしそうにしているだけでたのしい

# PicoRubyKaigi 2026 Assemble 運営

- 大変なこともある
  - 予算、会計
  - スポンサー集め（集まるか不安。マジ不安。営業）
  - 会場探し（候補探し、スペック比較、金額検討、下見、契約）
  - 懇親会会場探し（本編会場からの距離、値段、雰囲気、立食、2次会以降のお店見当）
  - 会場設計（ショーケースの電源や広さ、搬入出、スポンサーブース、展示の場所）
  - 広報（参加状況に対応した発信、ネタづくり、ブログ執筆、コンテンツづくり）
  - 各種個別対応、各種調整
- などなど

# PicoRubyKaigi 2026 Assemble 運営

- 大変なこと
  - プロポーザル選考
  - <wait />個人的には1番たのしい
  - 送ってくれたみんな本当にありがとうございます

# プロポーザル

- 多くの地域Ruby会議はGoogleフォームで募集する
  - PicoRubyKaigi 2026 Assembleも同様
- 手軽にフォームを設置できる
- スプレッドシートに収集されてべんり

# プロポーザル

<img src="images/proposal-example.png" x="center" y="28%" relative_height="64%" />

# プロポーザル読みのIFがたいへん

- スプレッドシートのプロポーザルは読みづらい
- ひとによってプロポーザルの長さはまちまち
  - 長いと画面に入りきらない（* 長さに善し悪しはありません）
- 表計算ソフトは長文を読むために作られていない

# プロポーザル読み

地域Ruby会議オーガナイザーズ4名に聞いてみました

- 「読みにくいよねー。長さとかバラバラだしねー」
- 「◯◯件くらいなんで、気合いで読みました！」
- 「AIにhtmlに変換してもらいました」
- 「今こそ秘伝のスプシ芸を見せる時がきましたか」

みんなたいへんそう
がんばりたくない

# プロポーザル読み

- RubyKaigiは？
<wait />
<img src="images/cfp-app.png" x="center" y="36%" relative_height="54%" />

<at x="4.8%" y="96.5%"><font color="EC5C63" size="1">https://cfp.rubykaigi.org/events/2026LT</font></at>


# プロポーザル読み

- cfp-app
  - https://github.com/ruby-no-kai/cfp-app
  - https://github.com/rubycentral/cfp-app
- プロポーザル受付、採点、採択、メール送信などを扱う<br>Railsアプリ

# プロポーザル読み

- cfp-app
  - https://github.com/ruby-no-kai/cfp-app
  - https://github.com/rubycentral/cfp-app
- プロポーザル受付、選考、採択、メール送信などを扱う<br>**Railsアプリ**
- サーバが必要

# プロポーザル読み

- サーバ立てるのめんどくさい
  - サーバ選定
  - サーバ管理
  - 金

<img src="images/bubble.png" x="60%" y="47%" height="34%" />
<at x="64.5%" y="56%"><font size=2>Googleスプレッドシートにある<br>数十件のプロポーザルを<br>採点したいだけなのに</font></at>
<img src="images/makicamel.png" x="88%" y="76%" height="15%" />

# プロポーザル読み

<img src="images/makicamel.png" x="88%" y="76%" height="15%" />

# プロポーザル読み

<img src="images/bubble.png" x="60%" y="47%" height="34%" />
<at x="64.5%" y="56%"><font size=2>Googleスプレッドシートの<br>データを表示する<br>静的アプリがあればいいのでは</font></at>
<img src="images/makicamel.png" x="88%" y="76%" height="15%" />

# プロポーザル読み

<img src="images/bubble.png" x="60%" y="47%" height="34%" />
<at x="64.5%" y="60%"><font size=2>PicoRuby.wasmでいいのでは</font></at>
<img src="images/makicamel.png" x="88%" y="76%" height="15%" />

# ということで

# つくった

<img src="images/cfp-review-app.png" x="center" y="26%" relative_height="64%" />
<at x="4.8%" y="96.5%"><font color="EC5C63" size="1">https://github.com/picorubykaigi/cfp-review-app</font></at>

# cfp-review-app

- フロント: Funicular (PicoRuby.wasm)
  - GitHub Pagesで公開
- データソース: Google スプレッドシート
  - サインインしたGoogleアカウントの権限でSheets APIを呼ぶ
  - アクセスできる人はスプレッドシートの共有設定で決まる
- 機能・見た目はcfp-app準拠
  - 応募受付・メール送信とかタイムテーブル決めとかはできない

# cfp-review-app

- デモ

# cfp-review-app

- Googleスプレッドシート1ファイルをDBとして扱う
- ひとつのタブをtableとして扱う

# cfp-review-app

<img src="images/class-diagram.png" x="center" y="26%" relative_height="60%" />

# cfp-review-app

<img src="images/class-diagram.png" x="center" y="26%" relative_height="60%" />
<rect x="40.2%" y="26.7%" width="18.2%" height="17.2%" rx="0.5" fill="none" stroke="#EC5C63" stroke-width="0.8"/>
<at x="42%" y="15%"><font color="EC5C63" size=2>認証<br>・アクセストークンの保持<br>・Authorizationヘッダの設定</font></at>

# cfp-review-app

<img src="images/class-diagram.png" x="center" y="26%" relative_height="60%" />
<rect x="37.3%" y="48%" width="24%" height="17.5%" rx="0.5" fill="none" stroke="#EC5C63" stroke-width="0.8"/>
<at x="62.5%" y="50%"><font color="EC5C63" size=2>Sheets APIクライアント<br>・リクエスト組み立て<br>・レスポンス変換</font></at>

# cfp-review-app

<img src="images/class-diagram.png" x="center" y="26%" relative_height="60%" />
<rect x="15.0%" y="71.4%" width="70.2%" height="15.5%" rx="0.5" fill="none" stroke="#EC5C63" stroke-width="0.8"/>
<at x="15%" y="57.5%"><font color="EC5C63" size=2>テーブル<br>・読む範囲の指定<br>・行からオブジェクトへ変換</font></at>

# パフォーマンス

- userinfo + 4タブを直列で読むと約3秒
<img src="images/bench1.png" x="center" y="50%" relative_height="40%" />

# パフォーマンス

- values:batchGet APIを使うと1秒弱
  - userinfo+values:batchGetの2リクエスト
  - 複数タブをバッチで読み込む
  - Rate Limit対策にもなる
<img src="images/bench2.png" x="center" y="50%" relative_height="40%" />

# パフォーマンス

- 500ms前後/読み込み が限界っぽい
  - ほぼレスポンス待ち
- それ以上はプリロードするとか？
- 情報の新しさと体感速度の<br>トレードオフになりそう
- cfp-review-appでは困っていない
<img src="images/bench3.png" x="60%" y="30%" relative_height="40%" />

# どうだった？

- べんり！最高！
- 読むだけじゃなく<br>「採点」「タグづけ」「採択」などもできる
  - 細やかなハンドリングもできる
    - 自分のプロポーザルには点を入れられないとか
    - 採点するまで他のひとの採点が見られないとか
- 採択/不採択メールの下書きもつくれる
- というか<br>ふつうのRailsアプリの<br>ふつうのCRUDでできることは実装できる

<img src="images/example-proposal.png" x="70%" y="20%" relative_height="160%" />
<at x="70%" y="10%"><font size=2>長いプロポーザルも<br>よみやすくなった</font></at>

# まとめ

# まとめ

- めんどうくさくないプロポーザルレビューアプリをつくった
  - 他の地域Ruby会議でも使ってもらえるようにしたい
  - もちろん自分たちでつくるのもいいと思います
    - AI時代だし
- Funicular(PicoRuby.wasm)+Googleスプレッドシートで<br>CRUDアプリつくれる
  - ちょっとしたアプリにこの構成めちゃくちゃべんり
- 怠惰していこう
