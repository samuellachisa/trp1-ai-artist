# Troubleshooting Guide

## Common Issues and Solutions

### 🔑 API Key Issues

#### Issue: "API key not found" or "Authentication failed"

**Symptoms:**
```
Error: GEMINI_API_KEY not found in environment
```

**Solutions:**
1. Check `.env` file exists in project root:
   ```bash
   ls -la .env
   ```

2. Verify `.env` file format:
   ```bash
   cat .env
   ```
   Should look like:
   ```
   GEMINI_API_KEY=AIzaSyXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
   ```

3. No quotes, no spaces around `=`:
   ```
   ✅ GEMINI_API_KEY=AIzaSy...
   ❌ GEMINI_API_KEY = "AIzaSy..."
   ❌ GEMINI_API_KEY="AIzaSy..."
   ```

4. Restart your terminal after editing `.env`

5. Verify API key is valid:
   - Go to https://aistudio.google.com/apikey
   - Check if key is active
   - Generate new key if needed

---

### 📦 Installation Issues

#### Issue: "Module not found" or "Import error"

**Symptoms:**
```
ModuleNotFoundError: No module named 'google.genai'
```

**Solutions:**
1. Re-run installation:
   ```bash
   uv sync
   ```

2. Check Python version:
   ```bash
   python --version  # Should be 3.12+
   ```

3. Verify virtual environment:
   ```bash
   ls -la .venv
   ```

4. Clear cache and reinstall:
   ```bash
   rm -rf .venv
   uv sync
   ```

#### Issue: "uv: command not found"

**Solutions:**
1. Install uv:
   ```bash
   # Linux/Mac
   curl -LsSf https://astral.sh/uv/install.sh | sh
   
   # Or with pip
   pip install uv
   ```

2. Restart terminal after installation

3. Verify installation:
   ```bash
   uv --version
   ```

---

### 🎵 Music Generation Issues

#### Issue: "No audio data received" from Lyria

**Symptoms:**
```
Error: No audio data received
```

**Solutions:**
1. Check API quota:
   - Visit https://aistudio.google.com
   - Check usage limits

2. Try shorter duration:
   ```bash
   uv run ai-content music --style jazz --provider lyria --duration 10
   ```

3. Simplify prompt:
   ```bash
   uv run ai-content music --prompt "jazz music" --provider lyria --duration 15
   ```

4. Check network connection:
   ```bash
   ping google.com
   ```

5. Enable verbose logging:
   ```bash
   uv run ai-content -v music --style jazz --provider lyria --duration 30
   ```

#### Issue: MiniMax generation takes too long

**Symptoms:**
- Command hangs for >5 minutes
- No progress updates

**Solutions:**
1. This is normal! MiniMax is async and can take 5-15 minutes

2. Check job status:
   ```bash
   # Note the generation_id from the output
   uv run ai-content music-status <generation_id>
   ```

3. List all jobs:
   ```bash
   uv run ai-content jobs
   ```

4. Sync pending jobs:
   ```bash
   uv run ai-content jobs-sync
   ```

---

### 🎬 Video Generation Issues

#### Issue: "Video generation failed" with Veo

**Symptoms:**
```
Error: Video generation failed
```

**Solutions:**
1. Check API quota (same as music)

2. Try simpler prompt:
   ```bash
   uv run ai-content video --prompt "sunset over ocean" --provider veo --duration 5
   ```

3. Use a preset:
   ```bash
   uv run ai-content video --style nature --provider veo --duration 5
   ```

4. Reduce duration:
   ```bash
   uv run ai-content video --style nature --provider veo --duration 3
   ```

5. Check aspect ratio format:
   ```bash
   # Correct formats
   --aspect 16:9
   --aspect 9:16
   --aspect 1:1
   --aspect 21:9
   ```

---

### 🎥 FFmpeg Issues

#### Issue: "ffmpeg: command not found"

**Solutions:**
1. Install FFmpeg:
   ```bash
   # Ubuntu/Debian
   sudo apt update
   sudo apt install ffmpeg
   
   # macOS
   brew install ffmpeg
   
   # Fedora
   sudo dnf install ffmpeg
   ```

2. Verify installation:
   ```bash
   ffmpeg -version
   ```

#### Issue: "Invalid data found when processing input"

**Symptoms:**
```
Error: Invalid data found when processing input
```

**Solutions:**
1. Check file paths are correct:
   ```bash
   ls -lh output/video/
   ls -lh output/music/
   ```

2. Verify files are not corrupted:
   ```bash
   # Check video
   ffmpeg -i output/video/veo_*.mp4 -f null -
   
   # Check audio
   ffmpeg -i output/music/lyria_*.wav -f null -
   ```

3. Use absolute paths:
   ```bash
   ffmpeg -i /full/path/to/video.mp4 \
          -i /full/path/to/audio.wav \
          -c:v copy -c:a aac -shortest output.mp4
   ```

