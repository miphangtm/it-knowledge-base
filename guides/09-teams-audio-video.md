# Teams calls: no audio, microphone or camera

**Applies to:** Microsoft Teams on Windows  **Average fix time:** 5 to 15 minutes  **Category:** Software / Peripherals

## Fix steps
1. **Check the right device is selected:** in a call, click More (...) → Settings → Device settings. Select the correct speaker, microphone and camera, then use **Make a test call**.
2. **Check physical switches:** many headsets have a mute button and laptops often have a camera privacy shutter or a function key that disables the camera.
3. **Check Windows privacy settings:** Settings → Privacy & security → Microphone / Camera. Allow access for apps and for Teams.
4. **Close other apps** that might be using the camera (Zoom, the Camera app, browser tabs).
5. **Unplug and reconnect** USB headsets and docks. Try a different USB port, or connect directly rather than through the dock.
6. **Clear the Teams cache:** quit Teams fully, then delete the contents of `%localappdata%\Packages\MSTeams_8wekyb3d8bbwe\LocalCache\Microsoft\MSTeams` and reopen it.
7. **Update drivers** for the audio and camera devices in Device Manager.

## Escalate if
- The device isn't detected at all on another computer: replace the headset or webcam
- Call quality is poor for many users at once: Network team

## Resolution note template
> No microphone in Teams. Windows privacy setting was blocking microphone access for desktop apps. Enabled it, test call successful.
