# User Guide

This comprehensive guide will help you get the most out of RPVoiceChat's voice communication features.

## Getting Started

### First Launch Setup

When you first launch RPVoiceChat, you'll be guided through the setup process:

1. **Audio Wizard**: Automatically detects and configures your microphone
2. **Voice Testing**: Test your voice levels and audio quality
3. **Keybind Configuration**: Set up your preferred controls

### Basic Controls

**Essential Keybinds**:
- **`;`** - Open voice chat configuration menu
- **`CAPS LOCK`** - Push-to-talk (hold to speak)
- **`Shift + Tab`** - Cycle through voice levels (whisper → normal → shout)
- **`N`** - Toggle mute/unmute
- **`Ctrl + G`** - Open voice groups window

## Voice Communication

### Voice Levels

RPVoiceChat features three distinct voice levels with different ranges:

#### Whisper
- **Range**: 5 blocks (default)
- **Use**: Private conversations, stealth gameplay
- **Volume**: Very quiet, easily missed at distance
- **Best for**: Close-range communication, roleplay scenarios

#### Normal
- **Range**: 15 blocks (default)
- **Use**: Standard conversation
- **Volume**: Moderate, clear at medium distance
- **Best for**: General gameplay communication

#### Shout
- **Range**: 25 blocks (default)
- **Use**: Long-distance communication, emergencies
- **Volume**: Loud, carries far
- **Best for**: Alerting distant players, emergency situations

### Voice Activation Methods

#### Push-to-Talk (PTT)
- **How it works**: Hold `CAPS LOCK` to transmit voice
- **Advantages**: No background noise, precise control
- **Best for**: Noisy environments, professional communication

#### Voice Activity Detection (VAD)
- **How it works**: Automatically transmits when you speak above threshold
- **Advantages**: Hands-free operation, natural conversation
- **Best for**: Quiet environments, casual gameplay

### Voice Groups

Voice groups let you talk with other members at any distance.

- Voice groups must be enabled by an admin or op. They are disabled by default.
- Nearby members of the same groups audio comes through as proximity chat but while out of audible range of others you can hear them with no positional audio.
- You can be in one group at a time. Membership stays between connection and disconnect of the server.

**Note:** Players outside your group can still hear you when they are within your normal voice range. An invite-only group restricts who can join; it does not prevent nearby players from hearing your voice

#### Opening the Voice Groups Window

1. Press **`Ctrl + G`** to open the window or open it through the mod configuration menu with **`;`**.
2. Use the tabs to manage your group:
   - **My group**: View members, the group owner, and online status.
   - **Find a group**: Create a group or browse existing groups.
   - **Invitations**: Accept or decline invitations.

**Tip:** Use **Refresh** if you are waiting for information from the server. Keybinds can be changed in Vintage Story's control settings.

#### Invitations and Group Management

The group owner can manage membership from **My group**:

- **Invite player**: Select an online player and send an invitation.
- **Open → Invite-only**: Restrict joining to invited players.
- **Invite-only → Open**: Allow players to join without an invitation.
- **Remove**: Remove another member from the group.
- **Delete group**: Delete the group and remove all members after confirmation.

Invited players receive a chat notification. Open **Invitations** and choose **Accept** or **Decline** within **100 seconds**. Accepting an invitation to another group leaves your current group.

Any member can choose **Leave group**. If the owner leaves, ownership passes to another member. If the last member leaves, the group is deleted. Disconnecting from the server does not count as leaving the group.


### Audio Quality Settings

#### Microphone Configuration
- **Input Gain**: Amplifies your microphone signal
- **Threshold**: Minimum volume to activate transmission
- **Device Selection**: Choose your preferred microphone

#### Voice Processing
- **Noise Reduction**: Removes background noise using RNNoise
- **Echo Cancellation**: Prevents audio feedback
- **Compression**: Optimizes audio for transmission

## Advanced Features

### Spatial Audio

RPVoiceChat provides realistic 3D audio positioning:

- **Directional Sound**: Hear voices from the correct direction
- **Distance Attenuation**: Volume decreases with distance
- **Wall Muffling**: Audio is muffled through walls and obstacles

### Audio Effects

#### Environmental Effects
- **Muffling**: Realistic sound dampening through materials

#### Voice Effects
- **Cheap Mic Effect**: Simulates low-quality microphone (for megaphone, WIP)

#### Voice Processing
- **Noise Reduction**: Removes background noise using RNNoise

### Communication Tools

#### Telegraph System
- **Wire Networks**: Connect telegraphs with copper wire
- **Morse Code**: Send messages using authentic Morse code
- **Long Distance**: Communicate across large distances
- **Multiple Connections**: Connect multiple telegraphs in networks

