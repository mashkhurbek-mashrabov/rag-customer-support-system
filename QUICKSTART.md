# Quick Start Guide

## 🚀 Get Started in 5 Minutes

### Step 1: Setup Environment

```bash
# Run the setup script
./setup.sh
```

This will:
- Create a virtual environment
- Install all dependencies
- Set up the project

### Step 2: Configure API Keys

```bash
# Copy the example environment file
cp .env.example .env

# Edit with your actual keys
nano .env  # or use your preferred editor
```

Required values:
- `OPENAI_API_KEY`: Your OpenAI API key
- `GITHUB_TOKEN`: Your GitHub personal access token
- `GITHUB_REPO`: Your GitHub repository (e.g., `username/repo-name`)

### Step 3: Index Documents

```bash
# Activate virtual environment (if not already active)
source venv/bin/activate

# Run indexing script
python scripts/index_documents.py
```

This processes all PDFs and creates the vector database (~1-2 minutes).

### Step 4: Run the App

```bash
streamlit run app.py
```

The app will open at `http://localhost:8501`

## 🧪 Test the System

Try these example queries:

1. **Basic Question**: "What is the range of the Cybertruck?"
2. **Technical**: "How do I charge the Cybertruck?"
3. **Ticket**: "Create a support ticket about battery issues"

## 📤 Deploy to HuggingFace

```bash
# Initialize git (if not already done)
git init
git add .
git commit -m "Initial commit"

# Add HuggingFace remote
git remote add hf https://huggingface.co/spaces/YOUR_USERNAME/YOUR_SPACE_NAME

# Push to HuggingFace
git push hf main
```

Then add your API keys in the Space settings under "Settings > Repository secrets".

## ❓ Troubleshooting

**Import errors?**
- Make sure virtual environment is activated: `source venv/bin/activate`
- Reinstall dependencies: `pip install -r requirements.txt`

**No documents indexed?**
- Check that PDFs are in `datasource/` folder
- Run: `python scripts/index_documents.py`

**API errors?**
- Verify `.env` file has correct API keys
- Check OpenAI account has credits
- Verify GitHub token has `repo` scope

## 📚 Full Documentation

See [README.md](README.md) for complete documentation.
