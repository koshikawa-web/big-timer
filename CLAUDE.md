@AGENTS.md

## 目的
スポーツの練習・試合で使う、大画面表示のカウントダウンタイマー（Android向けスタンドアロンアプリ）。

## 技術構成
- Expo SDK 57 / React Native / TypeScript
- 自作 Expo Module `modules/volume-control`（Android のメディア音量を操作）。Expo Go では動かない
- Config Plugin `plugins/withShowOverLockscreen.js`（ロック画面上への表示）

## よく使うコマンド
- 実機・エミュレータで起動: `npm run android`
- 型チェック: `npx tsc --noEmit`
- APKのビルド: `npx eas-cli build --platform android --profile preview`

## ドキュメント
- Vaultの対応フォルダ: `/mnt/c/Users/koshi/OneDrive/ドキュメント/memo/pc-dev-memo/dev/personal/big-timer/`
- `docs/` の原本はVault。まず `docs/01-index.md` を見て、関係する文書だけを読む
- 進捗は Vault の `plan/01-progress.md`
