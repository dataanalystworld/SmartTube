# Fire Stick build of SmartTube

This fork changes one thing in SmartTube: the in-app updater reads this
repository's releases instead of the author's. A GitHub Actions workflow
(`.github/workflows/build-release.yml`) checks every day for the newest
upstream version of [yuliskov/SmartTube](https://github.com/yuliskov/SmartTube)
(MIT licence), builds it, signs it with this repository's own key and publishes
it under **Releases**.

## Install on a Fire Stick (Fire OS 7, 32-bit ARM)

1. Settings → My Fire TV → Developer options → allow installs from unknown
   apps for **Downloader**.
2. Install **Downloader** from the Fire Stick app store.
3. In Downloader, open:
   `https://github.com/dataanalystworld/SmartTube/releases/latest/download/SmartTube-fire-stick.apk`
4. Install the APK, then delete the file.

After that, the app offers new releases itself (to check now, use the update
button in the app's About settings). If it does not, repeat step 3. The APK is
signed with the same key every time, so it installs over the old version and
keeps your settings.

## Notes

- Not affiliated with or endorsed by YouTube or the SmartTube author.
- Using third-party YouTube clients may breach YouTube's terms of service.
- If ad blocking stops working, wait for the next upstream release; the workflow
  picks it up automatically (or run it manually from the Actions tab).
