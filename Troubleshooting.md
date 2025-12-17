# Troubleshooting

This guide helps you resolve common issues with RPVoiceChat. If you can't find a solution here, check the [GitHub Issues](https://github.com/Ridderrasmus/RPVoiceChat/issues) or contact the maintainers.

## Quick Diagnostics

Before diving into specific issues, try these quick fixes:

1. **Re-run Audio Wizard**: Press `;` → Audio Input tab → "Audio Wizard" button
2. **Check keybinds**: Verify your keybinds in Vintage Story settings (HUD and Interface category)
3. **Restart the game**: Sometimes a simple restart resolves temporary issues
4. **Check game logs**: Look for RPVoiceChat entries in the game logs

## Audio Input Issues

### No Voice Transmission

**Symptoms**: Your microphone isn't picking up voice or others can't hear you.

**Solutions**:
1. **Check microphone permissions**:
   - **Windows**: Settings → Privacy → Microphone → Allow apps to access microphone
   - **macOS**: System Preferences → Security & Privacy → Microphone
   - **Linux**: Check PulseAudio/ALSA permissions

2. **Check microphone sample rate** (common cause):
   - Reduce sample rate to 44,100 Hz, 16-bit
   - **Windows**: Sound Settings → More sound settings → Recording → [Your microphone] → Properties → Advanced → Default Format
   - **macOS**: Audio MIDI Setup → Select microphone → Set Format to 44,100 Hz
   - **Linux**: pavucontrol → Input tab → Set rate to 44,100 Hz

3. **Verify input threshold**:
   - Press `;` to open config menu
   - Go to Audio Input tab
   - Lower the "Input Threshold" slider
   - Test by speaking normally

4. **Check input gain**:
   - Increase "Input Gain" if your voice is too quiet
   - Decrease if causing distortion
   - Use Audio Wizard for automatic calibration

5. **Test microphone**:
   - Enable "Loopback" in Audio Output tab
   - Speak and listen to your own voice
   - Adjust settings until you hear yourself clearly

6. **Re-run Audio Wizard**:
   - Press `;` → Audio Input tab → "Audio Wizard" button
   - This often resolves sample rate and configuration issues

### Wrong Microphone Selected

**Symptoms**: Voice chat uses wrong microphone or no microphone at all.

**Solutions**:
1. **Select correct device**:
   - Press `;` → Audio Input tab
   - Choose your microphone from the dropdown
   - Test with loopback enabled

2. **Check system audio**:
   - Ensure your microphone works in other applications
   - Test in Windows/macOS/Linux sound settings

### MacOS Microphone Access Issues

**Symptoms**: Microphone doesn't work on macOS, or you get errors when trying to use voice chat.

**Cause**: macOS requires explicit microphone permissions. If Vintage Story doesn't have these permissions, the microphone cannot be accessed.

**Solutions**:

#### Solution 1: Grant Permissions Manually

1. Open **System Settings** (Apple menu → System Settings)
2. Go to **Privacy & Security**
3. Select **Microphone** from the list
4. Enable the toggle for **Vintage Story**

If Vintage Story doesn't appear in the list, you may need to launch the game at least once and attempt to use the microphone.

#### Solution 2: Launch via Terminal (Workaround)

If Solution 1 doesn't work, you can launch the game through Terminal, which already has microphone permissions:

1. **Right-click** on the Vintage Story application
2. Select **Show Package Contents**
3. Navigate to the game files
4. Find the Terminal command (looks like a terminal icon, may be named "Vintagestory")
5. **Run the Terminal command** to launch the game
6. When macOS asks for microphone permission for Terminal, click **Allow**
7. The game will inherit Terminal's microphone permissions

**Note**: You may need to check your desktop for the permission popup, as it might not appear in front of the game window.

#### Why This Happens

macOS requires applications to request microphone access explicitly. Since RPVoiceChat is a mod and cannot modify Vintage Story's `Info.plist` file (which would contain the `NSMicrophoneUsageDescription` key), the permission request may not be triggered automatically.

Launching through Terminal works because Terminal already has microphone permissions, and child processes inherit these permissions.

### Additional Notes

- This workaround should continue to work with future mod updates until Apple changes how permissions work
- You can create a shortcut to the Terminal command for easier access
- If you previously denied microphone access, you'll need to reset it in System Settings

## Audio Quality Issues

### Distorted Audio

**Symptoms**: Your voice sounds crackly, robotic, or distorted.

**Solutions**:
1. **Reduce input gain**:
   - Lower "Input Gain" in Audio Input tab
   - Avoid values above 2.0x

2. **Check microphone quality**:
   - Test with a different microphone
   - Ensure microphone isn't damaged

3. **Enable noise reduction**:
   - Go to Effects tab
   - Enable "Noise Reduction" if available
   - Adjust sensitivity and strength

### Background Noise

**Symptoms**: Background noise is transmitted with your voice.

**Solutions**:
1. **Enable noise reduction**:
   - Effects tab → Enable "Noise Reduction"
   - Increase "Denoising Sensitivity"
   - Adjust "Denoising Strength"

2. **Use push-to-talk**:
   - Audio Input tab → Enable "Push-to-Talk"
   - Hold `CAPS LOCK` when speaking

3. **Improve environment**:
   - Move to quieter location
   - Use noise-canceling microphone
   - Close other audio applications

### Echo or Feedback

**Symptoms**: You hear your own voice echoing or feedback loops.

**Solutions**:
1. **Disable loopback**:
   - Audio Output tab → Turn off "Loopback"
   - Only enable for testing purposes

