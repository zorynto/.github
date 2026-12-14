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

## 実測の入出力例（Before / After）

Kiten API は日本の住所を分解・正規化し、検証レベル（`L1`〜`L5`）・緯度経度・2 種類の指紋を返します。不確実な住所には無理に座標を付けず、`要確認` として人の確認へ回します。

| ケース | 入力住所 | 出力（正規化住所・座標・判定・2指紋） |
|---|---|---|
| **旧市名の自動補正** | `静岡県清水市入江岡町15-20` | `静岡県静岡市清水区入江岡町15-20`（旧市名補正）<br>〒 `4240839` · `35.011463, 138.479385`（`abr_meter`）· **L5**<br>住所指紋: `29d423700c99f541` · 地番指紋: `472c2dad793e7d50` |
| **建物・棟・部屋付き** | `東京都品川区東品川2-2-20 サクラレジデンスA棟101号室` | `東京都品川区東品川2-2-20 サクラレジデンスA棟の101号室`<br>〒 `1400002` · `35.621868, 139.750229`（`abr_meter`）· **L5**<br>住所指紋: `317f7d121e3e0291` · 地番指紋: `9756262a05806a40` |
| **人の確認へ回す例** | `静岡県浜北市貴船3000番地` | `静岡県浜松市浜名区貴船3000番地`（旧市名のみ補正・町字未一致）<br>座標: **空欄（`0, 0` は出力しない）** · **L2 · 要確認** |

---

## 公式リポジトリ一覧

Kiten API 本体はマネージドサービスとして提供し、業務ツールや自社システムから安全に連携するための **SDK・アドオン群を MIT ライセンスで公開** しています。

| リポジトリ | 対象ツール | 主な用途 | 詳細ガイド |
|---|---|---|---|
| **[kiten-kintone](https://github.com/zorynto/kiten-kintone)** | kintone プラグイン | レコード単位・一覧一括で住所を正規化・座標化（プロキシ設定でキーをサーバー保管） | [kintone ガイド](https://zorynto.com/addons/kintone) |
| **[kiten-excel](https://github.com/zorynto/kiten-excel)** | Excel アドイン | 選んだ 1 列を右の列へ分解・正規化・座標化（`@` 書式で日付化を防止） | [Excel ガイド](https://zorynto.com/addons/excel) |
| **[kiten-google-sheets](https://github.com/zorynto/kiten-google-sheets)** | Google スプレッドシート | 1 ファイルの Apps Script を貼るだけで住所整形と 2 種類の指紋を出力 | [Sheets ガイド](https://zorynto.com/addons/sheets) |
| **[kiten-widget](https://github.com/zorynto/kiten-widget)** | フォーム連携ウィジェット | EC・会員登録フォームの 1 行入力を分解し編集欄と 2 指紋を生成 | [Widget ガイド](https://zorynto.com/addons/widget) |
| **[kiten-shopify](https://github.com/zorynto/kiten-shopify)** | Shopify アプリ（Beta） | 日本配送の注文 Webhook を検証し `kiten-ok` / `kiten-check` タグを付与 | [Shopify ガイド](https://zorynto.com/addons/shopify) |
| **[kiten-client](https://github.com/zorynto/kiten-client)** | TypeScript SDK | 依存ゼロの共通クライアント（重複排除・レート制限・リトライ・日本語エラー変換） | [API リファレンス](https://zorynto.com/docs/api/parse) |

<p align="center">
  <img src="https://raw.githubusercontent.com/zorynto/.github/main/assets/ecosystem.svg" alt="Zorynto Kiten エコシステム構成図" width="100%" />
</p>

## インストール不要ですぐ試す

- **1件ずつ地図で確かめる**: [Kiten Playground（登録不要）](https://zorynto.com/playground)
- **手元の CSV ファイルを今すぐ一括処理する**: [買い切り CSV 一括処理（Pay-As-You-Go）](https://app.zorynto.com/payg) — 先頭 20 行を無料プレビュー、アカウント登録不要
- **API キーを発行する**: [無料プラン（月 1,000 件まで・クレジットカード不要）](https://app.zorynto.com/signup)

## セキュリティとプライバシー

**入力された住所テキストはディスクに保存しません。** 一括処理時のメモリ上での一時保持や利用メタデータ・決済情報の取り扱いの詳細は、[セキュリティ方針（zorynto.com/security）](https://zorynto.com/security) をご覧ください。
