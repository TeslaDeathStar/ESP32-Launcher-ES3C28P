# Cardputer ADV app catalog

The Cardputer ADV build provides two separate sources under **OTA**:

- **OTA List**: the existing M5Stack-compatible catalog.
- **My Store**: this repository's catalog at `catalog/cardputer-adv-apps.json`.

The M5Stack catalog remains available when the custom catalog has no entries or cannot be reached.

## Publish an app

1. Build a firmware image for the **M5Stack Cardputer ADV**. Use an app image that Launcher can install into an app partition, not a factory image that overwrites the launcher and partition table.
2. Publish the `.bin` as a GitHub release asset. The asset URL must be directly downloadable over HTTPS without sign-in.
3. Add an entry to `catalog/cardputer-adv-apps.json` and merge or push the catalog update:

```json
{
  "schema_version": 1,
  "device": "M5Stack Cardputer ADV",
  "apps": [
    {
      "name": "Your app name",
      "version": "1.0.0",
      "author": "Your name",
      "url": "https://github.com/OWNER/REPOSITORY/releases/download/APP-v1.0.0/app.bin"
    }
  ]
}
```

Each entry needs `name` and `url`; `version` and `author` are shown in the details/list. Keep all entries in the top-level `apps` array. Launcher downloads the selected image, then uses its existing install flow.

## Visibility and compatibility

This catalog and the launcher repository are public. Anyone with the catalog URL can read its entries and download linked assets. Only publish firmware that you intend to distribute publicly. The app image must target the Cardputer ADV; an image built for the original Cardputer may not work because its keyboard hardware differs.

The launcher uses M5Launcher code under its existing MIT license. Keep the upstream license and attribution when distributing modified firmware. Each published app must retain its own author's license and notices.
