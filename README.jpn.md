<div align="center">

# R.U.S.E. 2.0

**[RUSE Studio と RUSE Launcher のライセンス](LICENSE)**

**戦場を作り、そこで戦おう。**

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.ger.md) · [Italiano](README.ita.md) · [Español](README.spa.md) · [Polski](README.pol.md) · [Русский](README.ru.md) · [Čeština](README.cz.md) · **日本語** · [简体中文](README.sc.md) · [فارسی](README.fa.md)

<img src="docs/images/ruse-2-0-brand.png" alt="R.U.S.E. 2.0：川、橋、道路、部隊マーカーのある詳細な戦略マップ" width="640">

<a href="https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/download/launcher-v1.0.2.4/RUSE-Launcher-Setup-1.0.2.4.exe"><img src=".github/page/download-launcher.svg" height="36" alt="RUSE Launcher をダウンロード"></a>
&nbsp;&nbsp;
<a href="https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/download/studio-v1.0.2.5/RUSE-Studio-Setup-1.0.2.5.exe"><img src=".github/page/download-studio.svg" height="36" alt="RUSE Studio をダウンロード"></a>
&nbsp;&nbsp;
<a href="https://www.patreon.com/SneadTristen6"><img src=".github/page/patreon.svg" height="36" alt="Patreon で支援する"></a>

<sub>Windows。Steam 版の R.U.S.E. が必要です。モッドは別のコピーに入り、Steam のインストールには入りません。</sub>

</div>

> R.U.S.E. は Eugen Systems が開発・発売したゲームです。R.U.S.E. 2.0 は無料のファンプロジェクトです。Eugen Systems
> が作ったもの、承認したもの、サポートしているものではなく、Valve とも関係ありません。R.U.S.E. をご自身で持っている必要があります。

> [!TIP]
> **インストールして遊ぶ（5分）：**
> 1. [Launcher のリリース](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/download/launcher-v1.0.2.4/RUSE-Launcher-Setup-1.0.2.4.exe)を開き、最新のもの
>    （**Latest** の印）を選び、**Assets** の `RUSE-Launcher-Setup-<version>.exe` をクリックします。
> 2. 実行します。Windows が「Windows によって PC が保護されました」と表示したら、**詳細情報**、次に**実行**を押します。
> 3. **RUSE Launcher** を開きます。Steam から R.U.S.E. を自動で見つけます。
> 4. 遊び方を選びます。**Vanilla** は手を加えていないゲーム、**R.U.S.E. 2.0** は征服モード入りのゲーム、または自分の
>    モッドセットです（**すべての MOD** で使いたいMODにチェックを入れ、**MODセットに追加** を押します）。
> 5. **プレイ**を押します。
>
> 各手順と、うまくいかないときの対処：**[インストールとプレイ](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/wiki/インストールとプレイ)**。
> モッドを作るなら、同じように [Studio のリリース](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/download/studio-v1.0.2.5/RUSE-Studio-Setup-1.0.2.5.exe)
> から **RUSE Studio** を入手してください。

## R.U.S.E. 2.0 とは

**R.U.S.E. 2.0 は、R.U.S.E.（2010年）のための、ファンが作った無料のモッドプラットフォームです。** R.U.S.E. は Eugen Systems の第二次世界大戦のリアルタイムストラテジーで、前線全体を作戦テーブルで見渡し、力と同じくらい欺瞞で勝つゲームです。新しいマップ、新しい部隊、新しい戦争モード、ボタンひとつのモッドプレイを、2つの無料アプリで加えます：

- **RUSE Launcher（プレイヤー向け）。** 遊び方かモッドセットを選んで**プレイ**を押すだけです。
- **RUSE Studio（モッド制作者向け）。** どの部隊でも変更し、独自の 3D モデルで新しい部隊を作り、白紙からマップを
  作るかゲームのマップを作り変え、**ゲームでテスト**を押します。

