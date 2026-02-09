# Deployment Guide for HuggingFace Spaces

## Prerequisites

1. **HuggingFace Account**: Sign up at [huggingface.co](https://huggingface.co)
2. **API Keys Ready**:
   - OpenAI API key
   - GitHub Personal Access Token
   - GitHub repository for tickets

## Step-by-Step Deployment

### 1. Create a New Space

1. Go to [HuggingFace Spaces](https://huggingface.co/spaces)
2. Click **"Create new Space"**
3. Configure:
   - **Space name**: `tesla-cybertruck-support` (or your choice)
   - **License**: MIT
   - **Select SDK**: **Streamlit**
   - **Hardware**: CPU Basic (free tier is sufficient)
4. Click **"Create Space"**

### 2. Clone Your Space Repository

```bash
# Clone the space repository
git clone https://huggingface.co/spaces/YOUR_USERNAME/YOUR_SPACE_NAME
cd YOUR_SPACE_NAME

# Copy all files from your local project
cp -r /path/to/rag/* .
```

Or use the existing repository:

```bash
cd /home/dev/projects/masters_ai/rag

# Add HuggingFace as a remote
git init  # if not already initialized
git remote add hf https://huggingface.co/spaces/YOUR_USERNAME/YOUR_SPACE_NAME
```

### 3. Configure Secrets

In your Space settings:

1. Go to **Settings** → **Repository secrets**
2. Add the following secrets:

| Secret Name | Value | Example |
|------------|-------|---------|
| `OPENAI_API_KEY` | Your OpenAI API key | `sk-proj-...` |
| `GITHUB_TOKEN` | Your GitHub token | `ghp_...` |
| `GITHUB_REPO` | Your repository | `username/repo-name` |

Optional secrets (if different from defaults):
- `COMPANY_NAME`
- `COMPANY_EMAIL`
- `COMPANY_PHONE`

### 4. Prepare for Deployment

Create a `.streamlit/secrets.toml` file for HuggingFace (this will be populated from secrets):

```bash
mkdir -p .streamlit
```

The app will automatically use environment variables from HuggingFace secrets.

### 5. Push to HuggingFace

```bash
# Add all files
git add .

# Commit
git commit -m "Initial deployment of Tesla Cybertruck Support System"

# Push to HuggingFace
git push hf main
```

### 6. Index Documents

After deployment, you need to index the documents **once**:

**Option A: Use HuggingFace Terminal**
1. Go to your Space page
2. Click **"Files and versions"** → **"Terminal"**
3. Run:
   ```bash
   python scripts/index_documents.py
   ```

**Option B: Pre-index Locally**
1. Run indexing locally:
   ```bash
   source venv/bin/activate
   python scripts/index_documents.py
   ```
2. Commit the `chroma_db/` folder:
   ```bash
   git add chroma_db/
   git commit -m "Add pre-indexed vector database"
   git push hf main
   ```

> [!WARNING]
> The `chroma_db/` folder can be large. For production, consider using HuggingFace Datasets or a cloud vector database.

### 7. Verify Deployment

1. Your Space will build automatically (takes 2-5 minutes)
2. Once ready, click **"App"** to view
3. Test the chatbot:
   - Ask a question about Cybertruck
   - Verify citations appear
   - Try creating a support ticket

## Troubleshooting

### Build Fails

**Check logs** in the Space's "Logs" tab.

Common issues:
- Missing dependencies: Verify `requirements.txt`
- Python version: HuggingFace uses Python 3.10 by default
- Memory issues: Upgrade to better hardware tier

### App Crashes on Startup

**Possible causes:**
1. **Missing secrets**: Verify all secrets are set
2. **No vector database**: Run indexing script
3. **Import errors**: Check all dependencies installed

### Slow Performance

**Solutions:**
1. Upgrade to **CPU Upgrade** or **GPU** hardware
2. Reduce `TOP_K_RESULTS` in config
3. Use smaller embedding model

### Vector Database Not Persisting

HuggingFace Spaces have ephemeral storage. Solutions:

1. **Commit the database**:
   ```bash
   git add chroma_db/
   git commit -m "Add vector database"
   git push hf main
   ```

2. **Use HuggingFace Datasets**:
   - Store embeddings in a dataset
   - Load on startup

3. **Re-index on startup** (slower):
   - Add indexing to app startup
   - Cache with `@st.cache_resource`

## Advanced Configuration

### Custom Domain

1. Go to Space settings
2. Add custom domain (requires HuggingFace Pro)

### Analytics

Add analytics to track usage:

```python
# In app.py
import streamlit as st

# Add to sidebar
st.sidebar.markdown("[![HuggingFace](https://img.shields.io/badge/🤗-HuggingFace-yellow)](https://huggingface.co/spaces/YOUR_USERNAME/YOUR_SPACE)")
```

### Rate Limiting

Add rate limiting to prevent abuse:

```python
# In config.py
MAX_REQUESTS_PER_HOUR = 100
```

## Maintenance

### Update Code

```bash
# Make changes locally
git add .
git commit -m "Update: description of changes"
git push hf main
```

### Monitor Usage

1. Check Space analytics in HuggingFace dashboard
2. Monitor OpenAI API usage
3. Check GitHub Issues for tickets

### Update Documents

1. Add new PDFs to `datasource/`
2. Re-run indexing:
   ```bash
   python scripts/index_documents.py
   ```
3. Commit and push:
   ```bash
   git add datasource/ chroma_db/
   git commit -m "Update documentation"
   git push hf main
   ```

## Cost Considerations

### Free Tier Limits

- **HuggingFace**: CPU Basic is free, limited concurrent users
- **OpenAI**: Pay per token (~$0.01 per 1K tokens for GPT-4)
- **GitHub**: Free for public repositories

### Estimated Costs

For moderate usage (100 queries/day):
- OpenAI: ~$5-10/month
- HuggingFace: Free (CPU Basic)
- GitHub: Free

### Cost Optimization

1. **Use GPT-3.5-turbo** instead of GPT-4 (10x cheaper)
2. **Reduce context size**: Lower `TOP_K_RESULTS`
3. **Cache responses**: Add caching for common queries
4. **Set token limits**: Reduce `MAX_TOKENS`

## Security Best Practices

1. **Never commit `.env` file**: Already in `.gitignore`
2. **Use HuggingFace secrets**: Don't hardcode API keys
3. **Rotate tokens regularly**: Update GitHub token periodically
4. **Monitor API usage**: Set up billing alerts in OpenAI
5. **Validate inputs**: Already implemented in ticket manager

## Support

- **HuggingFace Docs**: [huggingface.co/docs/hub/spaces](https://huggingface.co/docs/hub/spaces)
- **Streamlit Docs**: [docs.streamlit.io](https://docs.streamlit.io)
- **OpenAI Docs**: [platform.openai.com/docs](https://platform.openai.com/docs)

---

**Ready to deploy!** 🚀

Follow the steps above and your Tesla Cybertruck Support System will be live on HuggingFace Spaces.
