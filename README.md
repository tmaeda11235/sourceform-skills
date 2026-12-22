# Sourceform 制作スキル

AI エージェントに [Sourceform CLI](https://github.com/tmaeda11235/sourceform-cli) の譜面編集と書き出しを頼むための手順です。エージェントが Score TOML を編集し、Sourceform が譜面を検査して WAV と MIDI を作ります。

## 使い始める

1. Windows x64 で [Sourceform CLI の導入手順](https://github.com/tmaeda11235/sourceform-cli/blob/main/docs/installation.md) に従い、確認した `daw.exe` の場所を控えます。以下の例は v0.1.3-rc.2 向けです。
2. 曲専用の空フォルダーを作り、ファイル編集と PowerShell 実行ができるエージェントで開きます。既存曲を直すときは、譜面と参照素材を相対位置を保ってコピーします。
3. [SKILL.md](skills/sourceform/SKILL.md) を開いて内容を確認し、全文と本体のフルパスを依頼文に添えます。外部サービスには共有できる素材だけを渡してください。

### 繰り返し使うには

Git を使う場合は、曲フォルダーの外で次を実行します。保存先の名前が既に使われていたら別の名前を選んでください。

```powershell
git clone https://github.com/tmaeda11235/sourceform-skills.git
Set-Location .\sourceform-skills
Resolve-Path .\skills\sourceform\SKILL.md
```

表示されたファイルをエージェントが読める場合は「このパスの SKILL.md を読んで進めて」と指示します。スキルをフォルダー単位で登録できる場合は、エージェントの案内に従って `skills/sourceform` を登録してください。曲の保存先はスキルと分けます。

## 2 小節を作って、後半だけ直す

> 内蔵鍵盤でテンポ 120 の 2 小節を作って。generator.keys の初期譜を song.toml に保存し、検査して WAV と MIDI を書き出して。ファイルの場所も教えて。

出力先の `mix.wav` で約 4 秒の演奏を聴き、`song.mid` と編集用の `song.toml` を確認します。

> song.toml を残し、take2.toml で B の Keys の打鍵だけを 80 から 56 に弱めて。A と音符は保って。変更範囲を検査し、後半の試聴用 WAV と全曲の WAV を作って。

`preview.wav` で後半を聴き、全曲を元の演奏と比較します。次回は採用した譜面の名前を伝えて再開できます。実行できないチャットでは、編集済みの譜面とコマンドを受け取り、[自分で検査して書き出す](https://github.com/tmaeda11235/sourceform-cli/blob/main/docs/composition.md)こともできます。

## 更新と復旧

このリポジトリでスキルの最新版を提供します。上の方法で取得した場合は、複製したリポジトリの直下で次を実行します。

```powershell
git status --short
git rev-parse HEAD
git fetch origin
git diff HEAD origin/main -- skills/sourceform/SKILL.md
```

手元に変更がある場合は作業を残し、別フォルダーに取得します。変更がない場合は現在のコミット番号を控え、差分を確認してから `git merge --ff-only origin/main` で更新します。コピーや貼り付けで使っている場合は新しい内容を渡し直します。以前の版は `git show <控えたコミット番号>:skills/sourceform/SKILL.md` で確認できます。更新や登録解除の際も、曲フォルダーには手を加えません。

## ライセンス

Copyright (c) 2026 tmaeda11235

[AGPL-3.0-or-later](LICENSE)
