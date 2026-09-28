# Server Administration

This page documents all available server configurations for RPVoiceChat. The configuration file is located in the `ModConfig/RPVoiceChat`. The file is called `rpvoicechat-server.json`.

## Table of Contents

- [Network Settings](#network-settings)
- [Features](#features)
- [Audio Performance Settings](#audio-performance-settings)
- [Codec Settings](#codec-settings)
- [Communication Systems](#communication-systems)
- [Sound Emitting Objects Range](#sound-emitting-objects-range)
- [Complete Configuration Example](#complete-configuration-example)
- [Configuration Validation](#configuration-validation)
- [Important Notes](#important-notes)
- [In-Game Configuration Commands](#in-game-configuration-commands)

## Network Settings

### `ServerPort`

**Type:** `int`  
**Default Value:** `52525`  
**Description:** Port used for voice communication networking. Make sure this port is open in your firewall and configured for port forwarding if necessary.

**Example:**

```json
{
  "ServerPort": 52525
}
```

### `ServerIP`

**Type:** `string` (nullable)  
**Default Value:** `null`  
**Description:** IP address for clients to connect to. Leave this value as `null` for normal use. Only set an IP address if you are playing through LAN, in which case use your private network address (e.g., `"192.168.1.100"`).

**Example:**

```json
{
  "ServerIP": null
}
```

**For LAN network:**

```json
{
  "ServerIP": "192.168.1.100"
}
```

### `UseCustomNetworkServers`

**Type:** `bool`  
**Default Value:** `false`  
**Description:** Can be used to enable UDP and CustomTCP transports. As of v2.3.4, NativeTCP is unaffected by lag so there is little to no benefits from running custom servers. It is recommended to leave this value as `false`.

**Example:**

```json
{
  "UseCustomNetworkServers": false
}
```

### `ManualPortForwarding`

**Type:** `bool`  
**Default Value:** `false`  
**Description:** Determines whether the mod should skip port forwarding with UPnP and assume that ports are open. **Setting this to true means that you take full responsibility for opening ports and if they are not open, the mod will work incorrectly.**

**Example:**

```json
{
  "ManualPortForwarding": false
}
```

### `MaxConnectionAttempts`

**Type:** `int`  
**Default Value:** `5`  
**Description:** Maximum number of connection attempts a client can make before giving up.

**Example:**

```json
{
  "MaxConnectionAttempts": 5
}
```

## Features

### `AdditionalContent`

**Type:** `bool`  
**Default Value:** `true`  
**Description:** Enables or disables additional modded content (bells, horns, etc.). If disabled, only basic voice chat features are available.

**Example:**

```json
{
  "AdditionalContent": true
}
```

### `TechnologyContent`

**Type:** `bool`  
**Default Value:** `true`  
**Description:** Enables or disables RPVoiceChat technology content (telegraph, telephone, radio, speakers, and related communication devices). Older configs may still use `TelegraphContent`; it is kept as a backward-compatible alias and maps to this setting.

**Example:**

```json
{
  "TechnologyContent": true
}
```

### `VoiceGroupsEnabled`

**Type:** `bool`  
**Default Value:** `false`  
**Description:** Enables or disables voice groups. When enabled, players can create or join groups and hear other members at any distance. Normal proximity voice chat remains available, and nearby players outside the group can still hear the speaker. Voice groups can be enabled independently of `AdditionalContent` and `TechnologyContent`.

**Example:**

```json
{
  "VoiceGroupsEnabled": true
}
```

**Note:** Disabling voice groups stops group commands and group voice delivery. Saved groups and memberships are kept and become available again when the feature is enabled.

## Audio Performance Settings

### `MaxAudioGain`

**Type:** `float`  
**Default Value:** `2.0`  
**Valid Range:** `0.1` to `10.0`  
**Description:** Maximum audio gain applied to audio signals. Higher values increase the maximum volume but may cause distortion. Values that are too high can damage players' ears.

**Example:**

```json
{
  "MaxAudioGain": 2.0
}
```

### `MaxVolumeLimit`

**Type:** `float`  
**Default Value:** `0.8`  
**Valid Range:** `0.1` to `1.0`  
**Description:** Maximum volume limit for all sounds. This value helps protect players from overly loud sounds. A value of `1.0` means no limitation, while `0.8` limits volume to 80% of maximum.

**Example:**

```json
{
  "MaxVolumeLimit": 0.8
}
```

### `GridCellSizeBlocks`

**Type:** `int` (in blocks)  
**Default Value:** `64`  
**Valid Range:** `8` to `512` (must be a power of two)  
**Description:** Cell size used by the server voice routing grid when finding nearby listeners. Larger values reduce grid overhead but make proximity queries coarser; smaller values are more precise but cost more CPU. Non-power-of-two values are rounded up to the next valid power of two.

**Example:**

```json
{
  "GridCellSizeBlocks": 64
}
```

## Codec Settings

### `NormalBitrate`

**Type:** `int` (in bits per second)  
**Default Value:** `40960` (40 kbps)  
**Valid Range:** `8192` (8 kbps) to `131072` (128 kbps)  
**Description:** Bitrate used for normal voice communication. Higher bitrates improve audio quality but increase bandwidth usage. The bitrate is specified in bits per second (multiply by 1024 to get kilobits per second).

**Example:**

```json
{
  "NormalBitrate": 40960
}
```

**Note:** `40960` = 40 kbps, `8192` = 8 kbps, `131072` = 128 kbps

### `BroadcastBitrate`

**Type:** `int` (in bits per second)  
**Default Value:** `16384` (16 kbps)  
**Valid Range:** `4096` (4 kbps) to `65536` (64 kbps)  
**Description:** Bitrate used for broadcast transmissions. Generally lower than normal bitrate to save bandwidth when broadcasting to multiple players.

**Example:**

```json
{
  "BroadcastBitrate": 16384
}
```

**Note:** `16384` = 16 kbps, `4096` = 4 kbps, `65536` = 64 kbps

## Communication Systems

### `TelegraphMaxConnectionDistance`

**Type:** `int` (in blocks)  
**Default Value:** `20`  
**Valid Range:** `5` to `100`  
**Description:** Maximum distance in blocks between two telegraph nodes for them to be connected. Increasing this value allows connections over longer distances.

**Example:**

```json
{
  "TelegraphMaxConnectionDistance": 20
}
```

### `TelegraphMaxConnectionsPerNode`

**Type:** `int`  
**Default Value:** `4`  
**Valid Range:** `1` to `10`  
**Description:** Maximum number of connections a telegraph node can have. This limits network complexity and helps maintain performance.

**Example:**

```json
{
  "TelegraphMaxConnectionsPerNode": 4
}
```

### `TelegraphMaxMessageLength`

**Type:** `int` (in characters)  
**Default Value:** `100`  
**Valid Range:** `10` to `1000`  
**Description:** Maximum length of a telegraph message in characters. Longer messages are automatically truncated.

**Example:**

```json
{
  "TelegraphMaxMessageLength": 100
}
```

### `TelegraphMinDelayBetweenKeysMs`

**Type:** `int` (in milliseconds)  
**Default Value:** `200`  
**Description:** Soft mode only (`TelegraphGenuineMorseCharacters` = `false`). Minimum delay between two Latin telegraph key presses in milliseconds. This delay prevents spam and keeps typed messages readable. Ignored in hardcore Morse mode (hold-input pacing uses `TelegraphMorseKeyThresholdMs` instead).

**Example:**

```json
{
  "TelegraphMinDelayBetweenKeysMs": 200
}
```

### `TelegraphGenuineMorseCharacters`

**Type:** `bool`  
**Default Value:** `false`  
**Description:** Enables "hardcore Morse mode" for the telegraph system.

- **Soft mode (`false`):** players type Latin letters; anti-spam delay is `TelegraphMinDelayBetweenKeysMs`. Displays and printers show Latin text.
- **Hardcore mode (`true`):** the sender keys Morse by holding any key — short hold = `.` (dot), long hold = `-` (dash). The threshold is `TelegraphMorseKeyThresholdMs`. After enough silence (~3× that threshold), the current Morse letter is decoded and sent as **one Latin character** on the network. GUIs and printers show Morse (`.` / `-`) instead of letters.

Network packets remain Latin either way; only input and display change in hardcore mode.

**Example:**

```json
{
  "TelegraphGenuineMorseCharacters": false
}
```

**Note:** Players need Morse knowledge to send and read messages in hardcore mode, even though the wire still carries Latin characters.

### `TelegraphMorseKeyThresholdMs`

**Type:** `int` (in milliseconds)  
**Default Value:** `200`  
**Valid Range:** `50` to `1000`  
**Description:** Hardcore Morse only (`TelegraphGenuineMorseCharacters` = `true`). Key-hold duration threshold in milliseconds: press shorter than this value = dot (`.`); longer or equal = dash (`-`). Letter commit uses about **3×** this value of silence after the last key-up. Does not replace `TelegraphMinDelayBetweenKeysMs` in soft mode.

**Example:**

```json
{
  "TelegraphMorseKeyThresholdMs": 200
}
```

### `TelegraphMessageDeletionDelaySeconds`

**Type:** `int` (in seconds)  
**Default Value:** `10`  
**Valid Range:** `1` to `300`  
**Description:** Delay in seconds before a received telegraph message is automatically deleted. If a printer is connected, the message will be printed before deletion.

**Example:**

```json
{
  "TelegraphMessageDeletionDelaySeconds": 10
}
```

### `BellRingCooldownSeconds`

**Type:** `double` (in seconds)  
**Default Value:** `1.5`  
**Valid Range:** `0.1` to `10.0`  
**Description:** Cooldown time in seconds between two bell rings. This prevents spam ringing and adds realism to the system.

**Example:**

```json
{
  "BellRingCooldownSeconds": 1.5
}
```

### `TelegraphNetworkMinPowerPercent`

**Type:** `int` (percent)  
**Default Value:** `10`  
**Valid Range:** `0` to `100`  
**Description:** Minimum mechanical power (as a percentage) required for telegraph networks to operate.

**Example:**

```json
{
  "TelegraphNetworkMinPowerPercent": 10
}
```

### `TelegraphNetworkMaxEndpoints`

**Type:** `int`  
**Default Value:** `8`  
**Valid Range:** `1` to `256`  
**Description:** Maximum number of endpoints allowed on a single telegraph network component.

**Example:**

```json
{
  "TelegraphNetworkMaxEndpoints": 8
}
```

### `TelephoneNetworkMinPowerPercent`

**Type:** `int` (percent)  
**Default Value:** `25`  
**Valid Range:** `0` to `100`  
**Description:** Minimum mechanical power (as a percentage) required for telephone networks to operate.

**Example:**

```json
{
  "TelephoneNetworkMinPowerPercent": 25
}
```

### `TelephoneNetworkMaxEndpoints`

**Type:** `int`  
**Default Value:** `16`  
**Valid Range:** `1` to `256`  
**Description:** Maximum number of endpoints allowed on a single telephone network component.

**Example:**

```json
{
  "TelephoneNetworkMaxEndpoints": 16
}
```

### `TelephoneBroadcastMaxSpeakers`

**Type:** `int`  
**Default Value:** `8`  
**Valid Range:** `1` to `64`  
**Description:** Maximum number of wired speakers that can receive a telephone PA-style broadcast from one handset on the same wired graph.

**Example:**

```json
{
  "TelephoneBroadcastMaxSpeakers": 8
}
```

### `RadioNetworkMinPowerPercent`

**Type:** `int` (percent)  
**Default Value:** `50`  
**Valid Range:** `0` to `100`  
**Description:** Minimum mechanical power (as a percentage) required for radio transmitters to go on air / transmit RF.

**Example:**

```json
{
  "RadioNetworkMinPowerPercent": 50
}
```

### `RadioNetworkMaxEndpoints`

**Type:** `int`  
**Default Value:** `16`  
**Valid Range:** `1` to `256`  
**Description:** Maximum number of endpoints allowed on a single radio network component.

**Example:**

```json
{
  "RadioNetworkMaxEndpoints": 16
}
```

### `RadioEmitterBaseRangeBlocks`

**Type:** `int` (in blocks)  
**Default Value:** `100`  
**Valid Range:** `1` to `10000`  
**Description:** Base wireless transmission range of a powered radio emitter before antenna bonuses are applied.

**Example:**

```json
{
  "RadioEmitterBaseRangeBlocks": 100
}
```

### `RadioAntennaPartRangeBonusBlocks`

**Type:** `int` (in blocks)  
**Default Value:** `50`  
**Valid Range:** `0` to `10000`  
**Description:** Extra wireless range added per antenna segment stacked on a radio emitter. Effective range is roughly `RadioEmitterBaseRangeBlocks + (antennaPartCount x RadioAntennaPartRangeBonusBlocks)`.

**Example:**

```json
{
  "RadioAntennaPartRangeBonusBlocks": 50
}
```

### `RadioMicrophoneCaptureDistance`

**Type:** `int` (in blocks)  
**Default Value:** `2`  
**Valid Range:** `1` to `1000`  
**Description:** Capture / interaction distance related to radio microphone usage.

**Example:**

```json
{
  "RadioMicrophoneCaptureDistance": 2
}
```

### `RadioTalkieRangeBlocks`

**Type:** `int` (in blocks)  
**Default Value:** `32`  
**Valid Range:** `1` to `1000`  
**Description:** Wireless range of the handheld radio talkie.

**Example:**

```json
{
  "RadioTalkieRangeBlocks": 32
}
```

### `RadioReceiverRangeBlocks`

**Type:** `int` (in blocks)  
**Default Value:** `64`  
**Valid Range:** `1` to `10000`  
**Description:** Local audible / playback range around a tuned radio receiver when it receives an RF program.

**Example:**

```json
{
  "RadioReceiverRangeBlocks": 64
}
```

### `RadioReceiverMaxWiredSpeakers`

**Type:** `int`  
**Default Value:** `4`  
**Valid Range:** `1` to `64`  
**Description:** Maximum number of wired speakers that can be connected to a radio receiver for local playback expansion.

**Example:**

```json
{
  "RadioReceiverMaxWiredSpeakers": 4
}
```

## Sound Emitting Objects Range

These settings control the audible distance of each type of sound-emitting object in the mod. Distances are in blocks and all values must be between `1` and `1000`.

### `HandbellAudibleDistance`

**Type:** `int` (in blocks)  
**Default Value:** `16`  
**Valid Range:** `1` to `1000`  
**Description:** Maximum audible distance of a handbell in blocks.

**Example:**

```json
{
  "HandbellAudibleDistance": 16
}
```

### `CallbellAudibleDistance`

**Type:** `int` (in blocks)  
**Default Value:** `16`  
**Valid Range:** `1` to `1000`  
**Description:** Maximum audible distance of a callbell in blocks.

**Example:**

```json
{
  "CallbellAudibleDistance": 16
}
```

### `RoyalhornAudibleDistance`

**Type:** `int` (in blocks)  
**Default Value:** `72`  
**Valid Range:** `1` to `1000`  
**Description:** Maximum audible distance of a royal horn in blocks.

**Example:**

```json
{
  "RoyalhornAudibleDistance": 72
}
```

### `WarhornAudibleDistance`

**Type:** `int` (in blocks)  
**Default Value:** `128`  
**Valid Range:** `1` to `1000`  
**Description:** Maximum audible distance of a warhorn in blocks.

**Example:**

```json
{
  "WarhornAudibleDistance": 128
}
```

### `CarillonbellAudibleDistance`

**Type:** `int` (in blocks)  
**Default Value:** `256`  
**Valid Range:** `1` to `1000`  
**Description:** Maximum audible distance of a carillon bell in blocks.

**Example:**

```json
{
  "CarillonbellAudibleDistance": 256
}
```

### `ChurchbellAudibleDistance`

**Type:** `int` (in blocks)  
**Default Value:** `832`  
**Valid Range:** `1` to `1000`  
**Description:** Maximum audible distance of a church bell in blocks. This is the largest range of all sound-emitting objects.

**Example:**

```json
{
  "ChurchbellAudibleDistance": 832
}
```

### `MegaphoneAudibleDistance`

**Type:** `int` (in blocks)  
**Default Value:** `125`  
**Valid Range:** `1` to `1000`  
**Description:** Maximum audible distance of a megaphone in blocks.

**Example:**

```json
{
  "MegaphoneAudibleDistance": 125
}
```

### `TelephoneAudibleDistance`

**Type:** `int` (in blocks)  
**Default Value:** `2`  
**Valid Range:** `1` to `1000`  
**Description:** Maximum audible distance of a telephone endpoint in blocks.

**Example:**

```json
{
  "TelephoneAudibleDistance": 2
}
```

### `SpeakerAudibleDistance`

**Type:** `int` (in blocks)  
**Default Value:** `30`  
**Valid Range:** `1` to `1000`  
**Description:** Maximum audible distance of a wired speaker in blocks.

**Example:**

```json
{
  "SpeakerAudibleDistance": 30
}
```

### `NametagFallbackRenderRange`

**Type:** `int` (in blocks)  
**Default Value:** `99`  
**Valid Range:** `1` to `1000`  
**Description:** Fallback nametag render distance used when `/rpvc useNametagDynamicRange` is disabled.

**Example:**

```json
{
  "NametagFallbackRenderRange": 99
}
```

## Complete Configuration Example

Here is an example of a complete `rpvoicechat-server.json` file with all default values:

```json
{
  "ServerPort": 52525,
  "ServerIP": null,
  "UseCustomNetworkServers": false,
  "ManualPortForwarding": false,
  "MaxConnectionAttempts": 5,
  "AdditionalContent": true,
  "TechnologyContent": true,
  "VoiceGroupsEnabled": false,
  "MaxAudioGain": 2.0,
  "MaxVolumeLimit": 0.8,
  "GridCellSizeBlocks": 64,
  "NormalBitrate": 40960,
  "BroadcastBitrate": 16384,
  "TelegraphMaxConnectionDistance": 20,
  "TelegraphMaxConnectionsPerNode": 4,
  "TelegraphMaxMessageLength": 100,
  "TelegraphMinDelayBetweenKeysMs": 200,
  "TelegraphMorseKeyThresholdMs": 200,
  "BellRingCooldownSeconds": 1.5,
  "TelegraphGenuineMorseCharacters": false,
  "TelegraphMessageDeletionDelaySeconds": 10,
  "TelegraphNetworkMinPowerPercent": 10,
  "TelegraphNetworkMaxEndpoints": 8,
  "TelephoneNetworkMinPowerPercent": 25,
  "TelephoneNetworkMaxEndpoints": 16,
  "TelephoneBroadcastMaxSpeakers": 8,
  "RadioNetworkMinPowerPercent": 50,
  "RadioNetworkMaxEndpoints": 16,
  "RadioEmitterBaseRangeBlocks": 100,
  "RadioAntennaPartRangeBonusBlocks": 50,
  "RadioMicrophoneCaptureDistance": 2,
  "RadioTalkieRangeBlocks": 32,
  "RadioReceiverRangeBlocks": 64,
  "RadioReceiverMaxWiredSpeakers": 4,
  "HandbellAudibleDistance": 16,
  "CallbellAudibleDistance": 16,
  "RoyalhornAudibleDistance": 72,
  "WarhornAudibleDistance": 128,
  "CarillonbellAudibleDistance": 256,
  "ChurchbellAudibleDistance": 832,
  "MegaphoneAudibleDistance": 125,
  "TelephoneAudibleDistance": 2,
  "SpeakerAudibleDistance": 30,
  "NametagFallbackRenderRange": 99
}
```

## Configuration Validation

The mod automatically validates all configuration values on startup. If a value is outside its valid range, it will be automatically reset to its default value and a warning will be logged in the server logs. `GridCellSizeBlocks` must also be a power of two; otherwise it is adjusted to the next valid value.

## Important Notes

- **Configuration Changes**: After modifying the `rpvoicechat-server.json` file, you must restart the server for changes to take effect.
- **Port Forwarding**: If you are using a dedicated server, make sure the port defined in `ServerPort` is open in your firewall and configured for port forwarding on your router. This mainly matters when `UseCustomNetworkServers` is `true`.
- **Performance**: Bitrate settings (`NormalBitrate` and `BroadcastBitrate`) directly affect bandwidth usage. Higher values improve quality but increase bandwidth consumption.
- **Hardcore Morse Mode**: With `TelegraphGenuineMorseCharacters` enabled, players hold keys to send dots/dashes (`TelegraphMorseKeyThresholdMs`) and read Morse on displays/printers. Soft mode still uses Latin typing with `TelegraphMinDelayBetweenKeysMs`. The network always carries Latin characters.
- **Radio HLS / FFmpeg**: Mixing-console HLS playback is decoded on the **server**. FFmpeg is resolved in this order: bundled binary in `Lib/ffmpeg/{win|linux|osx}/`, auto-download cache in `Lib/ffmpeg/auto/`, then system `PATH`. Dedicated servers need outbound internet (for auto-download and/or the HLS URL) and write access to the mod folder unless FFmpeg is already available.
- **Legacy alias**: `TelegraphContent` still works in old config files and maps to `TechnologyContent`. Prefer `TechnologyContent` in new configs.

## In-Game Configuration Commands

In addition to configurations in the JSON file, you can use the `/rpvc [command]` command to access world-specific settings:

### Voice distances

- **`/rpvc shout [distance]`** - Sets shout distance in blocks (default: 25)
- **`/rpvc talk [distance]`** - Sets talk distance in blocks (default: 15)
- **`/rpvc whisper [distance]`** - Sets whisper distance in blocks (default: 5)
- **`/rpvc reset`** - Resets audio distances to default settings
- **`/rpvc info`** - Displays current audio distances and states of toggles

### Toggles

- **`/rpvc playerNametagTargetedOnly [true/false]`** - Sets the default player nametag mode (default: `true`).
  - `true`: nametags are only visible while targeting a player
  - `false`: nametags are always visible
- **`/rpvc forceSpeakerNametag [true/false]`** - Toggles whether speaking players are revealed by nametags (default: `true`). This is mostly useful when `playerNametagTargetedOnly` is enabled; if nametags are always visible, it has no practical effect.
- **`/rpvc useNametagDynamicRange [true/false]`** - Toggles nametag render distance behavior (default: `true`).
  - `true`: nametag distance follows `/rpvc whisper`, `/rpvc talk`, and `/rpvc shout`
  - `false`: uses RPVoiceChat fallback render range (`99` blocks by default)
- **`/rpvc encodeAudio [true/false]`** - Enables or disables audio encoding (default: `true`). **Warning:** Disabling this will drastically increase bandwidth usage. Encoding reduces bandwidth but may affect quality or create artifacts.
- **`/rpvc hearSpectators [true/false]`** - Whether non-spectator players can hear spectators (default: `true`). If `false`, only spectators hear other spectators.

**Note:** Nametag toggle changes are synchronized to connected clients and apply immediately in-game.

### Voice groups

Voice groups are disabled by default. Administrators with the `controlserver` privilege can enable or disable them while the server is running:

- **`/rpvc voicegroups true`** - Enable voice groups.
- **`/rpvc voicegroups false`** - Disable voice groups.

These changes apply immediately and are saved to `ModConfig/RPVoiceChat/rpvoicechat-server.json`. Editing the JSON file directly requires a server restart.

Administrators can also use the voice groups window:

1. Press **`Ctrl + G`**, or open **`;`** → **Voice groups** → **Manage voice groups**.
2. If groups are disabled, click **Enable voice groups on server**.
3. To disable them, open **Find a group** and click **Disable voice groups on server**, then confirm.

### Voice bans

- **`/rpvc voiceBan [player]`** - Bans a player from voice chat. Banned players cannot be heard by anyone.
- **`/rpvc voiceUnban [player]`** - Unbans a player from voice chat.
- **`/rpvc voiceBanList`** - Lists all players currently voice banned.

### Announcements

- **`/rpvc announce Title | Message | [duration] | [glass]`** - Displays an announcement to all connected players.
  - **Title** and **Message** are required; use `|` as separator.
  - **Duration** (optional): display time in seconds (default: 5).
  - **glass** (optional): use a semi-transparent background instead of the solid one.
  - Example: `/rpvc announce Server Restart | Save in 5 minutes | 10 | glass`

---

_For any questions or issues, please check the [Troubleshooting](Troubleshooting) page or create an issue on [GitHub](https://github.com/Ridderrasmus/RPVoiceChat/issues)._
