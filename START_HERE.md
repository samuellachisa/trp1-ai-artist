# 🚀 START HERE - TRP1 Challenge

Welcome to the TRP1 AI-Content Generation Challenge! This document will guide you through getting started.

## 📚 Documentation Overview

We've created several guides to help you succeed:

| Document | Purpose | When to Use |
|----------|---------|-------------|
| **START_HERE.md** (this file) | Quick orientation | Read first! |
| **CHALLENGE_GUIDE.md** | Complete walkthrough | Main reference |
| **QUICK_REFERENCE.md** | Command cheat sheet | During work |
| **SUBMISSION_TEMPLATE.md** | Report template | For submission |
| **TROUBLESHOOTING.md** | Problem solving | When stuck |
| **README.md** | Package documentation | For deep dives |

## ⚡ 5-Minute Quick Start

### 1. Get Your API Key (2 minutes)

Visit https://aistudio.google.com/apikey and:
1. Sign in with Google
2. Click "Get API Key" or "Create API Key"
3. Copy the key (starts with `AIzaSy...`)

### 2. Configure Environment (1 minute)

```bash
# Edit .env file
nano .env

# Add your key (no quotes!)
GEMINI_API_KEY=AIzaSyXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX

# Save and exit (Ctrl+X, then Y, then Enter)
```

### 3. Test Installation (1 minute)

```bash
# Verify CLI works
uv run ai-content --help

# List available options
uv run ai-content list-providers
uv run ai-content list-presets
```

### 4. Generate Your First Content (1 minute)

```bash
# Generate music (takes ~30 seconds)
uv run ai-content music --style jazz --provider lyria --duration 30

# Generate video (takes ~30 seconds)
uv run ai-content video --style nature --provider veo --duration 5
```

**Output location:** Check `output/music/` and `output/video/` directories!

## 📋 Challenge Structure

The challenge has 4 parts (30 minutes each):

### Part 1: Environment Setup ✅
- [x] Clone repository (done!)
- [x] Install dependencies (done!)
- [ ] Get API key
- [ ] Configure `.env`
- [ ] Verify installation

**Time:** 30 minutes  
**Guide:** See CHALLENGE_GUIDE.md Part 1

### Part 2: Codebase Exploration 🔍
- [ ] Understand package structure
- [ ] Learn provider capabilities
- [ ] Explore preset system
- [ ] Document findings

**Time:** 30 minutes  
**Guide:** See CHALLENGE_GUIDE.md Part 2

### Part 3: Content Generation 🎨
- [ ] Generate audio (instrumental)
- [ ] Generate video
- [ ] (Bonus) Combine into music video
- [ ] (Bonus) Generate with vocals

**Time:** 30 minutes  
**Guide:** See CHALLENGE_GUIDE.md Part 3

### Part 4: Submission 📤
- [ ] Upload to YouTube
- [ ] Complete SUBMISSION.md
- [ ] Add links
- [ ] Submit

**Time:** 30 minutes  
**Guide:** See CHALLENGE_GUIDE.md Part 4

## 🎯 Success Criteria

To complete the challenge successfully, you need:

**Minimum Requirements:**
- ✅ Working environment setup
- ✅ At least 1 audio file generated
- ✅ At least 1 video file generated
- ✅ SUBMISSION.md completed
- ✅ YouTube video uploaded

**Bonus Points:**
- 🌟 Combined music video
- 🌟 Multiple providers tested
- 🌟 Custom prompts explored
- 🌟 Code insights documented
- 🌟 Extra explorations

## 🗺️ Recommended Path

### For Beginners (Safe Path)
1. Use presets only
2. Start with short durations (10-15s)
3. Test one provider at a time
4. Document everything as you go

```bash
# Example workflow
uv run ai-content music --style jazz --provider lyria --duration 15
uv run ai-content video --style nature --provider veo --duration 5
```

### For Experienced Users (Fast Path)
1. Jump straight to custom prompts
2. Test multiple providers
3. Experiment with parameters
4. Create complex combinations

```bash
# Example workflow
uv run ai-content music --prompt "Epic cinematic orchestral" --provider lyria --bpm 100 --duration 45
uv run ai-content video --prompt "Dragon flying over mountains" --provider veo --aspect 21:9 --duration 5
```

## 🆘 When You Get Stuck

### Quick Fixes
1. **Check QUICK_REFERENCE.md** for command syntax
2. **Check TROUBLESHOOTING.md** for common issues
3. **Enable verbose mode:** Add `-v` flag to commands
4. **Check output directory:** `ls -lR output/`

