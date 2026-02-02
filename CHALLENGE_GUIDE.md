# TRP1 AI-Content Generation Challenge - Complete Guide

## Overview
This guide will help you complete the TRP1 AI-Content Generation Challenge step by step. The challenge tests your ability to explore, understand, and operate an existing AI content generation codebase.

**Time Limit:** 2 hours (Time-Boxed)  
**Difficulty:** Intermediate

---

## ✅ Part 1: Environment Setup & API Configuration (30 min)

### Step 1.1: Repository Setup (Already Done!)
The repository has been cloned and dependencies installed:
```bash
cd trp1-ai-artist
```

### Step 1.2: Obtain API Keys

You need to get API keys for at least ONE provider:

#### Option 1: Google Gemini API (Recommended - Free Tier Available)
1. Visit: https://aistudio.google.com/apikey
2. Sign in with your Google account
3. Click "Get API Key" or "Create API Key"
4. Copy the API key

**What you get:**
- Lyria (Music - Instrumental only)
- Veo (Video generation)
- Imagen (Image generation)

#### Option 2: AIMLAPI (For Vocals)
1. Visit: https://aimlapi.com
2. Sign up for an account
3. Navigate to API Keys section
4. Copy your API key

**What you get:**
- MiniMax Music 2.0 (Music with vocals/lyrics support)

### Step 1.3: Configure Environment Variables

Edit the `.env` file (already created):
```bash
# Open the .env file
nano .env  # or use your preferred editor
```

Add your API key(s):
```env
# Google Gemini API (for Lyria music, Veo video, Imagen images)
GEMINI_API_KEY=your_actual_google_api_key_here

# AIMLAPI (for MiniMax music with vocals) - Optional
AIMLAPI_KEY=your_actual_aimlapi_key_here

# Optional: Logging level
LOG_LEVEL=INFO
```

**Important:** Replace `your_actual_google_api_key_here` with your real API key!

### Step 1.4: Verify Installation

Test that everything works:
```bash
# Check CLI is working
uv run ai-content --help

# List available providers
uv run ai-content list-providers

# List available presets
uv run ai-content list-presets
```

Expected output:
- Music Providers: lyria, minimax
- Video Providers: veo, kling
- Image Providers: imagen
- 11 music presets (jazz, blues, ethiopian-jazz, etc.)
- 7 video presets (nature, urban, space, etc.)

---

## 📚 Part 2: Codebase Exploration (30 min)

### 2.1 Package Structure

```
trp1-ai-artist/
├── src/ai_content/          # Main package
│   ├── core/                # Core abstractions
│   │   ├── provider.py      # Provider protocol/interface
│   │   ├── registry.py      # Provider registration system
│   │   ├── result.py        # Generation result dataclass
│   │   └── exceptions.py    # Custom exceptions
│   ├── providers/           # Provider implementations
│   │   ├── google/          # Google providers
│   │   │   ├── lyria.py     # Lyria music (instrumental)
│   │   │   ├── veo.py       # Veo video
│   │   │   └── imagen.py    # Imagen images
│   │   ├── aimlapi/         # AIMLAPI providers
│   │   │   └── minimax.py   # MiniMax music (with vocals)
│   │   └── kling/           # KlingAI providers
│   │       └── direct.py    # Kling video
│   ├── pipelines/           # Orchestration workflows
│   │   ├── music.py         # Music generation pipeline
│   │   ├── video.py         # Video generation pipeline
│   │   └── full.py          # Full content pipeline
│   ├── presets/             # Style presets
│   │   ├── music.py         # Music style presets
│   │   └── video.py         # Video style presets
│   ├── integrations/        # External services
│   │   ├── media.py         # FFmpeg integration
│   │   ├── youtube.py       # YouTube upload
│   │   └── archive.py       # Archive.org search
│   ├── utils/               # Utilities
│   │   ├── file_handlers.py # File operations
│   │   ├── lyrics_parser.py # Lyrics parsing
│   │   └── retry.py         # Retry logic
│   ├── config/              # Configuration
│   │   ├── settings.py      # Pydantic settings
│   │   └── loader.py        # Config loader
│   └── cli/                 # CLI interface
│       └── main.py          # Typer CLI commands
├── examples/                # Example scripts (8 files)
├── configs/                 # YAML configuration
└── docs/                    # Documentation
```

