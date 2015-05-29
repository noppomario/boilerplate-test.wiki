Welcome to the boilerplate-test wiki!

# メモ書き
## npm installにコケる
普通に手順通りやるとnpm run sassでコケた  
以下をインストール後に実行することで回避できる  
npm install --save-dev gulp-sass

## コミットしないファイルの登録
cloneしたフォルダの直下に  
.gitignore  
を作成し、コミットしたくない除外フォルダ/ファイルを記述する。とりあえず以下は必須  
- .gitignore
  - 除外指定するファイル自身
- node_module/
  - npm install時に自動生成される。
  - rubyにおけるgemのようなもので、コミット不要。
    - 除外しないと、実装に関係ない部分なのに差分として表示されてしまう。(#しかも量がエグい)
- app/libraries/
  - npm install時に自動生成される。
  - 各種Libraryなのでコミット不要

## CentOSで開発する場合の注意
rootでログインして作業しない。rootだとbowerが動かせない為、npm installが正しく行われない