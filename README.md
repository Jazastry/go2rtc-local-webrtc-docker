# go2rtc Local WebRTC Docker

A Docker-based setup for [go2rtc](https://github.com/AlexxIT/go2rtc) - a versatile streaming server that supports multiple protocols including WebRTC, RTSP, and more. This configuration is optimized for local streaming with Android compatibility and audio streaming capabilities.

## Features

- **Multi-protocol streaming**: WebRTC, RTSP, SRTP support
- **Android compatibility**: Optimized WebRTC configuration for mobile devices
- **Audio streaming**: Configured for high-quality audio streaming with multiple codec support
- **Easy deployment**: Single Docker Compose setup
- **PulseAudio integration**: Direct access to host audio system
- **Network optimization**: Host network mode for better WebRTC connectivity

## Prerequisites

- Docker and Docker Compose installed
- PulseAudio running on the host system (for audio streaming)
- Ports 1984, 8554, 8555, and 8443 available on the host

## Quick Start

1. Clone or download this repository
2. Start the service:
   ```bash
   docker-compose up -d
   ```
3. Access the go2rtc web interface at `http://localhost:1984`

## Configuration

### Docker Compose Setup

The service runs with the following key configurations:

- **Network Mode**: `host` - Essential for WebRTC functionality and UDP camera support
- **Privileged Mode**: Enabled for FFmpeg hardware transcoding
- **Auto-restart**: Service automatically restarts on failure or configuration changes
- **Timezone**: Set to `Atlantic/Bermuda` (modify in `docker-compose.yml` as needed)

### go2rtc Configuration

The main configuration is in `config/go2rtc.yaml`:

#### API & Web Interface
- Web UI accessible on port `1984`
- Full API access for stream management

#### Audio Configuration
- **Volume boost**: 5x amplification for better audio levels
- **Codec support**: Opus, PCMU, PCMA for broad compatibility
- **Fallback codecs**: PCMU fallback specifically for Android devices

#### WebRTC Settings
- **Listen port**: `8555` for WebRTC connections
- **ICE servers**: Google STUN servers for NAT traversal
- **UDP port range**: `50000-50100` for media streams
- **Android optimization**: Specific codec ordering for mobile compatibility

#### Streaming Protocols
- **RTSP**: Port `8554` with default audio query parameter
- **SRTP**: Port `8443` for secure streaming

## Sample Streams

The configuration includes a test stream:
- **Test**: Radio Paradise stream (320kbps AAC) with Opus and PCMU codec options

To add your own streams, edit `config/go2rtc.yaml` and add entries under the `streams` section:

```yaml
streams:
  my_stream:
    - rtsp://camera_ip:554/stream
    - ffmpeg:http://audio_stream_url#audio=opus
```

## Port Usage

| Port | Protocol | Purpose |
|------|----------|---------|
| 1984 | HTTP | Web UI and API |
| 8554 | RTSP | RTSP streaming |
| 8555 | TCP/UDP | WebRTC signaling and media |
| 8443 | SRTP | Secure RTP streaming |
| 50000-50100 | UDP | WebRTC media ports |

## Android Compatibility

This setup is specifically optimized for Android devices:

- **Host network mode**: Eliminates Docker networking issues with WebRTC
- **Multiple STUN servers**: Improved NAT traversal
- **Codec fallbacks**: PCMU codec as fallback for older Android versions
- **ICE configuration**: Optimized for mobile network conditions

## Troubleshooting

### Service Won't Start
- Check if ports 1984, 8554, 8555, or 8443 are already in use
- Verify Docker has sufficient permissions for privileged mode

### Audio Issues
- Ensure PulseAudio is running on the host
- Check that `/run/user/1000/pulse/native` socket exists
- Verify user ID 1000 matches your user (adjust in docker-compose.yml if needed)

### WebRTC Connection Issues
- Confirm host network mode is enabled
- Check firewall settings for UDP ports 50000-50100
- Verify STUN server accessibility

### Stream Access
- Test streams using the web interface at `http://localhost:1984`
- Check go2rtc logs: `docker-compose logs go2rtc`
- Verify source URLs are accessible from the container

## Logs and Debugging

View service logs:
```bash
docker-compose logs -f go2rtc
```

The configuration includes debug-level logging with color output and Unix timestamp format for detailed troubleshooting.

## Updating

To update go2rtc to the latest version:
```bash
docker-compose pull
docker-compose up -d
```

## Security Notes

- The service runs in privileged mode for hardware transcoding
- Host network mode exposes all ports directly
- Consider firewall rules for production deployments
- Web interface has no authentication by default

## License

This Docker configuration is provided as-is. Please refer to the [go2rtc project](https://github.com/AlexxIT/go2rtc) for software licensing information. 