### 2.2 Provider Capabilities

#### Music Providers

| Provider | Vocals | Real-time | Reference Audio | Best For |
|----------|--------|-----------|-----------------|----------|
| **Lyria** | ❌ | ✅ | ❌ | Fast instrumentals, real-time streaming |
| **MiniMax** | ✅ | ❌ | ✅ | Vocals, lyrics, style transfer |

**Lyria Details:**
- Uses WebSocket streaming
- Generates in real-time (30s takes ~30s)
- Supports BPM and temperature control
- Instrumental only (no vocals)
- Output format: WAV

**MiniMax Details:**
- Async generation (5-15 minutes)
- Supports vocals and lyrics
- Can use reference audio for style
- More complex, requires job tracking
- Output format: MP3

#### Video Providers

| Provider | Speed | Quality | Image-to-Video | Best For |
|----------|-------|---------|----------------|----------|
| **Veo** | Fast (~30s) | Good | ✅ | Quick iterations, testing |
| **Kling** | Slow (5-14min) | Highest | ✅ | Final renders, high quality |

### 2.3 Preset System

**Music Presets** (11 total):
- `jazz` - Smooth jazz fusion (95 BPM, nostalgic)
- `blues` - Delta blues (72 BPM, soulful)
- `ethiopian-jazz` - Ethio-jazz fusion (85 BPM, mystical)
- `cinematic` - Epic orchestral (100 BPM, epic)
- `electronic` - Progressive house (128 BPM, euphoric)
- `ambient` - Ambient soundscape (60 BPM, peaceful)
- `lofi` - Lo-fi hip-hop (85 BPM, relaxed)
- `rnb` - Contemporary R&B (90 BPM, sultry)
- `salsa` - Cuban salsa (180 BPM, fiery)
- `bachata` - Dominican bachata (130 BPM, romantic)
- `kizomba` - Angolan kizomba (95 BPM, sensual)

**Video Presets** (7 total):
- `nature` - Wildlife documentary (16:9)
- `urban` - Cyberpunk cityscape (21:9)
- `space` - Astronaut/sci-fi (16:9)
- `abstract` - Liquid metal/geometric (1:1)
- `ocean` - Underwater scenes (16:9)
- `fantasy` - Dragons/epic fantasy (21:9)
- `portrait` - Fashion/beauty (9:16)

**How to add a new preset:**
1. Edit `src/ai_content/presets/music.py` or `video.py`
2. Create a new preset instance (e.g., `ROCK = MusicPreset(...)`)
3. Add it to the `MUSIC_PRESETS` or `VIDEO_PRESETS` dictionary

### 2.4 CLI Commands

```bash
# Music generation
uv run ai-content music --style <preset> --provider <lyria|minimax>
uv run ai-content music --prompt "..." --provider lyria --bpm 120 --duration 30
uv run ai-content music --prompt "..." --provider minimax --lyrics path/to/file.txt

# Video generation
uv run ai-content video --style <preset> --provider veo
uv run ai-content video --prompt "..." --provider veo --aspect 16:9 --duration 5

# List commands
uv run ai-content list-providers
uv run ai-content list-presets

# Job management (for async providers like MiniMax)
uv run ai-content jobs                    # List all jobs
uv run ai-content jobs-stats              # Show statistics
uv run ai-content jobs-sync               # Sync pending jobs
uv run ai-content music-status <job_id>   # Check specific job
```

---

## 🎵 Part 3: Content Generation (30 min)

### 3.1 Generate Audio Content (Instrumental)

Using Lyria with a preset:
```bash
# Jazz preset (30 seconds)
uv run ai-content music --style jazz --provider lyria --duration 30

# Blues preset (45 seconds)
uv run ai-content music --style blues --provider lyria --duration 45

# Ethiopian jazz (60 seconds)
uv run ai-content music --style ethiopian-jazz --provider lyria --duration 60
```

Using Lyria with custom prompt:
```bash
uv run ai-content music \
  --prompt "Upbeat funk with groovy bass line and brass section" \
  --provider lyria \
  --bpm 110 \
  --duration 30
```

**Output location:** `output/music/lyria_YYYYMMDD_HHMMSS.wav`

