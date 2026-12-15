# Silver Palace AES Keys

## Usage

To use these AES keys in [FModel](https://fmodel.app/), configure the **AES Endpoint** in your settings:

- **GLOBAL Keys Endpoint:** https://formagGinoo.github.io/silverpalace-keys/global/keys.json
- **CN Keys Endpoint:** https://formagGinoo.github.io/silverpalace-keys/cn/keys.json
- **Expression:** `$['mainKey', 'dynamicKeys']`

1. Make sure **UE Versions** is set to `GAME_SilverPalace`.
2. Go to **Settings → General → Endpoint Configuration → AES**.
3. Input values from above. If you play with chinese version of the game use **CN Keys Endpoint**, else **GLOBAL Keys Endpoint**.
4. Click **Test**, then **OK**.
5. Restart FModel or refresh the keys in **Directory → AES** window.

<img width="964" height="675" alt="image" src="https://github.com/user-attachments/assets/5b16e987-d48f-48cb-8358-5a0299c07531" />