### Debugging Steps
```bash
# 1. Verify environment
cat .env

# 2. Test API key
python -c "import os; from dotenv import load_dotenv; load_dotenv(); print(os.getenv('GEMINI_API_KEY'))"

# 3. Check installation
uv run ai-content --help

# 4. Try simple command
uv run ai-content music --style jazz --provider lyria --duration 10
```

### Still Stuck?
- Read error messages carefully
- Check TROUBLESHOOTING.md
- Review example code in `examples/`
- Ask for help (describe what you tried)

## 📊 Time Management Tips

### Hour 1 (Setup + Exploration)
- 0:00-0:30 - Environment setup
- 0:30-1:00 - Codebase exploration

**Goal:** Understand the system and have working setup

### Hour 2 (Generation + Submission)
- 1:00-1:30 - Content generation
- 1:30-2:00 - Documentation and submission

**Goal:** Create content and complete submission

### Time-Saving Tips
- Use presets instead of custom prompts
- Start with short durations (10-15s)
- Document as you go (don't wait until end)
- Use SUBMISSION_TEMPLATE.md
- Copy-paste commands from QUICK_REFERENCE.md

## 🎓 What We're Evaluating

| Category | Weight | Focus |
|----------|--------|-------|
| **Setup & Config** | 25% | Can you configure the environment? |
| **Exploration** | 25% | Do you understand the codebase? |
| **Generation** | 15% | Can you generate content? |
| **Troubleshooting** | 20% | How do you solve problems? |
| **Curiosity** | 15% | Do you explore beyond requirements? |

**Remember:** We care more about your process than perfect output!

## 📝 Documentation Tips

### As You Work
- Keep a terminal log: `script -a session.log`
- Take screenshots of interesting findings
- Note down commands that work
- Document errors and solutions

### For Submission
- Use SUBMISSION_TEMPLATE.md as starting point
- Be specific about problems and solutions
- Include actual commands and outputs
- Show your thought process

## 🎬 Example Workflow

Here's a complete example workflow:

```bash
# 1. Setup (5 min)
cd trp1-ai-artist
nano .env  # Add API key
uv run ai-content --help

# 2. Explore (10 min)
uv run ai-content list-providers
uv run ai-content list-presets
cat src/ai_content/providers/google/lyria.py
cat src/ai_content/presets/music.py

# 3. Generate Music (5 min)
uv run ai-content music --style jazz --provider lyria --duration 30
uv run ai-content music --style blues --provider lyria --duration 30

# 4. Generate Video (5 min)
uv run ai-content video --style nature --provider veo --duration 5
uv run ai-content video --style space --provider veo --duration 5

# 5. Combine (5 min)
ffmpeg -i output/video/veo_*.mp4 -i output/music/lyria_*.wav \
       -c:v copy -c:a aac -shortest output/combined/final.mp4

# 6. Upload to YouTube (10 min)
# Use YouTube Studio web interface

# 7. Document (20 min)
cp SUBMISSION_TEMPLATE.md SUBMISSION.md
nano SUBMISSION.md  # Fill in details
```

## 🚦 Ready to Start?

### Pre-flight Checklist
- [ ] Read this document
- [ ] Have Google account ready
- [ ] Terminal open
- [ ] Text editor ready
- [ ] 2 hours available

### Next Steps
1. **Get API key** (if you haven't already)
2. **Configure `.env`** file
3. **Test installation** with `uv run ai-content --help`
4. **Open CHALLENGE_GUIDE.md** for detailed instructions
5. **Start generating!**

## 💡 Pro Tips

1. **Start simple** - Use presets before custom prompts
2. **Test incrementally** - One thing at a time
3. **Document everything** - You'll need it for submission
4. **Read error messages** - They usually tell you what's wrong
5. **Use verbose mode** - Add `-v` for debugging
6. **Check output directory** - Files are saved there
7. **Time yourself** - Stay on track
8. **Have fun!** - This is about learning

## 📞 Resources

- **Main Guide:** CHALLENGE_GUIDE.md
- **Commands:** QUICK_REFERENCE.md
- **Problems:** TROUBLESHOOTING.md
- **Template:** SUBMISSION_TEMPLATE.md
- **Examples:** `examples/` directory
- **Code:** `src/ai_content/` directory

## 🎉 Good Luck!

Remember:
- **Exploration** matters more than perfection
- **Process** matters more than output
- **Learning** matters more than speed
- **Persistence** matters more than success

You've got this! 🚀

---

**Ready?** Open CHALLENGE_GUIDE.md and let's begin!
