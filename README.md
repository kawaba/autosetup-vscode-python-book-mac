# SPD Starter Kit for Visual Studio Code（Python・Mac 版）

**Python の授業で使う「SPD Ready」な VS Code を、スクリプトでまとめてポータブルにセットアップする学習ツールです（Mac 用）。**

- 無償・MIT ライセンス
- 対応言語：Python
- 対応 OS：macOS（Apple Silicon / Intel どちらも対応）。Windows 版は [autosetup-vscode-python-book](https://github.com/kawaba/autosetup-vscode-python-book) を見てください。

IDE（VS Code）と Python に加えて、SPD を書くための **SPD エディタ** と、SPD からソースコードを生成するための **コード生成ルール** を一度にセットアップします。学生の Mac に配れば、全員が同じ環境で「SPD を書く → AI にコードを生成させる → 実行する」まで進められます。

> C の授業には SPD Starter Kit for Visual Studio Code（C）、Java SE・Spring Boot の授業には SPD Starter Kit for Eclipse があります（「[関連リンク](#関連リンク)」を参照）。

---

## 特徴

### 1. ポータブルな Python 開発環境を自動で構築

ダウンロードして実行するだけで、Python 3.13 と VS Code（日本語化済み）が、このフォルダの中だけに独立してセットアップされます。他のソフトを事前にインストールしておく必要はありません。**管理者権限も必要ない** ので、学校の Mac などでも使えます。

- Python 3.13（自己完結型のスタンドアロンビルド。tkinter 込み）と、よく使うライブラリ（numpy、pandas、matplotlib、Flask、pygame など）
- VS Code（ポータブル版）と、Python・Jupyter・Markdown の拡張機能
- Jupyter Notebook
- GitHub Copilot

### 2. SPD を書ける環境がそろう

- **SPD エディタ** の VS Code 拡張機能をインストールします。VS Code の中で SPD を作成・編集できます。
- SPD 表示用のフォント **PlemolJP HS** をインストールします。同梱のワークスペースは、起動したときからこのフォントでソースコードを表示します。

### 3. SPD からソースコードへの変換ルールを同梱

ワークスペースの `.github` フォルダに、SPD からソースコードを生成するためのルールとスキルが入っています。

- **GitHub Copilot**：ルールが置いてあるので、設定しなくてもすぐ使えます。
- **Claude・Gemini**：スキルのファイルを登録すれば使えます。

SPD からコードを生成するスキルのほかに、要件定義から仕様書とコードを生成するスキルもあります。ルールは [SPD2Code](https://github.com/kawaba/SPD2Code) で公開しているもの、Windows 版に同梱しているものと同じです。

---

## SPD とは

SPD（構造化プログラム設計図）は、処理の流れを木の形で表す設計図です。SPD を書いてから AI にソースコードを生成させることで、学生はコードの書き方よりも先に「何をどの順番で処理するか」を考えるようになります。

- [SPD と SPD エディタの解説](https://k-webs.jp/spd/documents/spd-guide.html)
- [SPD エディタの基本的な操作方法](https://k-webs.jp/spd/documents/howto-spdeditor.html)
- [Python 用の SPD の書き方](https://kawaba.github.io/SPD2Code/docs/html/Python%E7%94%A8%E3%81%AESPD%E3%81%AE%E6%9B%B8%E3%81%8D%E6%96%B9.html)（入門書）

---

## クイックスタート

セットアップにはインターネット接続が必要です。

1. このページ上部の **Code** ボタン → **Download ZIP** をクリックしてダウンロードし、好きな場所（デスクトップなど）に展開（解凍）します。
2. 展開したフォルダの中にある **`setup.command`** を **ダブルクリック** します。  
   ターミナルが自動で開いて、そのままセットアップが始まります（コマンドの入力は不要です）。  
   「開けません」という警告が出たときは、「[「開けません」という警告が出たとき](#開けませんという警告が出たとき)」を見てください。
3. 5～10 分ほどで完了します。途中で入力を求められることはありません。
4. 画面の下の **Dock** に置かれた **VS Code Python** のアイコンをクリックして、VS Code を起動します。

VS Code を終了するときは、**Cmd + Q** を押してください（理由は「[使い方](#使い方)」を参照）。

---

## セットアップされるもの

| 種類 | 内容 |
|---|---|
| 言語 | Python 3.13（自己完結型のスタンドアロンビルド）と主要なライブラリ |
| IDE | Visual Studio Code（ポータブル版・日本語化済み） |
| AI | GitHub Copilot、GitHub Copilot Chat（VS Code に含まれる） |
| SPD | SPD エディタ（VS Code 拡張機能） |
| フォント | PlemolJP HS（SPD 表示用。`~/Library/Fonts` にインストール） |
| 起動用アプリ | VS Code Python.app（Dock に置かれる） |

- **Python**：このフォルダの外の環境には依存しないので、フォルダごと他の Mac に持って行っても動作します。
- **ライブラリ**：numpy、pandas、matplotlib、jupyterlab、pygame、arcade、flask、fastapi、scikit-learn など。Windows 版とほぼ同じです（一覧は [Windows 版の README](https://github.com/kawaba/autosetup-vscode-python-book#python-ライブラリ) を参照。正確には `setup.command` を見てください）。
- **VS Code 拡張機能**：Python、Pylance、Jupyter、Black Formatter、Markdown 関連、SPD Editor など（一覧は `config/cleanExtentions.txt`）。
- **PlemolJP HS フォント**：SPD の罫線（`─` `│` `├` `└` `┬`）を日本語と同じ全角幅で表示して、縦罫線の位置をそろえるために使います。Mac に最初から入っている等幅フォント（Menlo など）は罫線が半角幅なので、縦罫線がずれてしまいます。このフォントだけは、このフォルダの外（自分のユーザーのフォントフォルダ）に入ります。管理者権限は必要ありません。
- **ターミナル**：ターミナルのフォントは Menlo です。ターミナルは罫線を半角 1 マスとして扱うので、PlemolJP HS を使うと表示が崩れるためです。

---

## セットアップの詳細

### 「開けません」という警告が出たとき

インターネットからダウンロードしたファイルなので、初回は macOS の保護機能（Gatekeeper）によって
「“setup.command”は開いていません」「開発元を確認できないため開けません」などの警告が出て、
開けないことがあります。次の方法1か方法2で開いてください。

**方法1：システム設定から許可する**

1. 警告のダイアログで「完了」（または「キャンセル」）を押して閉じます。
   ※「ゴミ箱に入れる」は押さないでください。
2. アップルメニュー →「システム設定」→「プライバシーとセキュリティ」を開きます。
3. 下の方にある「セキュリティ」の欄に、“setup.command”がブロックされたという表示と
   「このまま開く」ボタンがあるので、押します。
4. もう一度確認のダイアログが出るので「このまま開く」を押します（パスワードを聞かれたら入力します）。

※ macOS 14 Sonoma 以前では、`setup.command` を右クリック（またはControl+クリック）→「開く」でも開けます。
macOS 15 Sequoia 以降では、この方法は使えなくなりました。

**方法2：ターミナルで印を外す**

方法1で開けない場合（学校の Mac などで許可できない場合）は、ダウンロードしたファイルに付いている
「インターネットから取得した」印を、ターミナルで外します。

1. 「アプリケーション」→「ユーティリティ」→「ターミナル」を開きます。
2. `xattr -dr com.apple.quarantine ` と入力します（最後に半角スペースを1つ入れます）。
3. 展開した `portable-python-vscode` フォルダを、ターミナルのウィンドウにドラッグ＆ドロップします。
   フォルダの場所が自動で入力されます。
4. Enterキーを押します。何も表示されなければ成功です。
5. もう一度 `setup.command` をダブルクリックします。

### セットアップ中のこと

- Python本体のダウンロードや、多数のPythonライブラリ（numpy, pandas, jupyter など）、
  VS Code本体のダウンロード・拡張機能のインストール、フォントのインストールを自動で行うため、
  **完了まで5〜10分ほど**かかります。
- 途中で入力を求められることはありません。終わるまでそのまま待ってください。
- 途中でエラーが起きた場合は「エラーが発生したため、セットアップを中止しました」と表示されて止まります。
  その上に表示されているメッセージを確認してください。
- セットアップが完了すると、`config` フォルダなど不要になった作業用ファイルは
  自動で削除されます（消えていて正常です）。

---

## 使い方

### 起動方法

セットアップが終わると、画面の下の **Dock** に **VS Code Python** のアイコンが置かれます。
これをクリックすると、`workspace` フォルダを開いた状態で VS Code が起動します。
ターミナルのウィンドウは開きません。

- セットアップの途中で、Dock が一瞬消えて、また表示されます。アイコンを置くためで、故障ではありません。
- Dock にアイコンが無いときは、フォルダの中の **`VS Code Python.app`** をダブルクリックしてください。
  Dock にドラッグして置くこともできます。
- `VS Code Python.app` は、セットアップの最後にこの Mac の上で作られます。
  ダウンロードしたものではないので、「開けません」という警告は出ません。
- `VS Code Python.app` をフォルダの外（アプリケーションフォルダなど）へ移動すると、起動できなくなります。
  アプリケーションフォルダに置きたいときは、右クリック →「エイリアスを作成」で作ったエイリアスを置いてください。
- `VS Code Python.app` が無い場合（作成に失敗した場合）は、`launch-vscode.command` を
  ダブルクリックしても起動できます。この場合はターミナルのウィンドウが開きますが、
  VS Code の起動後に閉じてかまいません（閉じても VS Code は終了しません）。
- `portable-python-vscode` フォルダを移動すると、Dock のアイコンは使えなくなります。
  アイコンを Dock の外へドラッグして消し、新しい場所の `VS Code Python.app` を Dock に置き直してください。

### ⚠️ VS Code を終了するときは Cmd + Q を押してください

Mac では、ウィンドウ左上の赤い ✕ ボタンを押してもウィンドウが閉じるだけで、VS Code は終了しません。
終了するときは **Cmd + Q** キーを押してください。

メニューなどが英語表示のときは、Cmd + Q で終了してから、もう一度起動してください。

### Python と GitHub Copilot を使えるようにする

Python インタープリタの選択と GitHub Copilot の準備は、Windows 版と同じです。画面つきの説明は、Windows 版の README と設定ガイドを見てください。

- [Windows 版の README の「使い方」](https://github.com/kawaba/autosetup-vscode-python-book#使い方)
- [GitHub Copilot 設定ガイド（学生・教師用）](<GitHub Copilot 設定ガイド（学生・教師用）.md>)
- [GitHub Copilot 設定ガイド（一般向け）](<GitHub Copilot 設定ガイド（一般向け）.md>)

### SPD を書く

拡張子が `.spd` のファイルを作って開くと、SPD エディタで SPD を作成・編集できます。操作方法は「[SPD エディタの基本的な操作方法](https://k-webs.jp/spd/documents/howto-spdeditor.html)」を見てください。

#### サンプルの SPD

`workspace/SPD` フォルダに、サンプルの SPD **サンプル.spd** が入っています。キーボードから入力した整数を、0 が入力されるまで足していき、最後に合計を表示する「電卓プログラム」の SPD です。開くと SPD エディタで表示されるので、SPD の書き方の例として使ってください。

#### SPD エディタの自動更新

SPD エディタは、Dock の **VS Code Python**（または `launch-vscode.command`）で起動するたびに、新しい版が出ていないかを裏で確かめ、出ていれば更新します。

- 更新は VS Code の起動を待たせずに行うので、新しい版は**次の起動から**使われます。
  Mac では ✕ で閉じても VS Code は終了しないので、**Cmd + Q** で終了してから起動し直してください。
- インターネットにつながっていないときは、更新しないだけで、今の版のまま使えます。
- 授業の環境がそろうように、VS Code 本体とほかの拡張機能は自動では更新しません（SPD エディタだけを更新します）。
- この仕組みは 2026 年 12 月に加えました。それより前にセットアップした Mac は、`launch-vscode.command` をこのリポジトリの新しいものに差し替えると使えます（セットアップをやり直す必要はありません）。

---

## SPD からコードを生成する

### `.github` フォルダの中身

VS Code では、**ワークスペースの直下**（`workspace/.github`）に置いたルールが、ワークスペース全体で有効になります。同梱のワークスペースには最初から置いてあります。

| ファイル・フォルダ | 対象の AI | 内容 |
|---|---|---|
| `copilot-instructions.md` | GitHub Copilot | コード生成ルール（置いてあるだけで有効） |
| `Claude-skill/spd-to-python-generator.zip` | Claude | SPD からコードを生成するスキル（zip のまま登録） |
| `Claude-skill/requirements-to-python-generator.zip` | Claude | 要件定義から仕様書とコードを生成するスキル（zip のまま登録） |
| `Gemini-skill/spd-to-python-generator/` | Gemini | SPD からコードを生成するスキル |
| `Gemini-skill/requirements-to-python-generator/` | Gemini | 要件定義から仕様書とコードを生成するスキル |

### AI ごとの使い方

- **GitHub Copilot**：VS Code で Copilot にサインインし、SPD を指定して、コードの生成を頼みます。
- **Claude**：スキルを claude.ai に登録してから使います。→ [HowToClaude（Python）](https://kawaba.github.io/SPD2Code/Python/Claude-skill/HowToClaude.html)
- **Gemini**：スキルを Gemini に登録してから使います。→ [HowToGemini（Python）](https://kawaba.github.io/SPD2Code/Python/Gemini-skill/HowToGemini.html)

Claude SKILL は claude.ai（ウェブ版）で使います。無料プランでも使えますが、設定の「機能」で「ファイルの作成と編集」をオンにしてください。

### ルールの更新

同梱のルールは [SPD2Code](https://github.com/kawaba/SPD2Code) と同期しています。新しいルールが公開されたら、SPD2Code から最新のファイルを取得して `workspace/.github` を置き換えてください。

---

## トラブルシューティング

- **「開けません」という警告が出て `setup.command` を開けない**: 「セットアップの詳細」の
  「「開けません」という警告が出たとき」を参照してください。
- **SPD の縦罫線がずれる**: PlemolJP HS フォントが入っていない可能性があります。
  - 「Font Book」アプリで「PlemolJP HS」を検索して、インストールされているか確認してください。
  - 入っていない場合は、もう一度 `setup.command` を実行してください（インストール済みのものはスキップされます）。
    セットアップ中に「警告: PlemolJP HS フォントをインストールできませんでした」と出た場合は、ネットワークを確認してください。
  - 手動で入れる場合は、[PlemolJP のリリースページ](https://github.com/yuru7/PlemolJP/releases) から
    `PlemolJP_HS_v3.1.0.zip` をダウンロードして展開し、`PlemolJP_HS` フォルダの `PlemolJPHS-Regular.ttf` と
    `PlemolJPHS-Bold.ttf` をダブルクリックして「インストール」を押してください。
  - フォントを入れた後は、VS Code を **Cmd + Q** で終了してから起動し直してください。
  - SPD エディタの画面は、フォントがなくても正しく表示されます（SPD エディタが同じフォントを持っているため）。
- **以前のバージョン（HackGen を使っていたもの）でセットアップした環境**: エディタのフォントは HackGen のままです。
  そのまま使えますが、Windows 版などとそろえたいときは、新しい版をダウンロードしてセットアップし直してください。
- **フォルダを別の場所に移動した**: 移動後、もう一度 `setup.command` を実行してください
  （ダウンロード済みのPythonやVS Codeは再利用され、設定ファイルのパスだけが
  新しい場所に合わせて更新されます）。
- **拡張機能が正しく動かない/日本語にならない**: 一度 `vscode` フォルダと
  `python` フォルダを削除してから、`setup.command` を実行し直してください。

---

## 関連リンク

| リポジトリ・資料 | 内容 |
|---|---|
| [SPD2Code](https://github.com/kawaba/SPD2Code) | SPD からソースコードを生成するルールとスキル（全言語） |
| [SPD エディタ](https://github.com/kawaba/spd-editor) | SPD を作成するエディタ（HTML/JavaScript 製） |
| [SPD Editor for VS Code](https://github.com/kawaba/vscode-spd-extension) | SPD エディタの VS Code 用拡張機能（このキットでインストールされます） |
| [SPD Editor for Eclipse](https://github.com/kawaba/eclipse-spd-plugin) | SPD エディタの Eclipse 用プラグイン |
| [SPD Starter Kit for Visual Studio Code（Python）](https://github.com/kawaba/autosetup-vscode-python-book) | このキットの Windows 版 |
| [SPD Starter Kit for Visual Studio Code（C）](https://github.com/kawaba/portable-c-vscode) | C 用の姉妹版 |
| [SPD Starter Kit for Eclipse](https://github.com/kawaba/auto-setup-eclipse) | Java SE・Spring Boot 用の姉妹版 |

---

## ライセンス

[MIT License](LICENSE.md)