#### Bell Systems
- **Church Bells**: Large bells for area-wide alerts
- **Hand Bells**: Portable bells for local communication
- **Call Bells**: Service bells for specific locations

#### Horns and Amplifiers
- **War Horns**: Long-range alert devices
- **Royal Horns**: Medium-range communication
- **Megaphones**: Voice amplification devices

## User Interface

### HUD Elements

#### Voice Level Indicator
- **Visual Feedback**: Shows current voice level
- **Color Coding**: Different colors for each level
- **Range Display**: Shows effective range

#### Player Status
- **Speaking Indicators**: See who is currently talking
- **Mute Status**: Visual indicators for muted players

#### Voice Group Display
- **Group Name**: Shows the name of your current voice group.
- **Member List**: Shows group members, including offline members.
- **Speaking Indicators**: Highlights members and displays **Speaking** while they are transmitting or their voice is playing.
- **HUD Setting**: Follows **Toggle mod HUD** in the Interface tab. Hiding the HUD does not leave your group or stop group voice communication.

#### Audio Meters
- **Input Level**: Shows your microphone input level and amplitude
- **Transmission Indicator**: Visual feedback when transmitting voice
- **Threshold Indicator**: Visual feedback for voice activation

### Configuration Menu

#### Audio Input Tab
- **Device Selection**: Choose microphone
- **Gain Control**: Adjust input amplification
- **Threshold Setting**: Set voice activation level
- **Audio Wizard**: Re-run automatic setup

#### Audio Output Tab
- **Volume Controls**: Adjust voice, block, and item volumes
- **Loopback**: Hear your own voice
- **Mono Mode**: Disable stereo positioning

#### Effects Tab
- **Muffling**: Enable/disable wall muffling
- **Noise Reduction**: Configure background noise removal

#### Interface Tab
- **HUD Display**: Show/hide voice chat interface
- **Minimal Mode**: Simplified interface
- **Player List**: Manage player audio settings

## Best Practices

### For Clear Communication

1. **Use Appropriate Voice Levels**:
   - Whisper for close, private conversations
   - Normal for standard gameplay communication
   - Shout for emergencies or long-distance alerts

2. **Optimize Your Setup**:
   - Run the Audio Wizard for best results
   - Adjust threshold to avoid background noise
   - Use push-to-talk in noisy environments

3. **Manage Audio Quality**:
   - Enable noise reduction if you have background noise
   - Adjust input gain to prevent distortion
   - Test your setup regularly

### For Roleplay

1. **Voice Level Roleplay**:
   - Use whisper for intimate conversations
   - Use normal for casual roleplay
   - Use shout for dramatic moments

2. **Environmental Awareness**:
   - Consider your surroundings when choosing voice level
   - Use appropriate communication tools for the situation
   - Respect other players' audio space

### For Server Administrators

1. **Voice Distance Management**:
   - Adjust voice ranges to match server style
   - Consider server population when setting ranges
   - Use `/rpvc` commands for quick adjustments

2. **Communication Tools**:
   - Enable additional content for rich communication
   - Configure telegraph networks for long-distance communication
   - Set up bell systems for area alerts

## Tips and Tricks

### Voice Communication Tips

1. **Speak Clearly**: Enunciate words for better clarity
2. **Use Appropriate Volume**: Match your voice level to the situation
3. **Wait Your Turn**: Avoid talking over other players
4. **Test Regularly**: Check your setup before important sessions

### Technical Tips

1. **Regular Maintenance**: Re-run Audio Wizard periodically
2. **Backup Settings**: Save your configuration files
3. **Update Regularly**: Keep RPVoiceChat updated
4. **Monitor Performance**: Watch CPU and network usage

### Social Tips

1. **Respect Others**: Be considerate of other players' audio space
2. **Use Appropriate Tools**: Choose the right communication method
3. **Follow Server Rules**: Respect server-specific voice chat rules
4. **Report Issues**: Help improve the mod by reporting problems

## Getting Help

### Self-Help Resources
- **Audio Wizard**: Automatic setup and testing
- **Configuration Menu**: Comprehensive settings
- **Built-in Testing**: Loopback and audio meters

### Community Support
- **GitHub Issues**: Report bugs and request features
- **Discord Community**: Get help from other users
- **Wiki Documentation**: Comprehensive guides and references

### Professional Support
- **Server Administrators**: Contact your server admin for server-specific issues
- **Mod Maintainers**: Reach out to developers for technical problems
- **Vintage Story Support**: General game-related issues

---

*This user guide is designed to help you make the most of RPVoiceChat. For technical issues or advanced configuration, refer to the [Technical Documentation](Technical-Documentation) or [Configuration Guide](Configuration).*