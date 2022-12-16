# 2 Launch preferences
## Extensions
<details>
<summary>
Screenshot
</summary>

![image](https://user-images.githubusercontent.com/71378929/208038585-f0d1aea9-8a94-4360-91eb-f54f6eb6b3ee.png)
</details>
<br />

Download the extension before starting. Enter the url of the extension in `extensionis`, separated by `,`.  
If `load_extensions_from_gdrive` is enabled, a list of extension links will be appended to `extensions_file_path_gdrive` specified in [Setup#use googledrive](https://github.com/ddPn08/automatic1111-colab/wiki/Setup-|-EN#use-googledrive) and automatically loaded from there on startup.

## Command line arguments
Command line arguments can be specified at startup.  
For more information, see [Automatic1111/stable-diffusion-webui's Wiki](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Command-Line-Arguments -and-Settings#all-command-line-arguments)

## Password Authentication
Prevents WebUI from being used by other users
<details>
<summary>
Screenshot
</summary>

![image](https://user-images.githubusercontent.com/71378929/208040616-8e4d3da2-8791-4029-b908-33d46fb10b0b.png)
</details>
<br />

Check `use_gradio_auth` to enable it. Enter `gradio_auth_username` and `gradio_auth_password` user name and password of your choice.  
You can use them by entering them when you access the WebUI.

## Network configuration
### Using Ngrok
<details>
<summary>
Screenshot
</summary>

![image](https://user-images.githubusercontent.com/71378929/208041661-be6dbdb5-3837-40e3-bcac-e8636903c42d.png)
</details>
<br />

Since Gradio's shared URLs are unstable and slow, we recommend using Ngrok.  
To use it, you need to [sign up](https://ngrok.com/) and [get a token](https://dashboard.ngrok.com/get-started/your-authtoken) for Ngrok.  
Check `use_ngrok`, enter the token you obtained in `ngrok_auth_token`.

### Use Tailscale.
*This is available for external access, but not for access from Colab to the outside.
To use it, you must [sign up](https://login.tailscale.com/login) and [get AuthKey](https://login.tailscale.com/admin/settings/keys) to Tailscale You will need to  
Check the `use_tailscale` checkbox and enter the AuthKey you obtained in the `tailscale_auth_key` field.