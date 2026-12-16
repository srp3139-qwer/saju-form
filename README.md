# saju-form

四柱推命プレミアム鑑定書 2027（ご購入者様向け）の入力フォームと、Dodo Payments 審査用の販売ランディングページです。

- 入力フォーム公開URL: https://srp3139-qwer.github.io/saju-form/
- ランディングページ公開URL: https://srp3139-qwer.github.io/saju-form/landing.html
- 韓国語入力フォーム公開URL: https://srp3139-qwer.github.io/saju-form/ko.html （근거사주연구소 / タングン用・韓国語・1ページ）
- 送信先: Web3Forms（`https://api.web3forms.com/submit`） → `srp21@naver.com`
- 構成: `index.html`（入力フォーム）、`landing.html`（Dodo Payments 向け販売ページ）、`ko.html`（韓国語入力フォーム）、`.nojekyll`
- **GitHub Pages は `gh-pages` ブランチ（ルート）から配信しています。**
  ファイルを変更するときは `main` と `gh-pages` の両方に同じ内容を push してください。

## 購入チャネル別の返金条項（`?channel=`）

入力フォームの STEP 7（ご同意）にある返金・キャンセルの条項は、URL パラメータ `channel` で切り替わります。

- パラメータなし / `?channel=booth` … 「作成開始後の返金は原則としてお受けできません」（BOOTH の商品ページに合わせた既定の記載）
- `?channel=dodo` … 「ご購入から7日以内のご連絡で全額返金いたします（Dodo Payments の販売ページの返金ポリシーに従います）」。あわせて STEP 2 の注文番号照合の案内も「Dodo Payments のご注文者様メールアドレスと照合」に切り替わります。
- いずれの場合も「返金・キャンセルの条件は、ご購入の販売チャネル（BOOTH / Dodo Payments など）ごとに定められており、各販売ページの返金ポリシーに従います」という案内を併記します。
- フォームの送信内容（Web3Forms の「購入チャネル」欄、payload の `purchase_channel`）にも選択されたチャネルが入ります。

## 韓国語入力フォーム（`ko.html`）

근거사주연구소（タングン／韓国語版）の注文入力フォームです。日本語フォームと同じ Web3Forms キーを使い、通知メールの件名は `[근거사주연구소] 새 주문 — <お名前>` で届きます。

- 1ページ構成（注文番号またはタングンのニックネーム、お名前、メール、性別、生年月日（陽暦／旧暦）、閏月、出生時刻、出生地、同意3件）。
- 送信は JavaScript から JSON POST。成功すると韓国語の「접수되었습니다（受け付けました）」画面に切り替わります。JavaScript が無効な場合は従来の通常 POST（Web3Forms の完了ページ）にフォールバックします。
- 通知メールの本文は韓国語の見出し（주문 구분／이름／이메일／성별／양력・음력／생년월일／윤달／출생시각／출생지／동의／접수 시각）＋生データ JSON（`입력 데이터(JSON)`）。
