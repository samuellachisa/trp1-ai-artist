# TRP1 Challenge - Quick Reference Card

## 🚀 Quick Start (5 minutes)

```bash
# 1. Navigate to project
cd trp1-ai-artist

# 2. Edit .env file with your API key
nano .env
# Add: GEMINI_API_KEY=your_actual_key_here

# 3. Test installation
uv run ai-content --help

# 4. Generate your first content
uv run ai-content music --style jazz --provider lyria --duration 30
uv run ai-content video --style nature --provider veo --duration 5
```

## 📋 Essential Commands

### Music Generation
```bash
# With preset
uv run ai-content music --style jazz --provider lyria --duration 30

# Custom prompt
uv run ai-content music --prompt "Your prompt" --provider lyria --bpm 120 --duration 30

# With vocals (requires AIMLAPI)
uv run ai-content music --prompt "Your prompt" --provider minimax --lyrics lyrics.txt
```

### Video Generation
```bash
# With preset
uv run ai-content video --style nature --provider veo --duration 5

# Custom prompt
uv run ai-content video --prompt "Your prompt" --provider veo --aspect 16:9 --duration 5
```

### Combine Audio + Video
```bash
ffmpeg -i video.mp4 -i audio.wav -c:v copy -c:a aac -shortest output.mp4
```

### List Available Options
```bash
uv run ai-content list-providers  # Show all providers
uv run ai-content list-presets    # Show all presets
```

## 🎵 Music Presets

| Preset | BPM | Mood | Description |
|--------|-----|------|-------------|
| jazz | 95 | nostalgic | Smooth jazz fusion |
| blues | 72 | soulful | Delta blues |
| ethiopian-jazz | 85 | mystical | Ethio-jazz fusion |
| cinematic | 100 | epic | Epic orchestral |
| electronic | 128 | euphoric | Progressive house |
| ambient | 60 | peaceful | Ambient soundscape |
| lofi | 85 | relaxed | Lo-fi hip-hop |
| rnb | 90 | sultry | Contemporary R&B |
| salsa | 180 | fiery | Cuban salsa |
| bachata | 130 | romantic | Dominican bachata |
| kizomba | 95 | sensual | Angolan kizomba |

## 🎬 Video Presets

| Preset | Aspect | Description |
|--------|--------|-------------|
| nature | 16:9 | Wildlife documentary |
| urban | 21:9 | Cyberpunk cityscape |
| space | 16:9 | Astronaut/sci-fi |
| abstract | 1:1 | Liquid metal/geometric |
| ocean | 16:9 | Underwater scenes |
| fantasy | 21:9 | Dragons/epic fantasy |
| portrait | 9:16 | Fashion/beauty |

## 🔑 API Keys

### Google Gemini (Recommended)
- Get key: https://aistudio.google.com/apikey
- Provides: Lyria (music), Veo (video), Imagen (images)
- Free tier available

### AIMLAPI (Optional - For Vocals)
- Get key: https://aimlapi.com
- Provides: MiniMax (music with vocals)
- Paid service

## 📁 Output Locations

```
output/
├── music/          # Generated audio files
│   └── lyria_YYYYMMDD_HHMMSS.wav
├── video/          # Generated video files
│   └── veo_YYYYMMDD_HHMMSS.mp4
└── combined/       # Combined music videos
    └── your_video.mp4
```

## 🐛 Quick Troubleshooting

| Problem | Solution |
|---------|----------|
| "API key not found" | Check `.env` file in project root |
| "Module not found" | Run `uv sync` |
| "Generation failed" | Verify API key is valid |
| "FFmpeg not found" | Install: `sudo apt install ffmpeg` |
| Files not found | Check `output/` directory |

## ⏱️ Time Allocation

- Part 1 (Setup): 30 min
- Part 2 (Exploration): 30 min
- Part 3 (Generation): 30 min
- Part 4 (Submission): 30 min

## 📝 Submission Checklist

- [ ] `.env` configured with API key
- [ ] At least 1 audio file generated
- [ ] At least 1 video file generated
- [ ] SUBMISSION.md completed
- [ ] YouTube video uploaded
- [ ] Links added to SUBMISSION.md

## 🎯 Pro Tips

1. Start with presets before custom prompts
2. Use `-v` flag for verbose output
3. Document as you go
4. Test one thing at a time
5. Read error messages carefully
6. Check `output/` directory for files
7. Keep track of generation IDs for async jobs

## 📞 Need Help?

- Read `CHALLENGE_GUIDE.md` for detailed instructions
- Check `README.md` for package documentation
- Look at `examples/` directory for code samples
- Review provider code in `src/ai_content/providers/`

---

**Remember:** This challenge tests exploration and problem-solving, not just output quality!
