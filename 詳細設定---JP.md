# 2 詳細設定
## Extensions
<details>
<summary>
スクリーンショット
</summary>

![image](https://user-images.githubusercontent.com/71378929/208038585-f0d1aea9-8a94-4360-91eb-f54f6eb6b3ee.png)
</details>
<br />

起動前に拡張機能をダウンロードします。`extensionis`に拡張機能のurlを`,`で区切って入力します。  
`load_extensions_from_gdrive`が有効な場合、[セットアップ#googledriveを利用する](/ddPn08/automatic1111-colab/wiki/Setup---JP#googledriveを利用する)で指定した`extensions_file_path_gdrive`に拡張機能のリンクのリストが追記され、起動時にそちらから自動で読み込まれます。

## コマンドライン引数
起動時のコマンドライン引数を指定できます。  
詳細は[Automatic1111/stable-diffusion-webuiのWiki](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Command-Line-Arguments-and-Settings#all-command-line-arguments)から

## パスワード認証
WebUIが他のユーザーによって使用されないようにします
<details>
<summary>
スクリーンショット
</summary>

![image](https://user-images.githubusercontent.com/71378929/208040616-8e4d3da2-8791-4029-b908-33d46fb10b0b.png)
</details>
<br />

`use_gradio_auth`にチェックを入れると有効になります。`gradio_auth_username`と`gradio_auth_password`好きなユーザー名とパスワードを入力してください。  
WebUIにアクセスした際にそれらを入力することで利用できます。

## ネットワーク設定
### Ngrokを利用する
<details>
<summary>
スクリーンショット
</summary>

![image](https://user-images.githubusercontent.com/71378929/208041661-be6dbdb5-3837-40e3-bcac-e8636903c42d.png)
</details>
<br />

Gradio純正の共有URLは不安定かつ低速なため、Ngrokを利用することをお勧めします。  
これを使用するには、Ngrokに[サインアップ](https://ngrok.com/)して[トークンを取得](https://dashboard.ngrok.com/get-started/your-authtoken)する必要があります。  
`use_ngrok`にチェックを入れて、`ngrok_auth_token` に取得したトークンを入力、`ngrok_region`は日本の場合jpを選択します。

### Tailscaleを利用する
※外部からのアクセスには対応しますが、Colabから外部へのアクセスには利用できません。
これを使用するには、Tailscaleに[サインアップ](https://login.tailscale.com/login)して[AuthKeyを取得](https://login.tailscale.com/admin/settings/keys)する必要があります。  
`use_tailscale`にチェックを入れて、`tailscale_auth_key`に取得したAuthKeyを入力してください。