4. Try re-encoding:
   ```bash
   ffmpeg -i video.mp4 -i audio.wav \
          -c:v libx264 -c:a aac -shortest output.mp4
   ```

---

### 📁 File Not Found Issues

#### Issue: "Generated files not found"

**Symptoms:**
- Command succeeds but can't find output files
- Empty output directory

**Solutions:**
1. Check output directory:
   ```bash
   ls -lR output/
   ```

2. Look for files with timestamps:
   ```bash
   find output/ -name "*.wav" -o -name "*.mp4"
   ```

3. Check current directory:
   ```bash
   pwd  # Should be in trp1-ai-artist/
   ```

4. Create output directory if missing:
   ```bash
   mkdir -p output/music output/video output/combined
   ```

5. Check file permissions:
   ```bash
   ls -la output/
   ```

---

### 🌐 Network Issues

#### Issue: "Connection timeout" or "Network error"

**Solutions:**
1. Check internet connection:
   ```bash
   ping google.com
   curl -I https://generativelanguage.googleapis.com
   ```

2. Check firewall settings:
   - Ensure ports 443 (HTTPS) and 80 (HTTP) are open
   - Check corporate proxy settings

3. Try with VPN disabled (if using one)

4. Increase timeout (if available):
   ```bash
   export HTTPX_TIMEOUT=300  # 5 minutes
   ```

5. Check API status:
   - Visit https://status.cloud.google.com

---

### 💾 Storage Issues

#### Issue: "No space left on device"

**Solutions:**
1. Check disk space:
   ```bash
   df -h
   ```

2. Clean up old files:
   ```bash
   # Remove old generated files
   rm output/music/lyria_202602*.wav
   rm output/video/veo_202602*.mp4
   ```

3. Reduce generation duration:
   ```bash
   # Shorter files = less space
   --duration 15  # instead of 60
   ```

---

### 🐍 Python Version Issues

#### Issue: "Python version not supported"

**Symptoms:**
```
Error: Python 3.12+ required
```

**Solutions:**
1. Check Python version:
   ```bash
   python --version
   python3 --version
   ```

2. Install Python 3.12+:
   ```bash
   # Ubuntu/Debian
   sudo apt install python3.12
   
   # macOS
   brew install python@3.12
   ```

3. Use pyenv:
   ```bash
   pyenv install 3.12.0
   pyenv local 3.12.0
   ```

---

### 🔍 Debugging Tips

#### Enable Verbose Logging

```bash
# Add -v flag to any command
uv run ai-content -v music --style jazz --provider lyria --duration 30
```

#### Check Logs

```bash
# Look for error messages in output
uv run ai-content music --style jazz --provider lyria --duration 30 2>&1 | tee generation.log
```

#### Test Individual Components

```bash
# Test API key
python -c "import os; from dotenv import load_dotenv; load_dotenv(); print(os.getenv('GEMINI_API_KEY'))"

# Test imports
python -c "from google import genai; print('OK')"

# Test CLI
uv run ai-content --help
```

#### Check Provider Status

```bash
# List providers
uv run ai-content list-providers

# List presets
uv run ai-content list-presets
```

---

### 📞 Getting Help

If you're still stuck after trying these solutions:

1. **Check the documentation:**
   - `README.md` - Package overview
   - `CHALLENGE_GUIDE.md` - Detailed instructions
   - `QUICK_REFERENCE.md` - Command reference

2. **Review example code:**
   - Look in `examples/` directory
   - Run example scripts: `python examples/01_basic_music.py jazz`

3. **Read the source code:**
   - Provider implementations: `src/ai_content/providers/`
   - CLI commands: `src/ai_content/cli/main.py`

4. **Check error messages carefully:**
   - Read the full error message
   - Look for specific file/line numbers
   - Search for error message online

5. **Ask for help:**
   - Describe what you tried
   - Include error messages
   - Share relevant code/commands

---

## Quick Diagnostic Checklist

Run through this checklist when encountering issues:

- [ ] `.env` file exists and has correct format
- [ ] API key is valid and active
- [ ] Dependencies installed (`uv sync`)
- [ ] Python version is 3.12+
- [ ] Internet connection is working
- [ ] Disk space is available
- [ ] Output directory exists
- [ ] Command syntax is correct
- [ ] Verbose logging enabled (`-v`)
- [ ] Error message read carefully

---

## Emergency Reset

If everything is broken, try this complete reset:

```bash
# 1. Clean everything
rm -rf .venv
rm -rf output/*

# 2. Reinstall
uv sync

# 3. Verify .env
cat .env

# 4. Test basic command
uv run ai-content --help

# 5. Try simple generation
uv run ai-content music --style jazz --provider lyria --duration 10
```

---

## Still Having Issues?

Document your problem clearly:

1. **What you're trying to do:**
   - Command you're running
   - Expected outcome

2. **What's happening:**
   - Exact error message
   - When it occurs

3. **What you've tried:**
   - Solutions attempted
   - Results of each attempt

4. **Your environment:**
   - OS and version
   - Python version
   - uv version

This information will help others help you!
