# Audio-Identifier

An idea-space repo for a "Shazam for YouTube URLs": given a video URL,
identify every song contained in the audio and return start/end timestamps.

## Does this already exist?

There is no fully open, public, high-coverage "Shazam-like" API for arbitrary
YouTube videos that also returns precise per-song time ranges. However, a
number of services and libraries can get you close:

**Hosted APIs (music recognition)**
- **ACRCloud**: Commercial, mature music recognition with timestamps.
- **AudD**: Commercial, supports full-track recognition; may return offsets.
- **Shazam**: No official public API; community wrappers exist but are brittle.

**Open-source fingerprinting libraries**
- **Chromaprint / AcoustID**: Fingerprint + open database (coverage limited).
- **Dejavu**: Classic audio fingerprinting; you must build your own database.
- **Panako**: Robust fingerprinting; you still need a reference catalog.

The main gap is *coverage*: fingerprinting is easy, but matching requires a
large catalog of reference fingerprints, which is typically proprietary.

## Where to begin (practical path)

If you want a working prototype quickly, use a hosted API and focus on
timestamp segmentation and aggregation.

### Minimal MVP pipeline
1. **Download audio** from YouTube with `yt-dlp`.
2. **Normalize** audio with `ffmpeg` (mono, 16k/22k, consistent loudness).
3. **Chunk** into overlapping windows (e.g. 12s windows, 6s hop).
4. **Fingerprint + identify** each chunk with an API (ACRCloud/AudD).
5. **Merge contiguous matches** into time ranges per song.
6. **Emit results** as JSON with title, artist, start, end, confidence.

### Why chunking works
Shazam-style systems recognize short audio snippets. By sliding a window
across the entire video, you can detect songs that start/stop mid-video and
build continuous segments from consecutive matches.

### Example output
```json
[
  {
    "title": "Song A",
    "artist": "Artist A",
    "start_sec": 35.2,
    "end_sec": 128.8,
    "confidence": 0.93
  },
  {
    "title": "Song B",
    "artist": "Artist B",
    "start_sec": 141.4,
    "end_sec": 212.0,
    "confidence": 0.89
  }
]
```

## What makes this hard?

1. **Coverage**: recognition quality depends on the reference database.
2. **Mixed audio**: speech + music + crowd noise lowers recognition accuracy.
3. **Overlapping tracks**: DJ mixes or mashups can be ambiguous.
4. **Precision**: aligning exact song boundaries requires heuristics.

## If you want fully open-source

You can combine **Chromaprint/AcoustID** or **Dejavu** with a *self-built
catalog* of reference tracks. This is viable for limited collections but
unlikely to match commercial-scale catalogs.

## Next steps (if you'd like code)

I can add:
- A small Python CLI that accepts a YouTube URL and outputs JSON.
- A pluggable recognizer interface (AudD/ACRCloud/AcoustID).
- An initial segmentation + merge algorithm.

Tell me which recognition backend you prefer, and I can scaffold it.