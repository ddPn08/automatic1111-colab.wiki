# 1. セットアップ
## 1.1 リポジトリのクローン
[AUTOMAITC1111/stable-diffusion-webui](https://github.com/AUTOMATIC1111/stable-diffusion-webui) リポジトリをクローンします。

<details>
<summary>
スクリーンショット
</summary>

![image](https://user-images.githubusercontent.com/71378929/208031114-04e9b23c-8d1a-45e4-9d0f-880aac8bee6a.png)
</details>
<br />

`repository_url` を変更することでほかのリポジトリを選択したり、`webui_branch` を指定することで特定のブランチ、コミットを指定できます。
通常、特に変更する必要はありません。

## 1.2 モデルのセットアップ
StableDiffusionモデルのセットアップをします。

<details>
<summary>
スクリーンショット
</summary>

![image](https://user-images.githubusercontent.com/71378929/208033753-51f1805d-b2cb-4631-8971-9bc351f4a1f7.png)
</details>
<br />

### モデルパス変数
|||
|-|-|
|models_path|ckptファイルを保存するディレクトリです。|
|output_path|出力画像を保存するディレクトリです。|
|config_path|コンフィグファイルを保存するディレクトリです。|

### Colab上でモデルをダウンロードしたい場合
Colab上でモデルをダウンロードしたい場合は、`download_if_missing`にチェックを入れて次の手順通りに操作します。

1. モデルをダウンロードするためのURLを取得し、`model_url`にリンクを入力
2. 認証が必要な場合(HuggingFace等でモデルカードの同意が必要なモデル等) は`auth_token` にトークンを入力。
3. 保存時のファイル名を指定したい場合は`model_filename` にファイル名を指定します。

### GoogleDriveを利用する
`mount_google_drive`にチェックを入れることで、モデルや出力画像、コンフィグファイル等をGoogleDrive上に保存することができます。
これにより、ノートブックを一度閉じても、再度モデルをダウンロードしたり出力した画像が消えてしまったりすることがなくなります。

※モデルファイルは容量が大きい場合があります。GoogleDriveの残りの容量に注意してください。

#### 設定項目
|||
|-|-|
|models_path_gdrive|ckptファイルを保存するGoogleDrive上のディレクトリです。|
|output_path_gdrive|出力画像を保存するGoogleDrive上のディレクトリです。|
|config_path_gdrive|コンフィグファイルを保存するGoogleDrive上のディレクトリです。|
|extensions_file_path_gdrive|拡張機能のリストが保存されているテキストファイルを保存するGoogleDrive上のパスです。|