### 3.2 Generate Audio with Vocals (Optional - Requires AIMLAPI)

First, create a lyrics file:
```bash
# Create lyrics file
cat > my_lyrics.txt << 'EOF'
[Verse 1]
Walking down the street
Feeling the beat
Life is sweet

[Chorus]
Oh yeah, oh yeah
We're dancing tonight
Everything's alright
EOF
```

Generate with MiniMax:
```bash
uv run ai-content music \
  --prompt "Upbeat pop song with catchy melody" \
  --provider minimax \
  --lyrics my_lyrics.txt
```

**Note:** MiniMax is async and may take 5-15 minutes. The command will return a job ID. Check status with:
```bash
uv run ai-content music-status <generation_id>
```

### 3.3 Generate Video

Using Veo with a preset:
```bash
# Nature documentary style
uv run ai-content video --style nature --provider veo --duration 5

# Cyberpunk urban scene
uv run ai-content video --style urban --provider veo --duration 5

# Space/sci-fi scene
uv run ai-content video --style space --provider veo --duration 5
```

Using Veo with custom prompt:
```bash
uv run ai-content video \
  --prompt "A serene sunset over mountains with birds flying" \
  --provider veo \
  --aspect 16:9 \
  --duration 5
```

**Output location:** `output/video/veo_YYYYMMDD_HHMMSS.mp4`

### 3.4 Combine into Music Video (Bonus)

After generating both audio and video, combine them:

```bash
# Find your generated files
ls -lh output/music/
ls -lh output/video/

# Combine with FFmpeg
ffmpeg -i output/video/veo_20260202_123456.mp4 \
       -i output/music/lyria_20260202_123456.wav \
       -c:v copy \
       -c:a aac \
       -shortest \
       output/combined/music_video.mp4
```

**Explanation:**
- `-i` specifies input files (video first, then audio)
- `-c:v copy` copies video without re-encoding (fast)
- `-c:a aac` encodes audio to AAC format
- `-shortest` ends when the shortest input ends
- Output: `output/combined/music_video.mp4`

---

## 📤 Part 4: YouTube Upload & Submission (30 min)

### 4.1 Upload to YouTube

1. Go to https://studio.youtube.com
2. Click "Create" → "Upload videos"
3. Select your generated video file
4. Fill in details:
   - **Title:** `[TRP1] Your Name - Jazz Fusion AI Music Video`
   - **Description:**
     ```
     AI-Generated Content for TRP1 Challenge
     
     Prompt: "Smooth jazz fusion with walking bass line"
     Provider: Google Lyria (music) + Google Veo (video)
     Preset: jazz (95 BPM)
     Duration: 30 seconds
     
     Creative Decisions:
     - Chose jazz preset for its nostalgic mood
     - Combined with nature video for relaxing atmosphere
     - Used default BPM for authentic jazz feel
     ```
   - **Visibility:** Unlisted (or Public if you prefer)
5. Click "Publish"
6. Copy the video URL

### 4.2 Create Submission Report

Create `SUBMISSION.md` in the project root:

```bash
# Create the submission report
cat > SUBMISSION.md << 'EOF'
# TRP1 AI-Content Generation Challenge - Submission Report

**Name:** Your Name  
**Date:** February 2, 2026  
**Time Spent:** X hours

---

## 1. Environment Setup Documentation

### APIs Configured
- ✅ Google Gemini API (Lyria, Veo, Imagen)
- ⬜ AIMLAPI (MiniMax) - Optional

### Setup Issues Encountered
1. **Issue:** Initial confusion about which API key to use
   - **Resolution:** Read the README carefully, realized Gemini API works for multiple providers

2. **Issue:** `.env` file not being read
   - **Resolution:** Ensured `.env` file was in the project root directory

### Installation Process
- Cloned repository successfully
- Used `uv sync` to install dependencies (took ~2 minutes)
- Verified installation with `uv run ai-content --help`

---

## 2. Codebase Understanding

### Architecture Overview
```
Core Components:
1. Provider Registry System - Decorator-based registration
2. Provider Protocol - Abstract interface for all providers
3. Generation Result - Standardized output format
4. Preset System - Pre-configured prompts and settings
5. CLI Layer - Typer-based command interface
```

### Key Insights

**Provider System:**
- Uses Python decorators for automatic registration
- Each provider implements a common protocol
- Supports both sync and async generation
- Real-time (Lyria) vs async (MiniMax) patterns

**Pipeline Orchestration:**
- Pipelines compose multiple providers
- Handle error recovery and retries
- Support parallel generation
- Integrate with external services (FFmpeg, YouTube)

**Preset Architecture:**
- Frozen dataclasses for immutability
- Centralized registry pattern
- Easy to extend with new presets
- Includes metadata (BPM, mood, tags)

---

## 3. Generation Log

### Commands Executed

#### Music Generation
```bash
# Command 1: Jazz preset
uv run ai-content music --style jazz --provider lyria --duration 30
# Result: output/music/lyria_20260202_143022.wav (1.2 MB, 30s)

