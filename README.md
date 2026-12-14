# SpartanVR Studio

Stream your own VRM avatar over gameplay in OBS. Use a webcam at your desk or a headset and controllers in SteamVR. One GPU is enough. With a second card, you can choose where Studio renders your avatar.

**[Download for Windows x64 · Alpha 0.1.0](https://github.com/Spartan191/SpartanVR-Studio/releases/download/v0.1.0-alpha.1/SpartanVR-Studio-0.1.0-Windows-x64.zip)** · [Release notes and checksum](https://github.com/Spartan191/SpartanVR-Studio/releases/tag/v0.1.0-alpha.1)

![Nova waving in SpartanVR Studio, with tracking, expression and OBS controls](Studio-preview.png)

## Your first recording

1. **Extract the entire Windows ZIP** and open `SpartanVR Studio.exe`. This portable alpha is unsigned. Use a 64-bit Windows PC with Chrome or Edge installed and a graphics driver that supports WebGL 2.
2. **Try Nova** with **Test motion**, or drop your own self-contained VRM 0.x or 1.0 into the window. Pick Portrait, Waist up or Full body. Click **End test** before using live tracking.
3. **Choose Desktop or SteamVR.** On desktop, turn on Webcam and face forward. In VR, start SteamVR, wake both controllers and use **Recenter in 3s**. For speech animation, enable Microphone and select Auto.
4. In OBS, add a **Browser** source above the game. Leave **Local file** unchecked. Set the width and height to **800** each, match the 30 or 60 FPS target and paste this URL.

   ```text
   http://127.0.0.1:18847/Overlay.html
   ```

5. Click **Start output** in Studio and make a short recording in OBS. The background is transparent. OBS handles microphone audio separately.

## Dual-GPU Mode

Open **Settings → Enable Dual-GPU Mode**, select the **Avatar GPU** and click **Apply & restart Studio**. Check for **Renderer verified**. This changes only Studio’s renderer. Your game and OBS keep their own GPU settings.

Studio starts on the primary adapter by default. If only one GPU is detected, the dual-GPU option stays disabled. If a saved GPU is missing, Studio returns to the primary adapter. Some identical cards cannot be distinguished. Compare performance with a test recording on your own setup.

## Files and privacy

- Models load locally. Use **Remember imported avatar** if you want to keep a copy between sessions. Uncheck it to remove the saved copy.
- The mic, webcam and output start off. Changing avatars stops output. Check your preview before enabling it again.
- The local overlay sends the rendered avatar only. Other programs on the same PC can open it while output is active.
- Use an avatar you have permission to stream. Nova is the included demo. Model terms are embedded in the VRM. Third-party notices and a detailed setup guide are in the Windows package.

## Testing the alpha

Both desktop and SteamVR have been tested on a dual-GPU PC. Feedback from single-GPU setups is especially helpful. If you [report an issue](https://github.com/Spartan191/SpartanVR-Studio/issues), include the Studio version, graphics card, tracking mode, VRM version, what you tried and what happened. Issues are public. Keep private avatars, camera footage and personal file paths out of reports.

This repository hosts downloads and setup instructions. Use the Windows ZIP under **Releases** to run Studio.
