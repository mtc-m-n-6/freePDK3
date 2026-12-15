# 作業メモ（再利用する知識）

## PowerShell
### fc.exe
```powershell
fc.exe C:\Git\run_before\magnified_images.html C:\Git\run_after\magnified_images.html
```
#### fcが動かない
- 原因：PowerShellでは `fc` が `Format-Custom` のエイリアス。ファイル比較は `fc.exe` を使う。
- 調べ方：`Get-Command fc -All`／`Get-Help <コマンド> -Examples`／外部コマンドは `<コマンド> /?` や `--help`。
### 画像・HTMLの比較：`Compare-Object` と `Get-FileHash` を使う。
```powershell
$b = Get-ChildItem C:\Git\run_before\*.png | Get-FileHash | Select-Object @{n='Name';e={Split-Path $_.Path -Leaf}}, Hash
$a = Get-ChildItem C:\Git\run_after\*.png  | Get-FileHash | Select-Object @{n='Name';e={Split-Path $_.Path -Leaf}}, Hash
Compare-Object $b $a -Property Name, Hash
```
## Git作業の流れ（毎回同じ）
1. `git switch main` → `git pull`（最新にする）
2. GitHubでIssueを作る（目的・完了条件）
3. `git switch -c 種類/番号-説明`（ブランチ作成）
4. 修正する（VS Code）
5. 意図ごとに `git add <ファイル>` → `git diff --staged` → `git commit -m "動詞で始まる文 (#番号)"`
6. `git push -u origin <ブランチ名>`
7. GitHubでPR作成（末尾に `Closes #番号`）
8. Files changedを自分で読み、コメント → Merge → Delete branch
9. `git switch main` → `git pull` → `git branch -d <ブランチ名>` → `git fetch --prune`
10. `git status` と `git log --oneline` で状態を確認（記憶ではなく状態で確認）

## ruff インストール＆実行
- ruff は、余分なLibrary インポートをチェックするコマンド
### VScodeへのインストール
1.　VS Codeで拡張機能を開いて、【Ruff — Astral Software】をインストール
2.　Ctrl + Shift + P　⇒　Preferences: Open User Settings (JSON) で下記一文を追加
    {
        "ruff.importStrategy": "useBundled"
    }
3.　Ctrl + Shift + P　⇒　Developer: Reload Window
4.　Ctrl + Shift + P　⇒　Ruff: Format Document

### リファクタリング
1. commit は、直前の状態がcommit済みであることを確認してから修正を始める。
    - ruff check --fix で作法の不備を修正してくれる ⇒ 意図しない修正が入るので注意
2. git diff で差分を確認する
    - hunk 毎に差分をレポート
3. git add -p で更新する内容を選択できる
    - y : 選んだ変更が、ステージに記録される
    - n : 更新しない
    - s : hunk を分割し、個々の差分でY/N選択する
4. git commit でローカルのリポジトリが更新
5. git push　でリモートのリポジトリが更新
6. git restore でステージしていない変更だけ自動で戻る。
    取り消せないコマンドなので、git diff で、残りの差分を確認してから実行する

* git add . と git commit -a は、引き続き使わない。

### docstring の書き方ガイド
1. 1行目：動詞で始めて、何をするか。副作用や、しないこと（Does not write a file.）は、2行目に書いても構いません。
2. Args:：引数だけを書きます。戻り値は入れません。
3. Returns:：型と中身を書きます。辞書ならキーを列挙します。
4. 詳しく書く場所は1か所：辞書の構造は create_image_data_list の Returns: に書き、ほかの関数は「create_image_data_list() の戻り値」と参照するだけにすれば、食い違いません。

### VScodeでpowershellのターミナルを使う
1. ターミナル > 新しいターミナル
2. ターミナルの右上 [+] からpowershellを選択
