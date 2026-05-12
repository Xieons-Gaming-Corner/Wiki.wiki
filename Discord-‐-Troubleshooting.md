

# Discord Troubleshooting Tutorials - 

# Clearing the cache from Discord as a troubleshooting method to resolve improperly displaying embeds, or other features. 
> * Clearing the cache from Discord as a troubleshooting method to resolve improperly displaying embeds, or other features. 

## How to clear the Cache from Discord on Windows
1. Close Discord completely (ensure it's not running in the background).
2. Press `Win + R` to open the Run dialog.
3. Type `%appdata%\discord` and press Enter.
4. Locate the following folders:
   - `Cache`
   - `Code Cache`
   - `GPUCache`
5. Delete these folders.
6. Restart Discord.
## How to clear the Cache from Discord on MAC OS
1. Quit Discord entirely.
2. Open Finder and press `Cmd + Shift + G` to open the "Go to Folder" dialog.
3. Type `~/Library/Application Support/discord` and press Enter.
4. Locate the following folders:
   - `Cache`
   - `Code Cache`
   - `GPUCache`
5. Delete these folders.
6. Restart Discord.
## For Future Reference - How to clear the Cache from Discord on Linux OS
1. Close Discord completely.
2. Open your file manager or terminal.
3. Navigate to `~/.config/discord`.
4. Locate the following folders:
   - `Cache`
   - `Code Cache`
   - `GPUCache`
5. Delete these folders.
6. Restart Discord.

# Missing blue arrow issue (send button) on Discord Mobile
Discord’s text input field on your mobile device, despite the keyboard appearing, is a known bug reported by some users. This problem can stem from UI glitches or app-specific issues on mobile, particularly Android or iOS. Since you mentioned not updating the app, it’s possible the current version has a persistent bug or compatibility issue. Here are potential causes and solutions:

**Possible Causes**
- **UI Bug in Discord App**: The send button can disappear due to a glitch, especially in specific text channels or when switching between chats. This has been reported in landscape mode or with certain UI interactions.
- **App Cache or Data Corruption**: Corrupted cache or app data can cause UI elements like the send button to malfunction.
- **Device-Specific Issue**: Certain devices or OS versions may have compatibility issues with the Discord app, especially if it’s an older version.
- **Channel-Specific Glitch**: Some users report the text input field becoming unusable in specific channels, locking them out of typing or sending.
- **Keyboard or Input Method Conflict**: The keyboard might interfere with Discord’s input field, causing the send button to vanish.

**Solutions to Try**
1. **Basic Workarounds**:
   - **Retap the Text Field**: Tap the text input field again to see if the send button reappears.
   - **Switch Chats**: Copy any unsent text, switch to another channel or DM, paste it, and try sending. This can reset the UI.
   - **Clear Unsent Text**: Delete any text in the input field, then try typing again.
   - **Rotate Device**: If in landscape mode, switch to portrait mode, as landscape view can hide the send button.
   - **Close and Reopen App**: Fully close Discord (swipe it out of recent apps) and relaunch it. This resolves many UI glitches.

2. **Clear App Cache**:
   - **On Android**: Go to Settings > Apps > Discord > Storage > Clear Cache (not Clear Data, to avoid logging out).
   - **On iOS**: Clearing cache isn’t directly supported, so try offloading the app (Settings > General > iPhone Storage > Discord > Offload App) and reinstall it without deleting data.
   - Restart Discord after clearing the cache.

3. **Update the App**:
   - Even though you haven’t updated, check for updates in the **App Store** (iOS) or **Google Play Store** (Android). Discord often patches UI bugs in newer versions. For example, a similar issue with the back arrow was fixed in a 2024 update.
   - If hesitant, confirm the current version (Discord > Settings > App Info) and check patch notes on discord.com to see if your version has known issues.

4. **Reinstall the App**:
   - Uninstall Discord, restart the device, and reinstall it from the app store. This fixed the issue for some users by resetting app data.
   - **Note**: You’ll need to log back in, so ensure you have your Discord login credentials (email, password, and 2FA code if enabled).

5. **Check Device and Keyboard Settings**:
   - Ensure the device’s OS is up to date (Settings > Software Update on iOS; Settings > System > System Update on Android).
   - Try switching to a different keyboard (e.g., Gboard, SwiftKey, or the default OS keyboard) to rule out input method conflicts.
   - Verify Discord has necessary permissions (Settings > Apps > Discord > Permissions, especially Storage).

If the issue persists, let us know your device type (Android/iOS, specific model), Discord app version, and whether it happens in all channels or just XGC’s, so we can troubleshoot further! Thanks - Hopefully this helped.
> * Dave/Xieon - XGC Lead 