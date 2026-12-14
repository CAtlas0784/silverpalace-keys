# Silver Palace AES Keys

## Usage

To use these AES keys in [FModel](https://fmodel.app/), configure the **AES Endpoint** in your settings:

- **GLOBAL Keys Endpoint:** https://formagGinoo.github.io/silverpalace-keys/global/keys.json
- **CN Keys Endpoint:** https://formagGinoo.github.io/silverpalace-keys/cn/keys.json
- **Expression:** `$['mainKey', 'dynamicKeys']`

1. Make sure **UE Versions** is set to `GAME_SilverPalace` (for now).
2. Go to **Settings → General → Endpoint Configuration → AES**.
3. Input values from above.
4. Click **Test**, then **OK**.
5. Restart FModel or refresh the keys in **Directory → AES** window.
