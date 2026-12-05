# SooLew for LG webOS TV

SooLew is a remote-friendly TV app for browsing movies, dramas, anime, variety shows, short dramas, documentaries, sports, short videos, and 4K titles.

**Latest package:** [Download SooLew v0.8.4](./com.iyfrebuild.tv_0.8.4_all.ipk?raw=1)

This is a test build, not an LG App Store release. It has been tested on one LG webOS TV; other models and versions may behave differently. It connects to a third-party content service, so the availability of titles and playback depends on that service and your region. Account login and VIP playback are not implemented.

## What you need

- An LG webOS TV with internet access and the **Developer Mode** app.
- An [LG Developer account](https://webostv.developer.lge.com/).
- A Windows, macOS, or Linux computer on the same network as the TV.
- [Node.js and npm](https://nodejs.org/en/download) on the computer.
- The SooLew IPK file downloaded from the link above. If GitHub displays a file page, choose **Download raw file**.

## Install on the TV

1. On the TV, open **LG Apps** or **LG Content Store**, search for **Developer Mode**, and install it.
2. Open Developer Mode and sign in with your LG Developer account. Turn on **Dev Mode Status**; the TV will restart.
3. Open Developer Mode again and turn on **Key Server**. Keep the app open and note the TV's IP address and the passphrase shown on the TV.
4. On your computer, open Terminal (macOS/Linux) or PowerShell (Windows). Install the [webOS CLI](https://webostv.developer.lge.com/develop/tools/cli-installation):

   ```sh
   npm install -g @webos-tools/cli
   ```

   If npm reports a permission error, follow [npm's permission guidance](https://docs.npmjs.com/resolving-eacces-permissions-errors-when-installing-packages-globally/).

5. Add your TV:

   ```sh
   ares-setup-device
   ```

   Choose **add**. Enter a name such as `myTV`, the TV's IP address, port `9922`, and SSH user `prisoner`. Save the device.

6. Retrieve the TV's key:

   ```sh
   ares-novacom --device myTV --getkey
   ```

   Enter the case-sensitive passphrase displayed on **your** TV when prompted. Keep the passphrase and SSH key private.

7. Install the IPK, using the actual path where you downloaded it:

   ```sh
   ares-install --device myTV "/path/to/com.iyfrebuild.tv_0.8.4_all.ipk"
   ```

   On macOS or Windows, you can type `ares-install --device myTV ` including the final space, then drag the downloaded IPK into the terminal to insert its path. Press Enter.

8. Open **SooLew** from the TV's Home screen. For connection troubleshooting, see [LG's Developer Mode guide](https://webostv.developer.lge.com/develop/getting-started/developer-mode-app).

## Controls

- Use the remote's arrow keys and OK to browse and select.
- During playback, use Left or Right to seek. Press Down to open the episode selector; choose **下一集** for the next episode when available.
- **观看记录** is watch history. **收藏** is Favorites. Both are stored locally on the TV.

## Important limitations

- Developer Mode is time-limited. While the session is active, extend it in the TV's Developer Mode app. If Developer Mode is disabled, LG removes apps installed through it; local app data such as history and favorites may also be lost. See [LG's guide](https://webostv.developer.lge.com/develop/getting-started/developer-mode-app).
- If the content provider temporarily limits requests, the app can show previously loaded featured titles. The complete list and filters become available when the provider's cooldown ends.
- Favorite update checks run when the app or Favorites page opens and periodically while the app is open; there are no background push notifications.
- 4K content and some titles may require VIP access, which this build does not support.

## Package details

- App ID: `com.iyfrebuild.tv`
- Version: `0.8.4`
- SHA-256: `1cff238bc1006338786c343fc591f9e2430c7404e452b9212439fc131d9be7d1`
