# saju-form

四柱推命プレミアム鑑定書 2027（ご購入者様向け）の入力フォームと、Dodo Payments 審査用の販売ランディングページです。

- 入力フォーム公開URL: https://srp3139-qwer.github.io/saju-form/
- ランディングページ公開URL: https://srp3139-qwer.github.io/saju-form/landing.html
- 送信先: Web3Forms（`https://api.web3forms.com/submit`） → `srp21@naver.com`
- 構成: `index.html`（入力フォーム）、`landing.html`（Dodo Payments 向け販売ページ）、`.nojekyll`
- **GitHub Pages は `gh-pages` ブランチ（ルート）から配信しています。**
  ファイルを変更するときは `main` と `gh-pages` の両方に同じ内容を push してください。

## 購入チャネル別の返金条項（`?channel=`）

入力フォームの STEP 7（ご同意）にある返金・キャンセルの条項は、URL パラメータ `channel` で切り替わります。

- パラメータなし / `?channel=booth` … 「作成開始後の返金は原則としてお受けできません」（BOOTH の商品ページに合わせた既定の記載）
- `?channel=dodo` … 「ご購入から7日以内のご連絡で全額返金いたします（Dodo Payments の販売ページの返金ポリシーに従います）」。あわせて STEP 2 の注文番号照合の案内も「Dodo Payments のご注文者様メールアドレスと照合」に切り替わります。
- いずれの場合も「返金・キャンセルの条件は、ご購入の販売チャネル（BOOTH / Dodo Payments など）ごとに定められており、各販売ページの返金ポリシーに従います」という案内を併記します。
- フォームの送信内容（Web3Forms の「購入チャネル」欄、payload の `purchase_channel`）にも選択されたチャネルが入ります。
