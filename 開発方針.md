# 開発方針

## 使用言語
- コード内のコメントは可能な限り英語で、生産性の観点で日本語でもOK（ただし後々英語にする）
- PR/コミットログはなるべく英語（命令形・大文字始まり・ピリオドなし[(参照)](https://gist.github.com/mono0926/e6ffd032c384ee4c1cef5a2aa4f778d7)）
- コードレビュー・issue は日本語

## タスク管理
- 取り組む内容はissueで宣言
- 小さいPRだったらissue飛ばしてもOK
- タスク・バックログは随時issue切ってProjectでカンバン管理

## ブランチ戦略
- GitHub-flow（mainとfeature）
- ブランチ名は `feature/<任意文字列>`

## Motoko コードスタイル
- 迷ったらスタイルガイド準拠
- インデントはスペース2つ
- 変数名は `lowerCamelCase`、クラス名や定数は `UpperCamelCase`
