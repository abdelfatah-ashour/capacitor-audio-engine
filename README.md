# Capacitor Audio Engine 🎙️

**An audio recorder and audio player plugin for Capacitor and Ionic apps on iOS and Android.** Record voice or other microphone audio to M4A/AAC with pause and resume, show live waveform levels, trim audio files, and play tracks or playlists.

> 💡 **Note:** This plugin is designed for native mobile platforms (Android and iOS). Web platform is not supported.

## ⚡ Quick Start

```bash
npm install capacitor-audio-engine
npx cap sync
```

```typescript
import { CapacitorAudioEngine } from 'capacitor-audio-engine';

const { granted } = await CapacitorAudioEngine.requestPermissionMicrophone();

if (granted) {
  // Record
  await CapacitorAudioEngine.startRecording({ path: '/recordings/note.m4a' });
  await CapacitorAudioEngine.pauseRecording();
  await CapacitorAudioEngine.resumeRecording();
  const file = await CapacitorAudioEngine.stopRecording();

  // Play it back
  await CapacitorAudioEngine.preloadTracks({ tracks: [file.uri] });
  await CapacitorAudioEngine.playTrack();
}
```

The microphone permission must be declared first: see [Installation](#-installation).

## 📋 Overview of Methods and Types

### Methods

| Method Name                                                                | Description                                             |
| -------------------------------------------------------------------------- | ------------------------------------------------------- |
| [`checkPermissions`](#checkpermissions)                                    | Check all audio-related permissions.                    |
| [`checkPermissionMicrophone`](#checkpermissionmicrophone)                  | Check microphone permission.                            |
| [`checkPermissionNotifications`](#checkpermissionnotifications)            | Check notification permission.                          |
| [`requestPermissions`](#requestpermissionsoptions)                         | Request all permissions with optional configuration.    |
| [`requestPermissionMicrophone`](#requestpermissionmicrophoneoptions)       | Request microphone permission only.                     |
| [`requestPermissionNotifications`](#requestpermissionnotificationsoptions) | Request notification permission only.                   |
| [`openSettings`](#opensettings)                                            | Open device settings for manual permission management.  |
| [`startRecording`](#startrecordingoptions)                                 | Start recording with specified output path.             |
| [`stopRecording`](#stoprecording)                                          | Stop recording and get file information.                |
| [`pauseRecording`](#pauserecording)                                        | Pause the current recording.                            |
| [`resumeRecording`](#resumerecording)                                      | Resume a paused recording.                              |
| [`resetRecording`](#resetrecording)                                        | Reset the current recording session without finalizing. |
| [`getRecordingStatus`](#getrecordingstatus)                                | Get current recording status.                           |
| [`preloadTracks`](#preloadtracksoptions)                                   | Preload audio tracks for optimized playback.            |
| [`playTrack`](#playtrackoptions)                                           | Play current track or specific track by URL.            |
| [`pauseTrack`](#pausetrackoptions)                                         | Pause current track or specific track.                  |
| [`resumeTrack`](#resumetrackoptions)                                       | Resume paused playback.                                 |
| [`stopTrack`](#stoptrackoptions)                                           | Stop playback and reset to beginning.                   |
| [`seekTrack`](#seektrackoptions)                                           | Seek to specific position in track.                     |
| [`skipToNext`](#skiptonext)                                                | Skip to next track in playlist.                         |
| [`skipToPrevious`](#skiptoprevious)                                        | Skip to previous track in playlist.                     |
| [`skipToIndex`](#skiptoindexoptions)                                       | Jump to specific track by index.                        |
| [`getPlaybackInfo`](#getplaybackinfo)                                      | Get current playback information.                       |
| [`configureWaveform`](#configurewaveformoptions)                           | Configure real-time audio level monitoring.             |
| [`destroyWaveform`](#destroywaveform)                                      | Clean up waveform resources.                            |
| [`trimAudio`](#trimaudiooptions)                                           | Trim audio file to specific time range.                 |
| [`getAudioInfo`](#getaudioinfooptions)                                     | Get detailed audio file information.                    |
| [`addListener`](#addlistenereventname-callback)                            | Listen for recording and playback events.               |
| [`removeAllListeners`](#removealllisteners)                                | Remove all event listeners.                             |

### Interfaces, Enums, and Types

| Name                                                            | Description                                     |
| --------------------------------------------------------------- | ----------------------------------------------- |
| [`AudioFileInfo`](#audiofileinfo)                               | Complete information about an audio file.       |
| [`PermissionStatusResults`](#permissionstatusresults)           | Simplified permission status.                   |
| [`PermissionStatus`](#permissionstatus)                         | Enum for detailed permission statuses.          |
| [`AudioPermissionType`](#audiopermissiontype)                   | Enum for audio permission types.                |
| [`RecordingStatusInfo`](#recordingstatusinfo)                   | Current recording state.                        |
| [`RecordingStatus`](#recordingstatus)                           | Type for recording statuses.                    |
| [`PlaybackInfo`](#playbackinfo)                                 | Current playback state.                         |
| [`PlaybackStatus`](#playbackstatus)                             | Type for playback statuses.                     |
| [`WaveLevelConfiguration`](#wavelevelconfiguration)             | Waveform monitoring configuration.              |
| [`WaveLevelEmissionInterval`](#wavelevelemissioninterval)       | Enum for waveform emission intervals.           |
| [`PermissionRequestOptions`](#permissionrequestoptions)         | Options for requesting permissions.             |
| [`PreloadTracksOptions`](#preloadtracksoptions)                 | Options for preloading audio tracks.            |
| [`PreloadTracksResult`](#preloadtracksresult)                   | Result of preloading tracks.                    |
| [`PreloadedTrackInfo`](#preloadedtrackinfo)                     | Information about preloaded tracks.             |
| [`PlayTrackOptions`](#playtrackoptions)                         | Options for playing audio.                      |
| [`PauseTrackOptions`](#pausetrackoptions)                       | Options for pausing audio.                      |
| [`ResumeTrackOptions`](#resumetrackoptions)                     | Options for resuming audio.                     |
| [`StopTrackOptions`](#stoptrackoptions)                         | Options for stopping audio.                     |
| [`SeekTrackOptions`](#seektrackoptions)                                   | Options for seeking audio.                      |
| [`SkipToIndexTrackOptions`](#skiptoindextrackoptions)                     | Options for skipping to a specific track index. |
| [`WaveLevelConfigurationResult`](#wavelevelconfigurationresult) | Result of waveform configuration.               |
| [`TrimTrackOptions`](#trimtrackoptions)                         | Options for trimming audio.                     |
| [`DurationChangeData`](#durationchangedata)                     | Event data for duration changes.                |
| [`WaveLevelData`](#waveleveldata)                               | Event data for waveform levels.                 |
| [`ErrorEventData`](#erroreventdata)                             | Event data for errors.                          |
| [`PermissionStatusChangedData`](#permissionstatuschangeddata)   | Event data for permission status changes.       |
| [`RecordingStatusChangedData`](#recordingstatuschangeddata)     | Event data for recording status changes.        |
| [`PlaybackStatusChangedData`](#playbackstatuschangeddata)       | Event data for playback status changes.         |
| [`PlaybackErrorData`](#playbackerrordata)                       | Event data for playback errors.                 |
| [`PlaybackProgressData`](#playbackprogressdata)                 | Event data for playback progress.               |

---

## 🚀 Installation

### Prerequisites

- Capacitor 7.0.0+
- **Android:** Minimum API 29 (Android 10) or higher
- **iOS:** Minimum iOS 14.0 or higher

### Setup

1. Install the plugin:

```bash
npm install capacitor-audio-engine
# or
pnpm add capacitor-audio-engine
# or
yarn add capacitor-audio-engine
```

2. Sync your project:

```bash
npx cap sync
```

3. Add required permissions:

#### iOS

Add these to your `Info.plist`:

```xml
<key>NSMicrophoneUsageDescription</key>
<string>We need access to your microphone to record audio</string>
```

#### Android

Add this to your `AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.RECORD_AUDIO" />
```

> ℹ️ **AndroidX Compatibility:** This package is fully AndroidX-compatible and does not require Jetifier. If you see Jetifier warnings during installation, they can be safely ignored. The package uses modern AndroidX libraries and doesn't depend on legacy Android support libraries.

## 📖 API Documentation

### Core Interfaces

#### `AudioFileInfo`

Complete information about an audio file:

```typescript
interface AudioFileInfo {
  path: string; // File system path
  webPath: string; // Web accessible path
  uri: string; // URI for file access
  mimeType: string; // MIME type (audio/m4a)
  size: number; // File size in bytes
  duration: number; // Duration in seconds
  sampleRate: number; // Sample rate in Hz
  channels: number; // Number of audio channels
  bitrate: number; // Bitrate in bps
  createdAt: number; // Creation timestamp
  filename: string; // File name
}
```

#### `PermissionStatusResults`

Simplified permission status:

```typescript
interface PermissionStatusResults {
  granted: boolean; // Overall permission status
  status: PermissionStatus; // Detailed status
}

enum PermissionStatus {
  GRANTED = 'granted',
  DENIED = 'denied',
  DENIED_PERMANENTLY = 'denied_permanently',
  NOT_DETERMINED = 'not_determined',
  LIMITED = 'limited',
  RESTRICTED = 'restricted',
  REQUESTING = 'requesting',
  UNSUPPORTED = 'unsupported',
}

enum AudioPermissionType {
  MICROPHONE = 'microphone',
  NOTIFICATIONS = 'notifications',
}
```

#### `RecordingStatusInfo`

Current recording state:

```typescript
interface RecordingStatusInfo {
  status: RecordingStatus;
  duration: number;
  path?: string;
}

type RecordingStatus = 'recording' | 'paused' | 'stopped' | 'idle';
```

#### `PlaybackInfo`

Current playback state:

```typescript
interface PlaybackInfo {
  currentTrack: {
    id: string;
    url: string;
  } | null;
  currentIndex: number;
  currentPosition: number;
  duration: number;
  isPlaying: boolean;
}

type PlaybackStatus = 'idle' | 'loading' | 'playing' | 'paused' | 'stopped';
```

#### `WaveLevelConfiguration`

Waveform monitoring configuration:

```typescript
interface WaveLevelConfiguration {
  emissionInterval?: WaveLevelEmissionInterval | number;
}

enum WaveLevelEmissionInterval {
  REALTIME = 50, // 50ms - real-time
  VERY_FAST = 100, // 100ms - very fast
  FAST = 200, // 200ms - fast
  MEDIUM = 500, // 500ms - medium
  DEFAULT = 1000, // 1000ms - default
}
```

### Methods

#### Permission Management

##### `checkPermissions()`

Check all audio-related permissions:

```typescript
checkPermissions(): Promise<PermissionStatusResults>
```

##### `checkPermissionMicrophone()`

Check microphone permission:

```typescript
checkPermissionMicrophone(): Promise<PermissionStatusResults>
```

##### `checkPermissionNotifications()`

Check notification permission:

```typescript
checkPermissionNotifications(): Promise<PermissionStatusResults>
```

##### `requestPermissions(options?)`

Request all permissions with optional configuration:

```typescript
requestPermissions(options?: PermissionRequestOptions): Promise<PermissionStatusResults>

interface PermissionRequestOptions {
  showRationale?: boolean;      // Show rationale before requesting (Android)
  rationaleMessage?: string;    // Custom rationale message
  forceRequest?: boolean;       // Force request even if denied permanently
}
```

##### `requestPermissionMicrophone(options?)`

Request microphone permission only:

```typescript
requestPermissionMicrophone(options?: PermissionRequestOptions): Promise<PermissionStatusResults>

interface PermissionRequestOptions {
  showRationale?: boolean;      // Show rationale before requesting (Android)
  rationaleMessage?: string;    // Custom rationale message
  forceRequest?: boolean;       // Force request even if denied permanently
}
```

**Example:**

```typescript
// Request only microphone permission
const micResult = await CapacitorAudioEngine.requestPermissionMicrophone();
if (micResult.granted) {
  console.log('Microphone permission granted');
} else {
  console.log('Microphone permission status:', micResult.status);
}
```

##### `requestPermissionNotifications(options?)`

Request notification permission only:

```typescript
requestPermissionNotifications(options?: PermissionRequestOptions): Promise<PermissionStatusResults>

interface PermissionRequestOptions {
  showRationale?: boolean;      // Show rationale before requesting (Android)
  rationaleMessage?: string;    // Custom rationale message
  forceRequest?: boolean;       // Force request even if denied permanently
}
```

**Example:**

```typescript
// Request only notification permission
const notifResult = await CapacitorAudioEngine.requestPermissionNotifications();
if (notifResult.granted) {
  console.log('Notification permission granted');
} else {
  console.log('Notification permission status:', notifResult.status);
}
```

##### `openSettings()`

Open device settings for manual permission management:

```typescript
openSettings(): Promise<void>
```

#### Recording Control

##### `startRecording(options)`

Start recording with specified output path:

```typescript
startRecording(options: { path: string }): Promise<void>
```

##### `stopRecording()`

Stop recording and get file information:

```typescript
stopRecording(): Promise<AudioFileInfo>
```

##### `pauseRecording()`

Pause the current recording:

```typescript
pauseRecording(): Promise<void>
```

##### `resumeRecording()`

Resume a paused recording:

```typescript
resumeRecording(): Promise<void>
```

##### `resetRecording()`

Reset the current recording session without finalizing:

```typescript
resetRecording(): Promise<void>
```

##### `getRecordingStatus()`

Get current recording status:

```typescript
getRecordingStatus(): Promise<RecordingStatusInfo>
```

#### Playback Control

##### `preloadTracks(options)`

Preload audio tracks for optimized playback:

```typescript
preloadTracks(options: PreloadTracksOptions): Promise<PreloadTracksResult>

interface PreloadTracksOptions {
  tracks: string[];  // Array of track URLs or file paths
}

interface PreloadTracksResult {
  tracks: PreloadedTrackInfo[];
}

interface PreloadedTrackInfo {
  url: string;
  loaded: boolean;
  mimeType?: string;
  duration?: number;
  size?: number;
}
```

##### `playTrack(options?)`

Play current track or specific track by URL:

```typescript
playTrack(options?: PlayTrackOptions): Promise<void>

interface PlayTrackOptions {
  url?: string;  // Optional URL to play specific track
}
```

##### `pauseTrack(options?)`

Pause current track or specific track:

```typescript
pauseTrack(options?: PauseTrackOptions): Promise<void>

interface PauseTrackOptions {
  url?: string;
}
```

##### `resumeTrack(options?)`

Resume paused playback:

```typescript
resumeTrack(options?: ResumeTrackOptions): Promise<void>

interface ResumeTrackOptions {
  url?: string;
}
```

##### `stopTrack(options?)`

Stop playback and reset to beginning:

```typescript
stopTrack(options?: StopTrackOptions): Promise<void>

interface StopTrackOptions {
  url?: string;
}
```

##### `seekTrack(options)`

Seek to specific position in track:

```typescript
seekTrack(options: SeekTrackOptions): Promise<void>

interface SeekTrackOptions {
  seconds: number;
  url?: string;
}
```

##### `skipToNext()`

Skip to next track in playlist:

```typescript
skipToNext(): Promise<void>
```

##### `skipToPrevious()`

Skip to previous track in playlist:

```typescript
skipToPrevious(): Promise<void>
```

##### `skipToIndex(options)`

Jump to specific track by index:

```typescript
skipToIndex(options: SkipToIndexTrackOptions): Promise<void>

interface SkipToIndexTrackOptions {
  index: number;
}
```

##### `getPlaybackInfo()`

Get current playback information:

```typescript
getPlaybackInfo(): Promise<PlaybackInfo>
```

#### Waveform Monitoring

##### `configureWaveform(options?)`

Configure real-time audio level monitoring:

```typescript
configureWaveform(options?: { EmissionInterval?: number }): Promise<WaveLevelConfigurationResult>

interface WaveLevelConfigurationResult {
  success: boolean;
  configuration: {
    emissionInterval: number;
  };
}
```

##### `destroyWaveform()`

Clean up waveform resources:

```typescript
destroyWaveform(): Promise<void>
```

#### Audio Processing

##### `trimAudio(options)`

Trim audio file to specific time range:

```typescript
trimAudio(options: TrimTrackOptions): Promise<AudioFileInfo>

interface TrimTrackOptions {
  uri: string;        // URI or file path
  startTime: number;  // Start time in seconds
  endTime: number;    // End time in seconds
}
```

##### `getAudioInfo(options)`

Get detailed audio file information:

```typescript
getAudioInfo(options: { uri: string }): Promise<AudioFileInfo>
```

#### Event Handling

##### `addListener(eventName, callback)`

Listen for recording and playback events:

```typescript
addListener<T extends AudioEventName>(
  eventName: T,
  callback: (event: AudioEventMap[T]) => void
): Promise<PluginListenerHandle>
```

**Recording Events:**

- `durationChange` - Duration updates during recording
- `error` - Recording errors
- `waveLevel` - Real-time audio level data (requires `configureWaveform`)
- `waveLevelInit` - Waveform initialization status
- `waveLevelDestroy` - Waveform cleanup status
- `waveLevelError` - Waveform errors
- `permissionStatusChanged` - Permission status changes
- `recordingStatusChanged` - Recording status changes

**Playback Events:**

- `playbackStatusChanged` - Playback status changes: `idle`, `loading`, `playing` or `paused`
- `playbackError` - Playback errors
- `playbackProgress` - Progress updates during playback

**Event Data Structures:**

```typescript
interface DurationChangeData {
  duration: number;
}

interface WaveLevelData {
  level: number; // Normalized 0.0-1.0
  timestamp: number;
}

interface ErrorEventData {
  message: string;
  code?: string | number;
  details?: any;
}

interface PermissionStatusChangedData {
  permissionType: AudioPermissionType;
  status: PermissionStatus;
  previousStatus?: PermissionStatus;
  message?: string;
}

interface RecordingStatusChangedData {
  status: RecordingStatus;
}

interface PlaybackStatusChangedData {
  status: 'idle' | 'loading' | 'playing' | 'paused';
  url: string;
  position: number;
}

interface PlaybackErrorData {
  trackId: string;
  message: string;
}

interface PlaybackProgressData {
  trackId: string;
  url: string;
  currentPosition: number;
  duration: number;
  isPlaying: boolean;
}
```

##### `removeAllListeners()`

Remove all event listeners:

```typescript
removeAllListeners(): Promise<void>
```

## 🛠️ Technical Details

### Platform-Specific Implementations

**Android:**

- Recording: MediaRecorder with AAC codec
- Playback: MediaPlayer for individual track management
- Format: M4A/AAC (audio/m4a)
- Sample Rate: 48kHz, Mono, 128kbps

**iOS:**

- Recording: AVAudioRecorder with AAC codec
- Playback: AVPlayer for individual track management
- Format: M4A/AAC (audio/m4a)
- Sample Rate: 48kHz, Mono, 128kbps

**Web:**

- Not supported - designed for native mobile platforms only

## 🤝 Contributing

We love contributions! Whether it's fixing bugs, adding features, or improving docs, your help makes this plugin better for everyone. Here's how to help:

1. Fork the repo
2. Create your feature branch (`git checkout -b feature/feature-name`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/feature-name`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Need Help?

Found a bug? Have a feature request? Just want to chat? [Open an issue](https://github.com/abdelfatah-ashour/capacitor-audio-engine/issues) on GitHub and we'll help you out!
