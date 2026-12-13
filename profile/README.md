<p align="center">
  <img src="https://raw.githubusercontent.com/zorynto/.github/main/assets/org-banner.svg" alt="Zorynto — 日本の住所を、点にする。" width="100%" />
</p>

<p align="center">
  <a href="https://zorynto.com/models/kiten">モデル概要</a> ·
  <a href="https://zorynto.com/playground">Playground で試す</a> ·
  <a href="https://app.zorynto.com/payg">買い切り CSV 一括処理</a> ·
  <a href="https://zorynto.com/docs">ドキュメント</a> ·
  <a href="https://zorynto.com/pricing">料金プラン</a> ·
  <a href="https://app.zorynto.com/signup">無料で API キー取得</a>
</p>

---

## 公式リポジトリ一覧

Kiten API を業務ツールや自社システムからすぐ使うためのアドオン・クライアントを、用途別のリポジトリで MIT ライセンス公開しています。

| リポジトリ | 対象ツール | 主な用途 | 詳細ガイド |
|---|---|---|---|
| **[kiten-kintone](https://github.com/zorynto/kiten-kintone)** | kintone プラグイン | レコード単位・一覧一括で住所を正規化・座標化（プロキシ設定でキーをサーバー保管） | [kintone ガイド](https://zorynto.com/addons/kintone) |
| **[kiten-excel](https://github.com/zorynto/kiten-excel)** | Excel アドイン | 選んだ 1 列を右の列へ分解・正規化・座標化（`@` 書式で日付化を防止） | [Excel ガイド](https://zorynto.com/addons/excel) |
| **[kiten-google-sheets](https://github.com/zorynto/kiten-google-sheets)** | Google スプレッドシート | 1 ファイルの Apps Script を貼るだけで住所整形と 2 種類の指紋を出力 | [Sheets ガイド](https://zorynto.com/addons/sheets) |
| **[kiten-widget](https://github.com/zorynto/kiten-widget)** | フォーム連携ウィジェット | EC・会員登録フォームの 1 行入力を分解し編集欄と 2 指紋を生成 | [Widget ガイド](https://zorynto.com/addons/widget) |
| **[kiten-shopify](https://github.com/zorynto/kiten-shopify)** | Shopify アプリ（Beta） | 日本配送の注文 Webhook を検証し `kiten-ok` / `kiten-check` タグを付与 | [Shopify ガイド](https://zorynto.com/addons/shopify) |
| **[kiten-client](https://github.com/zorynto/kiten-client)** | TypeScript クライアント | 依存ゼロの共通 SDK（重複排除・レート制限・リトライ・日本語エラーメッセージ） | [API リファレンス](https://zorynto.com/docs/api/parse) |

<p align="center">
  <img src="https://raw.githubusercontent.com/zorynto/.github/main/assets/ecosystem.svg" alt="Zorynto Kiten エコシステム構成図" width="100%" />
</p>

## インストール不要ですぐ試す

- **1件ずつ地図で確かめる**: [Kiten Playground（登録不要）](https://zorynto.com/playground)
- **手元の CSV ファイルを今すぐ一括処理する**: [買い切り CSV 一括処理（Pay-As-You-Go）](https://app.zorynto.com/payg) — 先頭 20 行を無料プレビュー、アカウント登録不要
- **API キーを発行する**: [無料プラン（月 1,000 件まで・クレジットカード不要）](https://app.zorynto.com/signup)

## セキュリティとプライバシー

Zorynto は、API および各アドオンから送信された **住所テキストをサーバーに保存しません（Zero Data Retention）**。詳しくは [セキュリティ方針](https://zorynto.com/security) をご覧ください。
