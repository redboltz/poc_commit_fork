# Fork PR Edit Test

このリポジトリは、GitHubの「Allow edits from maintainers」機能をテストするためのPoCです。

## 機能概要

GitHubでは、フォークからPRを作成する際、デフォルトで「Allow edits from maintainers」がONになっています。
これにより、上流リポジトリのメンテナー（書き込み権限を持つユーザー）が、フォーク側のPRブランチに直接pushできます。

## テスト手順

### 1. 友人側（フォークする人）の操作

1. このリポジトリをフォーク
2. フォークしたリポジトリで新しいブランチを作成
   ```bash
   git checkout -b test-edit-feature
   ```
3. `test.txt` ファイルを編集（例：自分の名前を追加）
   ```bash
   echo "Edited by: [あなたの名前]" >> test.txt
   git add test.txt
   git commit -m "Add my contribution"
   git push origin test-edit-feature
   ```
4. GitHub上で、このリポジトリ（上流）に対してPRを作成
   - **重要**: PR作成時、「Allow edits from maintainers」のチェックボックスが**デフォルトでON**になっているはずです
   - そのままPRを作成してください

### 2. リポジトリオーナー側（メンテナー）の操作

1. PRを確認
2. フォーク側のブランチに直接変更をpush（トークン不要！）
   ```bash
   # フォークをリモートとして追加
   git remote add fork-user https://github.com/[友人のユーザー名]/poc_commit_fork.git

   # フォークのブランチをチェックアウト
   git fetch fork-user test-edit-feature
   git checkout -b test-edit-feature fork-user/test-edit-feature

   # ファイルを編集
   echo "Modified by maintainer: kondo" >> test.txt
   git add test.txt
   git commit -m "Add maintainer's modification"

   # フォーク側にpush（これが可能！）
   git push fork-user test-edit-feature
   ```

### 3. 確認ポイント

- ✅ メンテナーがフォーク側のブランチに直接pushできること
- ✅ PRに自動的に反映されること
- ✅ 特別なトークンやGitHub Appが不要であること

## 重要な制約

- この機能はPRのブランチに対してのみ有効
- PR作成者が「Allow edits from maintainers」を有効にしている必要がある（デフォルトでON）
- 個人所有のフォークのみサポート（組織所有のフォークは未対応）
- メンテナーは上流リポジトリへの書き込み権限が必要

## 参考資料

- [Allowing changes to a pull request branch created from a fork - GitHub Docs](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/allowing-changes-to-a-pull-request-branch-created-from-a-fork)