2つのアプリはどちらも**バージョン 1.0**（Launcher 1.0.2.4、Studio 1.0.2.5）です。まだ私たちの本格的な正式版ではありません。1.0 の多くは裏側の作業で、
ここから先を積み上げる土台です。

**RUSE Depot、私たち独自のモッドマネージャー。** モッドを入れたコピーはすべて、両アプリのモッドの仕組みである
RUSE Depot が作ります。モッドファイルの拡張子は `.rdepot` です。古い `.rmod` モッドも引き続き使えます。追加したときに
Launcher が作り直し、あなた自身のファイルは決して変更しません。マネージャーにできない変更がモッドにあると、
**プレイ**は止まり、そのモッドと変更を分かりやすい言葉で示し、**このモッドなしでプレイ**を提案します。

**Launcher の2つの遊び方。** **Vanilla** は手を加えていないゲームで、私たちのものは何も入っていません。
**R.U.S.E. 2.0** は私たちの公式バニラで、征服モードと私たち独自のスタート画面が入ったゲームです。自分のモッドセットで
スタート画面が出るのは、設定（右上の歯車）でオンにしたときだけです。

**征服モード（アルファ）。** R.U.S.E. 2.0 の新しい戦争モードです。3つのゾーンのうち敵より多くを押さえて、敵のチケットを
減らします。部隊を失うたびにもチケットが減ります。1945年の部隊、開始資金 300 ドル。今のところマップはひとつ、
バトル > Face-to-Face の1対1で、全員が同じビルドならマルチプレイでも遊べます。アルファ版です。コンピューター相手の
動きはまだ作業中で、試合によっては問題になることがあります（たとえば Blitzkrieg はすぐにゾーンへ向かいます）。

**フェアプレイを標準装備。** 私たちのチート対策 RUSE Guard：チートやテスト用ツールで作ったゲームは、同じビルドのプレイヤーとしかマルチプレイや協力プレイができません。プレイヤーは **マルチプレイ確認** を見比べて、同じゲームかどうかを確かめられます。

**あなたのゲームのコピー。** アプリは、あなたが持っている R.U.S.E. のコピーでしか動かず、PC 上にモッド用の別のコピーを作ります。ゲームのデータが変更されることもありますが、それはあなたのゲームのコピー、つまりそのモッド用コピーの中でのことです。モッドはそのデータを、一部はスクリプトも変更します。私たちのアプリは RUSE Guard のスクリプトといくつかの小さな保護を加え、R.U.S.E. 2.0 と一部のモッドセットでは、そのコピーのプログラムファイルに小さなパッチも必要です。Steam のインストールはそのままです。Launcher か Studio にクリーンなバックアップからの復元を頼んだときだけ戻されます。

