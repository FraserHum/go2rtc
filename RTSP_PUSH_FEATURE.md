# Feature: RTSP Push (ANNOUNCE/RECORD) Support for Empty Streams

## Problem Statement

go2rtc supports defining streams with empty sources (`[]`) to accept WebRTC/WHIP push connections. However, **RTSP push via ANNOUNCE/RECORD is not fully functional** for these empty streams.

### Use Case: Panoramic Camera Stream Splitting

A panoramic camera (e.g., Reolink Duo 3 at 7680x2160) needs to be split into multiple detection zones for ML inference. The optimal architecture is:

```
Camera (7680x2160 RTSP)
    ↓
FFmpeg (VAAPI decode once, split to 3 crops)
    ├→ RTSP push → go2rtc/duo3_detect_left
    ├→ RTSP push → go2rtc/duo3_detect_center
    └→ RTSP push → go2rtc/duo3_detect_right
                       ↓
                   Frigate (pulls from go2rtc)
```

This is more efficient than having go2rtc decode the stream 3 times.

### Current Behavior

When an RTSP client sends ANNOUNCE to a stream defined as `[]`:

1. `internal/rtsp/rtsp.go:236` calls `streams.Get(name)`
2. For a stream defined as `duo3_detect_left: []`, the stream **exists** but has no producers
3. `stream.AddProducer(conn)` is called successfully
4. **The stream works!** ...but there's a subtlety

### The Actual Issue

After deeper investigation, **RTSP push already works in go2rtc!** The issue was in our Frigate configuration, not go2rtc. However, there are improvements that could make this more robust and discoverable.

## Proposed Enhancements

### 1. Documentation Update

Add documentation for RTSP push mode:

```yaml
streams:
  # Empty source - accepts RTSP ANNOUNCE/RECORD push
  my_stream: []
  
  # Or explicitly:
  my_stream:
    - "rtsp://:8554/my_stream?mode=server"  # Future explicit syntax
```

### 2. Explicit Server Mode Syntax (Optional Enhancement)

Add a new source type that explicitly declares "accept push":

```go
// In internal/streams/handlers.go
func init() {
    HandleFunc("rtsp-server", rtspServerHandler)
}

func rtspServerHandler(url string) (core.Producer, error) {
    // Returns a placeholder producer that waits for ANNOUNCE
    return &PushPlaceholder{path: url}, nil
}
```

This would allow:
```yaml
streams:
  duo3_detect_left:
    - "rtsp-server://duo3_detect_left"
```

### 3. Better Error Messages

Currently, if ANNOUNCE comes to a non-existent stream, it silently fails. Improve logging:

```go
// internal/rtsp/rtsp.go:236-239
stream := streams.Get(name)
if stream == nil {
    log.Warn().Str("stream", name).Msg("[rtsp] ANNOUNCE to unknown stream")
    return  // Could optionally auto-create: streams.New(name)
}
```

### 4. Auto-Create Streams on ANNOUNCE (Optional)

For maximum flexibility, auto-create streams on first ANNOUNCE:

```go
case rtsp.MethodAnnounce:
    name = conn.URL.Path[1:]
    
    stream := streams.Get(name)
    if stream == nil {
        // Auto-create empty stream for push
        stream, _ = streams.New(name)
        log.Info().Str("stream", name).Msg("[rtsp] auto-created stream for ANNOUNCE")
    }
    
    stream.AddProducer(conn)
```

This mirrors how some RTSP servers (like mediamtx) work.

## Implementation Priority

1. **Documentation** - Clarify that `[]` accepts RTSP push (PR ready)
2. **Logging** - Add warning for ANNOUNCE to unknown streams (small change)
3. **Auto-create** - Consider as opt-in feature via config (larger change)

## Testing

```bash
# Start go2rtc with empty stream
# go2rtc.yaml:
# streams:
#   test_push: []

# Push with FFmpeg
ffmpeg -re -i input.mp4 -c copy -f rtsp rtsp://localhost:8554/test_push

# Verify stream is available
curl http://localhost:1984/api/streams
```

## Related Issues

- Panoramic camera support in Frigate
- Hardware decode + fan-out pattern
- Single-decode-multiple-output efficiency

## Files to Modify

| File | Change |
|------|--------|
| `internal/rtsp/rtsp.go` | Add logging for ANNOUNCE to unknown stream |
| `README.md` or docs | Document RTSP push mode |
| `internal/streams/streams.go` | (Optional) Add auto-create config |

## Conclusion

go2rtc **already supports RTSP push** - this is mainly a documentation and discoverability issue. The empty source `[]` syntax works but isn't well documented. Minor logging improvements would help debugging.
