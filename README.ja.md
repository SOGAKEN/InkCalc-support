# InkCalc サポート

macOS 向けのノートパッド型計算機 **InkCalc** のサポート・フィードバック専用リポジトリです。

> 🇬🇧 [English version](./README.md)

- 公式サイト: <https://inkcalc.app/ja/>
- プライバシーポリシー: <https://inkcalc.app/ja/privacy>
- 機能一覧・使い方: <https://inkcalc.app/ja/guide/>

このリポジトリは InkCalc の **App Store サポート URL** として用意しています。アプリのソースコードは含まれません。以下の用途にのみご利用ください。

- 不具合（バグ）の報告
- 新機能のリクエスト
- 使い方の質問

---

## InkCalc とは

InkCalc は macOS 向けの「計算ノート」アプリです。1 行ごとに式を書くと右側に結果が表示され、`.inkcalc` ファイルとして任意のフォルダに保存できます。

主な機能:

- 1 行ごとの即時評価と結果オーバーレイ表示
- 単位付き計算（長さ・質量・時間・温度・データ量・容量）
- リアルタイム通貨換算（USD, EUR, JPY, GBP ほか）
- パーセント計算、単位変換（`5 km in miles`）、変数 (`x = 5`)
- 16 進・2 進・8 進リテラルとビット演算
- 日付・時刻リテラル（`2025-04-25 + 7 days`, `today`, `now`）
- 行参照（`ans`, `line1`, `sum above`, `total`）
- Markdown / CSV エクスポート
- **AI 機能**（Anthropic Claude / OpenAI ChatGPT / Apple Intelligence、任意）
- iCloud Drive 同期、メニューバー常駐、ダーク基調のミニマル UI

---

## サポートを受ける方法

### 1. まず既存の Issue を検索してください

同じ問題・同じ質問が既に投稿されている場合があります。

→ <https://github.com/SOGAKEN/InkCalc-support/issues?q=is%3Aissue>

### 2. 新しい Issue を作成する

下記のテンプレートからお選びください。テンプレートに沿って書いていただくと、より早く解決できます。

| テンプレート | こんな時に |
| --- | --- |
| 🐛 **バグ報告** | アプリがクラッシュする、動作がおかしい、想定通りに動かない |
| 💡 **機能リクエスト** | 「こんな機能が欲しい」というアイデアがある |
| ❓ **質問・使い方** | 機能の使い方が分からない、操作方法を聞きたい |

Issue を作成する: <https://github.com/SOGAKEN/InkCalc-support/issues/new/choose>

### 3. 報告に含めると助かる情報

特にバグ報告では、以下の情報があると調査がスムーズです。

- **macOS のバージョン**（アップルメニュー → このMacについて）
- **InkCalc のバージョン**（メニューバー → InkCalc → InkCalc について）
- **再現手順** — 何をして、何を期待し、実際は何が起きたか
- 視覚的な問題の場合は **スクリーンショット** または **画面収録**
- **AI 機能** に関する問題の場合: 利用中のバックエンド（Claude / ChatGPT / Apple Intelligence）
- **同期** に関する問題の場合: フォルダが iCloud Drive 上にあるか

> スクリーンショットや本文に **API キー、パスワード、個人情報** を含めないようご注意ください。

---

## プライバシー

InkCalc は開発者側で一切のデータを収集しません。テレメトリ・利用解析・開発者サーバーへの送信はありません。詳細は下記のプライバシーポリシーをご確認ください。

→ <https://inkcalc.app/ja/privacy>

---

## ライセンス

このリポジトリへの Issue・コメント等の投稿内容は、InkCalc の問題調査・修正のために開発者が利用することを前提としています。

InkCalc 本体はプロプライエタリソフトウェアで、ソースコードは公開していません。App Store で入手したコピーは、ダウンロード時に提示される EULA（現行は Apple 標準 EULA）に従って利用許諾されます。

→ <https://www.apple.com/legal/internet-services/itunes/dev/stdeula/>