**無料、11言語**（ゲームの10言語とペルシア語）。アプリには独自のライセンスがあります。アプリを使い、アプリで
モッドを作って共有できますが、アプリそのものは私たちのものです（[ライセンス](#ライセンス)を参照）。

<table>
  <tr>
    <td width="33%" valign="top">
      <img src="docs/images/units-abrams-closeup.jpg" alt="ゲーム内の R.U.S.E.：RUSE Studio で取り込んだ M1 エイブラムス戦車の接写" width="260"><br>
      <sub><b>自分の戦車。</b> 別の 3D ソフトで作った M1 エイブラムスがゲームの中に。</sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/era-airfield-three-eras.jpg" alt="ゲーム内の R.U.S.E.：ひとつの飛行場に複葉機、爆撃機、現代のジェット機" width="260"><br>
      <sub><b>第一次大戦から現代まで。</b> 複葉機、爆撃機、ジェット機がひとつの飛行場に。</sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/guard-offline-message.jpg" alt="ゲーム内の R.U.S.E.：チートで作ったコピーに出た以前の RUSE Guard のメッセージ" width="260"><br>
      <sub><b>RUSE Guard。</b> 以前のメッセージ。今はチート入りのゲームは同じビルドのプレイヤーとしか遊べません。</sub>
    </td>
  </tr>
</table>

## 既知の問題

- 征服モードの試合のあと、ロビーの戦争モードが「undefined」と表示されることがあります。開始前に戦争モードを手で
  選んでください。選ばないと試合に部隊が出ません。
- 征服モードはアルファ版です。コンピューター相手の動きが試合によっては問題になることがあります。

## 開発を支援する

R.U.S.E. 2.0 は私の初めてのモッドプロジェクトで、空いた時間で作っています。無料で、これからも誰にとっても無料です。
私の作業を支援し、裏側の様子を追いたい方は、[私の Patreon](https://www.patreon.com/SneadTristen6) で一回限りの支援が
できます。任意です。慈善団体への寄付ではなく（税控除の対象外）、アプリ、ゲーム、モッド、いかなる権利も買うもの
ではありません。何も販売していません。

| オプション | 金額 | お礼 |
| --- | --- | --- |
| [Buy me a coffee](https://www.patreon.com/c/sneadtristen6/shop) | 5 ドル（一回） | プロジェクトを続ける助けになる小さなチップ。 |
| [Above & Beyond Supporter](https://www.patreon.com/SneadTristen6/posts/171328212) | 20 ドル（一回） | GitHub とモッドのクレジットの Above & Beyond Supporters 欄に、選んだ名前を掲載。 |
| [Monumental Supporter](https://www.patreon.com/SneadTristen6/posts/monumental-100-171328695) | 100 ドル（一回） | クレジットの Monumental Supporters 欄の最初に、選んだ名前を掲載。 |

クレジットは任意です。支払いのあと、公開する名前と掲載の許可を Patreon のメッセージで送るか、匿名のままにしてください。
Patreon のショップでの一回限りの支払いで、更新されることはなく、返金は Patreon の規則に従います。

## R.U.S.E. 2.0 でできること

### 部隊

- **どの部隊でも変更：** 価格、装甲、速度、武器などあらゆる数値を、元に戻す付きで変え、**ゲームでテスト**。
- **すべてのフラグと数値を説明**：分かりやすい言葉と単位（メートル、km/h、秒）で。ゲームを落とすと分かっている
  フラグは止め、直し方を示します。
- **新しい部隊：** どの部隊からでも作り、どの国の生産メニューにも入れられます。
- **あらゆる役割の航空機**、**偵察車両**、**地上、航空機、またはその両方を狙う武器**。
- **自分の 3D モデル：** Blender などの 3D ツールから取り込み、部隊の塗り替え、独自の制服、生産メニューのカード。
- **第一次大戦から現代までの 366 部隊：** 他の作者による無料モデルで、それぞれクレジット付き、実物大。
- **国、建物とその生産物**、独自の弾薬名とフラグの種類。

### マップ

- **新しいマップ**をバトルにゲームのマップと並べて。**何もない陸地か外洋**から始めます。
- **地形づくり：** 丘、クレーター、台地、スロープ、湖、干上がった川。部隊はその上を走り、戦います。
- **建物、小物、木：** ひとつずつ、格子状に、四角の中に、または道に沿って配置。そして**モデルを取り込む**。
- **Map Paint：** 色、マップ自身の地面、ゲームのテクスチャ、自分の画像で地面の絵を塗ります。
- **シナリオとミッション：** 開始地点、開始時の部隊、自分のミッション。Studio は、マップやミッションのスクリプトを
  私たち独自の読み取り機能で普通の文章として表示します。

### ゲームのルール

- **戦闘ルール：** 開始資金と収入、補給、計略カード、コンピュータープレイヤーのあらゆる値を説明付きで。
- **さらに 172 のゲームルール**を16グループで、そしてゲームデータの**あらゆる値とファイル**をモッドで変更。

### サウンドとアニメーション：RUSE Decoy

- **ゲームのあらゆる音**：再生、大きく・小さく、差し替え。新しい戦闘音楽。
- **アニメーション：** クリップの差し替え、速度変更、そして 3,205 の無料モーションのライブラリ（CMU データベースと 100STYLE、クレジット付き）。

### プレイヤー向け

- **ボタンひとつ：** 遊び方かモッドセットを選んで**プレイ**。Launcher がモッド用の別のコピーを作って起動します。
- **金色の R.U.S.E. 2.0：** R.U.S.E. 2.0 は私たちのスタート画面（戦場の場面）で始まります。自分のモッドセットでは、
  設定（右上の歯車）でオンにしたときだけ表示されます。Vanilla では決して表示されません。
- **コミュニティのモッド：** 私たちのリストのMODはすべて **すべての MOD** の1行で、チェックでMODセットに入れられます（それぞれ確認済み）、追加時に作り直される古い `.rmod`
  モッド、取り込んで共有できるロード順、トラブルシューター。
- **自動で更新**、11言語。

## ゲームの中で

<table>
  <tr>
    <td width="33%" valign="top">
      <img src="docs/images/era-airfield-group.jpg" alt="ゲーム内の R.U.S.E.：飛行場の生産リスト。Me 109 のグループに第一次大戦の戦闘機" width="260"><br>
      <sub><b>グループ分けされた生産リスト。</b></sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/terrain-ingame-hill.jpg" alt="ゲーム内の R.U.S.E.（Blitz）：Studio のブラシで盛った丘を部隊が登る" width="260"><br>
      <sub><b>自分で形づくる地形。</b></sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/blank-ocean-menu.jpg" alt="R.U.S.E. のマップ選択画面：外洋から始まる新しいマップ Blank Ocean" width="260"><br>
      <sub><b>新しいマップ</b>、メニュー画像付き。</sub>
    </td>
  </tr>
</table>

## 今後の予定

- **アルファの先の征服モード：** より強いコンピューター相手、より多くのマップとプレイヤー。
- **自分で描く町**：Studio がゲームの建物で埋めます。
- **実在の場所をマップに：** マップインポーター。ユタ・ビーチの一部を、ゲームで開くマップにすでに作れますが、
  浜辺、水、近くで見た地面はまだ正しくありません。中途半端なものを出すより、待つことにしています。
- **自動生成の山と、私たち独自の高解像度の地面テクスチャ。**

## プロジェクトについて

**名前について：** R.U.S.E. 2.0 は仮の名前です。プロジェクトを始めたときに R.U.S.E. の制作元 Eugen Systems にメールを送りましたが、
返事はありません。先方から求められれば、先方が了承する名前にします。名前の案や建設的な意見は[名前のディスカッション](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/discussions/18)へどうぞ。

**このページにあるもの。** 2つのアプリのダウンロード、11言語のこの紹介、
[マニュアル（wiki）](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/wiki)、モッド形式のガイド、利用規約と
プライバシー通知、クレジットと第三者に関する表示。アプリのコードは公開していません。

**所有しているコピーのみ。** R.U.S.E. 2.0 プロジェクトは、あなたが R.U.S.E. を所有している場合にのみ対応します。
ゲームは所有している Steam アカウントでしか起動せず、私たちのツールがそれを回避することはありません。Steam
エミュレーター、海賊版、所有せずに遊べるようにするものには一切対応しません。別の形で所有している（Steam 以前の
パッケージ版）か、アプリが間違えた場合は、アプリの画面にコードが出ます。Discord か GitHub でチケットを開けば、
ロック解除コードを送ります。

**手伝いたい方へ。** アプリはクローズドですが、手伝いは歓迎します。[Discord](https://discord.gg/h54t5baNsC) または
メール（sneadtristen6@gmail.com）で sneadtristen6 に連絡してください。アプリの作業の許可は書面で出します。
バグ報告やアイデアはいつでも歓迎です：[CONTRIBUTING.md](CONTRIBUTING.md)。

**Launcher**（プレイヤー向け、latest: 1.0.2.4） &middot; **Studio**（モッド制作者向け、latest: 1.0.2.5） &middot;
**[マニュアル（wiki）](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/wiki)** &middot;
**[Discord](https://discord.gg/h54t5baNsC)** &middot; **[行動規範](CODE_OF_CONDUCT.md)** &middot;
[docs/MOD_FORMAT.md](docs/MOD_FORMAT.md)

## 権利者の方へ

Eugen Systems の代理の方、またはこのプロジェクトが権利に関わると考える方は、件名「Rights holder」で
sneadtristen6@gmail.com までメールしてください。すべてのメッセージを読み、7日以内に返信します。あなたのものの
変更や削除を求められれば、そうします。

## クレジット

R.U.S.E. 2.0 は sneadtristen6 と Claude が、下の方々の助けと作業を得て作っています。

- **sneadtristen6 は R.U.S.E. 2.0 の発案者です。** アイデアは彼のもので、プロジェクトの方向を決め、出す前にすべての
  変更をゲームで遊んで確かめます。Anthropic の AI **Claude** は、彼のアイデアを計画にするのを手伝い、コードを書きます。
  2026年9月から一緒に、RUSE Depot、征服モード、3D モデルの取り込み、Map Paint、新しいマップ、マップエディター、
  部隊、RUSE Guard、所有コピーの確認、Bug Watch、11言語の2つのアプリを作ってきました。
- **DomesticNukes：** RUSE Guard は彼のアイデアで、名前も彼のものです。最も厳しいテストのかなりの部分、マップ
  エディターの土台、そして対応モッド一覧にあるコミュニティモッド 36 本は彼のものです。
- **他の時代の部隊のモデル作者たち**（CC0 または CC BY）。それぞれ Studio、モッドのクレジット、
  [時代部隊のリリース](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/tag/era-units)に名前があります。
- **(Anonyme) Oozaru：** 自分のキャンペーンで初期のアプリをテストし、バグを探してくれました。
- アプリを試し、スクリーンショットを送り、バグを報告してくれたすべての方にも感謝します。支援者の名前（まず
  Monumental Supporters、次に Above & Beyond Supporters）は、公開名を選んだときにここに加えます。

## 質問は？ どの AI にでも

ここにはすべて分かりやすい言葉で書いてあるので、どの AI アシスタント（ChatGPT、Claude、Gemini など）でも答えられます。
**[ai/START-HERE.md](ai/START-HERE.md)** かこのページへのリンクを渡してください。それでも困ったら
[Issue](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/issues) を開いてください。

## 法的事項

- R.U.S.E. は Eugen Systems が開発・発売したゲームです。R.U.S.E. 2.0 は無料のファンプロジェクトで、Eugen Systems が
  作ったもの、承認したもの、サポートしているものではなく、Ubisoft（2015年までのゲームの発売元）とも Valve とも関係
  ありません。Steam は Valve Corporation の商標です。
- 私たちのアプリにはゲームのファイルは含まれず、あなたが所有するコピーでのみ動きます。
- モッドを入れたコピー、特にチートやテスト用ツールで作ったコピーでのオンラインプレイは自己責任です。
- 利用規約とプライバシー：[PRIVACY.jpn.md](PRIVACY.jpn.md)。第三者の部品とそのライセンス：
  [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## ライセンス

RUSE Studio と RUSE Launcher は、独自のライセンス R.U.S.E. 2.0 Apps Licence（[LICENSE](LICENSE)、英語）のもとで無料で
使えます。copyright (C) 2026 sneadtristen6、無断転載禁止。アプリをダウンロードして使うこと、アプリで作ったモッド、
マップ、追加コンテンツを作り、使い、共有することができます。あなたが作ったものはあなたのものです。sneadtristen6 が
書面で許可しない限り、アプリやそのコードをコピー、再アップロード、変更、分解、再利用したり、販売したりすることは
できません。アプリに付属する他者の作品は、それぞれのライセンスに従います。有効なのはライセンスの英語の原文です。