2. **Check audio setup**:
   - Ensure speakers aren't too close to microphone
   - Use headphones instead of speakers
   - Lower speaker volume

## Network Issues

### Connection Problems

**Symptoms**: Can't connect to voice server or frequent disconnections.

**Solutions**:
1. **Check port forwarding**:
   - Default port: 52525
   - Enable UPnP in router settings
   - Or manually forward port 52525

2. **Firewall settings**:
   - Allow Vintage Story through firewall
   - Allow RPVoiceChat if listed separately
   - Check both Windows and router firewalls

3. **Network protocol**:
   - Try different network protocols
   - Server config: `UseCustomNetworkServers = true`
   - Test with UDP vs TCP

4. **Server configuration**:
   - Contact server administrator
   - Check if voice server is running
   - Verify server IP and port settings

### Poor Audio Quality Over Network

**Symptoms**: Audio quality is poor, choppy, or delayed.

**Solutions**:
1. **Check network stability**:
   - Test internet connection speed
   - Check for packet loss
   - Try different network connection

2. **Server bitrate settings**:
   - Server admin can reduce bitrates
   - Normal: 40 kbps, Broadcast: 16 kbps
   - Lower bitrates = less bandwidth usage

3. **Disable audio encoding**:
   - Server command: `/rpvc encodeaudio false`
   - **Warning**: Increases bandwidth usage significantly
   - Only use if audio is severely distorted

## In-Game Issues

### Voice Distance Problems

**Symptoms**: Voice ranges don't match expectations or can't hear nearby players.

**Solutions**:
1. **Check voice levels**:
   - Use `Shift + Tab` to cycle through levels
   - Whisper: 5 blocks, Normal: 15 blocks, Shout: 25 blocks
   - Verify current level in HUD

2. **Server distance settings**:
   - Server admin can adjust ranges:
   - `/rpvc whisper 3` (set whisper to 3 blocks)
   - `/rpvc talk 20` (set normal to 20 blocks)
   - `/rpvc shout 50` (set shout to 50 blocks)

3. **Wall muffling**:
   - Effects tab → Enable "Muffling"
   - Adjust wall thickness weighting: `/rpvc wtw 1.5`

### Player Name Tags

**Symptoms**: Player name tags are hidden or not showing properly.

**Solutions**:
1. **Force name tags**:
   - Server command: `/rpvc forcenametags true`
   - Overrides mods that hide name tags

2. **Check other mods**:
   - Disable mods that modify name tags
   - Check for conflicts with UI mods

### Spectator Audio

**Symptoms**: Can't hear spectators or spectators can't hear players.

**Solutions**:
1. **Enable spectator audio**:
   - Server command: `/rpvc hearspectators true`
   - Allows cross-spectator communication

2. **Check game mode**:
   - Verify spectator mode is active
   - Some servers disable spectator voice chat

## FAQ - Quick Answers

### Q: Push-to-talk doesn't work
**A**: Check that `CAPS LOCK` is bound correctly in Vintage Story keybind settings (HUD and Interface category).

### Q: I can't hear anyone
**A**: Check output volume, ensure you're not muted, verify distance to other players, test with loopback.

### Q: No one can hear me
**A**: Check microphone permissions, input threshold, input gain, and test with loopback enabled.

### Q: Audio is choppy or delayed
**A**: Check network connection, try different protocols, contact server admin about bitrate settings.

### Q: Voice ranges seem wrong
**A**: Check current voice level with `Shift + Tab`, verify server distance settings with `/rpvc info`.

### Q: Configuration menu won't open
**A**: Check that `;` keybind is set correctly, try restarting the game.

### Q: Audio Wizard doesn't work
**A**: Ensure microphone permissions are granted, check that microphone works in other applications.

## Advanced Diagnostics

### Checking Game Logs

1. **Locate log files**:
   - **Windows**: `%APPDATA%\VintagestoryData\Logs\`
   - **macOS**: `~/Library/Application Support/VintagestoryData/Logs/`
   - **Linux**: `~/.config/VintagestoryData/Logs/`

2. **Look for RPVoiceChat entries**:
   - Search for "RPVoiceChat" in log files
   - Look for error messages or warnings
   - Check for audio device initialization issues

### Version Compatibility

1. **Check game version**:
   - RPVoiceChat requires Vintage Story 1.21.5+
   - Update game if necessary

2. **Check mod version**:
   - Current version: 2.3.27
   - Download latest from [mod page](https://mods.vintagestory.at/rpvoicechat)

3. **Check for conflicts**:
   - Disable other mods temporarily
   - Test with only RPVoiceChat enabled

### Performance Issues

1. **High CPU usage**:
   - Disable noise reduction
   - Lower audio quality settings
   - Close other audio applications

2. **Memory issues**:
   - Restart game regularly
   - Check for memory leaks in logs
   - Update audio drivers

## Getting Additional Help

### Community Resources
- **GitHub Issues**: [Report bugs and request features](https://github.com/Ridderrasmus/RPVoiceChat/issues)
- **Discord**: Contact Ridderrasmus on Discord for direct support
- **Vintage Story Forums**: Check community discussions

### Before Asking for Help

1. **Gather information**:
   - Game version and mod version
   - Operating system
   - Error messages from logs
   - Steps to reproduce the issue

2. **Try basic solutions**:
   - Re-run Audio Wizard
   - Restart game
   - Check keybinds
   - Verify microphone permissions

3. **Search existing issues**:
   - Check GitHub Issues for similar problems
   - Search Discord history
   - Look through forum posts

---

*This troubleshooting guide is maintained by the RPVoiceChat community. If you find a solution not listed here, consider contributing to the documentation!*