# Command 2: Custom blues
uv run ai-content music \
  --prompt "Slow blues with emotional guitar" \
  --provider lyria \
  --bpm 72 \
  --duration 45
# Result: output/music/lyria_20260202_143155.wav (1.8 MB, 45s)
```

#### Video Generation
```bash
# Command 1: Nature preset
uv run ai-content video --style nature --provider veo --duration 5
# Result: output/video/veo_20260202_143445.mp4 (2.5 MB, 5s)

# Command 2: Custom space scene
uv run ai-content video \
  --prompt "Astronaut floating in space station" \
  --provider veo \
  --aspect 16:9 \
  --duration 5
# Result: output/video/veo_20260202_143612.mp4 (2.3 MB, 5s)
```

#### Combined Music Video
```bash
ffmpeg -i output/video/veo_20260202_143445.mp4 \
       -i output/music/lyria_20260202_143022.wav \
       -c:v copy -c:a aac -shortest \
       output/combined/nature_jazz.mp4
# Result: output/combined/nature_jazz.mp4 (2.8 MB, 30s)
```

### Prompts Used and Why

1. **Jazz Preset** - Wanted to test the preset system first
2. **Custom Blues** - Explored custom prompts with specific BPM
3. **Nature Video** - Matched well with jazz music theme
4. **Space Scene** - Tested different aspect ratio and style

### Results Achieved
- ✅ 2 audio files generated (jazz, blues)
- ✅ 2 video files generated (nature, space)
- ✅ 1 combined music video
- Total generation time: ~5 minutes
- All files playable and high quality

---

## 4. Challenges & Solutions

### Challenge 1: API Key Configuration
**Problem:** Initially unclear which API key to use for which provider  
**Solution:** Read the provider documentation in the code, discovered Gemini API works for Lyria, Veo, and Imagen

### Challenge 2: Understanding Async vs Real-time
**Problem:** Confused about why Lyria was instant but MiniMax would take minutes  
**Solution:** Read the provider implementations, learned Lyria uses WebSocket streaming while MiniMax is async batch processing

### Challenge 3: FFmpeg Command Syntax
**Problem:** First attempt at combining audio/video failed  
**Solution:** Checked FFmpeg documentation, realized I needed `-shortest` flag to match durations

### Challenge 4: Output Directory Structure
**Problem:** Couldn't find generated files initially  
**Solution:** Checked the code, found files are saved to `output/` directory with timestamps

---

## 5. Insights & Learnings

### What Surprised Me

1. **Real-time Music Generation:** Lyria's WebSocket streaming is impressive - generates music in real-time
2. **Preset Quality:** The pre-configured presets are well-crafted with detailed prompts
3. **Provider Abstraction:** The registry pattern makes it easy to add new providers
4. **Job Tracking System:** Built-in SQLite tracking for async jobs is thoughtful

### What I Would Improve

1. **Documentation:** Add more inline comments in complex functions
2. **Error Messages:** More descriptive error messages for API failures
3. **Progress Indicators:** Add progress bars for long-running operations
4. **Preset Discovery:** CLI command to show preset details (not just names)
5. **Example Gallery:** Include sample outputs in the repository

### Comparison to Other AI Tools

**vs. Suno/Udio:**
- More control over technical parameters (BPM, temperature)
- Better for developers/technical users
- Less polished UI but more flexible

**vs. Runway/Pika:**
- Similar video quality
- More provider options
- Better for batch processing

**vs. Stable Diffusion:**
- Similar architecture (provider registry pattern)
- More focused on audio/video vs images
- Better integration between modalities

---

## 6. Links

### YouTube Videos
- **Main Submission:** https://youtu.be/YOUR_VIDEO_ID_HERE
- **Bonus Video:** https://youtu.be/YOUR_BONUS_VIDEO_ID_HERE

### GitHub Repository
- **Fork/Branch:** https://github.com/YOUR_USERNAME/trp1-ai-artist

---

## 7. Additional Notes

### Time Breakdown
- Environment Setup: 15 minutes
- Codebase Exploration: 35 minutes
- Content Generation: 25 minutes
- Documentation: 45 minutes
- **Total:** 2 hours

### Files Generated
```
output/
├── music/
│   ├── lyria_20260202_143022.wav (1.2 MB)
│   └── lyria_20260202_143155.wav (1.8 MB)
├── video/
│   ├── veo_20260202_143445.mp4 (2.5 MB)
│   └── veo_20260202_143612.mp4 (2.3 MB)
└── combined/
    └── nature_jazz.mp4 (2.8 MB)
