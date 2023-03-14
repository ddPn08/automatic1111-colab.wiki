# データディレクトリについて
このノートブックは特定の構造をしたデータディレクトリを使用して、モデルのロードや画像の保存等を行います。
GoogleDriveを使用しない場合は`/content/data`、使用する場合は`/content/drive/MyDrive/AI/automatic1111`を使用します。

GoogleDriveをマウントした場合、`data_dir`に`data_dir_gdrive`がリンクされます。`data_dir`にGoogleDrive内のフォルダを指定しないでください。

<br />

## ディレクトリ構造
```
.
├── config
│   ├── styles.csv
│   ├── artists.csv
│   ├── config.json
│   └── ui-config.json
├── models
│   ├── Stable-diffusion
│   ├── VAE
│   ├── hypernetworks
│   ├── Lora
│   ├── embeddings
│   └── その他...
├── conda-env
└── outputs
```

### config
#### config.json
AUTOMATIC1111 WebUIの構成ファイルです。
<br />

#### ui-config.json
AUTOMATIC1111 WebUIのUI構成ファイルです。
<br />

---

### models
AUTOMATIC1111 WebUIのmodelsディレクトリにリンクします。  
https://github.com/AUTOMATIC1111/stable-diffusion-webui/tree/master/models

#### Stable-diffusion
モデルのチェックポイント(`ckpt`ファイル)を配置する場所です。
<br />

#### VAE
VAEファイルを配置する場所です。
<br />

#### hypernetworks
hypernetworkファイルを配置する場所です。
<br />

#### Lora
loraファイルを配置する場所です。
<br />

#### embeddings
embeddingファイルを配置する場所です。  
※`stable-diffusion-webui/embeddings`にリンクします。
<br />

---

### conda-env
ファストセットアップ機能を利用する際に、anacondaの環境ディレクトリを保存する場所です。(GoogleDriveのみ)

※GoogleDriveの容量を3-4GB使用します。

---

### outputs
生成した画像ファイルを保存する場所です。