# Setup Instructions

## Prerequisites
- Python 3.8 or higher
- Internet connection
- Google account (FREE - No credit card required!)

## Step-by-Step Setup

### 1. Get Your FREE Google Gemini API Key

1. Go to [https://aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)
2. Sign in with your Google account
3. Click **"Create API Key"** button
4. Select **"Create API key in new project"** or choose an existing project
5. Copy your API key
   - ✅ **100% FREE** - No credit card required!
   - ⚠️ **Important**: Keep this key secure and never share it publicly

### 2. Configure Environment Variables

**Option A: Using .env file (Recommended)**

1. Copy the example environment file:
   ```bash
   cp .env.example .env
   ```

2. Open `.env` in a text editor:
   ```bash
   nano .env
   # or
   vim .env
   # or use any text editor
   ```

3. Replace `your_api_key_here` with your actual API key:
   ```
   GEMINI_API_KEY=your-actual-api-key-here
   ```

4. Save the file

**Option B: Using environment variables directly**

Mac/Linux:
```bash
export GEMINI_API_KEY=your-actual-api-key-here
```

Windows (Command Prompt):
```cmd
set GEMINI_API_KEY=your-actual-api-key-here
```

Windows (PowerShell):
```powershell
$env:GEMINI_API_KEY="your-actual-api-key-here"
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

This will install:
- `google-generativeai` - Google Gemini AI API client
- `sentence-transformers` - For semantic similarity
- `numpy` - Numerical computations
- `matplotlib` - Visualization
- `python-dotenv` - Environment variable management

### 4. Verify Installation

Run the test script to verify everything is working:

```bash
python test_agents.py
```

Expected output:
```
Testing Claude AI Agent System...
================================================================================

1. Initializing agents...
✓ Agents initialized

2. Initializing distance calculator...
Loading sentence transformer model...
Model loaded successfully!
✓ Distance calculator ready

3. Running test iteration...
...
✓ All systems operational!
```

### 5. Run the Full System

```bash
python translation_agents.py
```

## Troubleshooting

### Error: "No API key provided"
- Make sure your `.env` file exists in the project root
- Verify the API key is set correctly in `.env`
- Check that there are no extra spaces around the key

### Error: "Invalid API key"
- Your API key may be incorrect or expired
- Generate a new key from Google AI Studio
- Make sure there are no extra spaces in the `.env` file

### Error: "Rate limit exceeded"
- You've exceeded the free tier limits (15 requests/minute)
- Wait a minute before running again
- The code already has 1s delays to prevent this

### Error: "Module not found"
- Dependencies not installed
- Run: `pip install -r requirements.txt`
- Consider using a virtual environment

### Error: "Permission denied on .env"
```bash
chmod 600 .env
```

## API Usage & Costs

✅ **Amazing News**: Google Gemini API is 100% FREE!

- **Cost**: $0.00 - Completely free
- **Free Tier Limits**:
  - 15 requests per minute
  - 1,500 requests per day
  - 1 million tokens per minute
- **No Credit Card**: No payment information required ever
- **Monitor Usage**: [https://aistudio.google.com/](https://aistudio.google.com/)

### Estimate per run:
- 100 iterations × 3 agents = 300 API calls
- Takes ~5-10 minutes to complete (with 1s delays)
- Well within free tier limits!

## Security Best Practices

1. ✅ **Never commit `.env` file** - Already in `.gitignore`
2. ✅ **Don't share your API key** - Treat it like a password
3. ✅ **Rotate keys regularly** - Generate new keys periodically
4. ✅ **Set usage limits** - Configure billing alerts in Anthropic Console
5. ✅ **Use environment variables** - Don't hardcode keys in code

## Virtual Environment (Recommended)

Using a virtual environment isolates dependencies:

**Create virtual environment:**
```bash
python -m venv venv
```

**Activate:**
- Mac/Linux: `source venv/bin/activate`
- Windows: `venv\Scripts\activate`

**Install dependencies:**
```bash
pip install -r requirements.txt
```

**Deactivate when done:**
```bash
deactivate
```

## Next Steps

Once setup is complete:
1. Read [README.md](README.md) for usage instructions
2. Review [PRD.md](PRD.md) for project details
3. Check [PROJECT_PROMPT.md](PROJECT_PROMPT.md) for original requirements

## Getting Help

- **Google AI Studio**: [https://aistudio.google.com/](https://aistudio.google.com/)
- **Gemini API Documentation**: [https://ai.google.dev/](https://ai.google.dev/)
- **API Reference**: [https://ai.google.dev/api/python/google/generativeai](https://ai.google.dev/api/python/google/generativeai)
- **Community Support**: [https://discuss.ai.google.dev/](https://discuss.ai.google.dev/)