```

### Screenshots
(Include screenshots of your generated content here)

---

## Conclusion

This challenge was an excellent exercise in:
- Exploring unfamiliar codebases
- Understanding provider abstraction patterns
- Working with AI generation APIs
- Combining multiple modalities (audio + video)

The codebase is well-structured and demonstrates good software engineering practices. The provider registry pattern is particularly elegant and makes the system highly extensible.

EOF
```

### 4.3 Submission Checklist

Before submitting, ensure you have:

- [ ] `SUBMISSION.md` file completed
- [ ] At least 1 audio file generated
- [ ] At least 1 video file generated
- [ ] (Bonus) 1 combined music video
- [ ] YouTube video(s) uploaded (unlisted or public)
- [ ] YouTube links added to SUBMISSION.md
- [ ] GitHub repository link (if forked)
- [ ] All commands documented
- [ ] Challenges and solutions documented
- [ ] Insights and learnings documented

---

## 🎯 Tips for Success

1. **Start Simple:** Use presets first before custom prompts
2. **Document Everything:** Keep notes as you explore
3. **Read the Code:** The best documentation is in the source
4. **Test Incrementally:** Generate one piece at a time
5. **Use Verbose Mode:** Add `-v` flag for debugging
6. **Check Output Directory:** Files are saved to `output/`
7. **Time Management:** Allocate 30 min per section
8. **Ask for Help:** If stuck >15 min, ask questions

---

## 🐛 Common Issues & Solutions

### Issue: "API key not found"
**Solution:** Check your `.env` file is in the project root and has the correct format

### Issue: "Module not found"
**Solution:** Run `uv sync` again to ensure all dependencies are installed

### Issue: "Generation failed"
**Solution:** Check your API key is valid and has quota remaining

### Issue: "FFmpeg not found"
**Solution:** Install FFmpeg: `sudo apt install ffmpeg` (Linux) or `brew install ffmpeg` (Mac)

### Issue: "Output file not found"
**Solution:** Check the `output/` directory - files are organized by type and timestamp

---

## 📚 Additional Resources

- **Google AI Studio:** https://aistudio.google.com
- **Lyria Documentation:** https://ai.google.dev/gemini-api/docs/music-generation
- **Veo Documentation:** https://ai.google.dev/gemini-api/docs/video-generation
- **AIMLAPI Docs:** https://docs.aimlapi.com
- **FFmpeg Guide:** https://ffmpeg.org/ffmpeg.html

---

## 🎓 Grading Rubric

| Category | Points | What's Evaluated |
|----------|--------|------------------|
| Environment Setup & Configuration | 25 | API setup, working installation |
| Codebase Exploration & Documentation | 25 | Depth of understanding, quality of artifacts |
| Content Generation | 15 | Successfully generated audio/video |
| Troubleshooting & Persistence | 20 | Documented challenges, workarounds |
| Curiosity & Extra Effort | 15 | Exploration beyond requirements |
| **Total** | **100** | |

---

Good luck! Remember: We're measuring your exploration, comprehension, and persistence—not just the final output. 🚀
