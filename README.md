# Preachers Study Module

A beautiful, scholarly scripture study tool powered by Claude AI. Enter any Bible verse and receive deep theological analysis including original language studies, historical context, and sermon preparation guidance.

## Features

- **8 Study Perspectives:** Overview, Greek, Hebrew, Connections, History, Culture, Questions, Sermon Seeds
- **Beautiful Design:** Elegant dark theme inspired by classical theological scholarship
- **Fast & Responsive:** Instant access to deep biblical analysis
- **Secure Backend:** API key safely stored on Netlify (not exposed in browser)
- **Free Hosting:** Deploy for free on Netlify

## Quick Start

### For Users
1. Visit your deployed site URL
2. Enter a scripture reference (e.g., "John 3:16")
3. Click "Study"
4. Select different tabs to explore different perspectives
5. Use the quick buttons for popular verses

### For Developers

#### Option 1: Deploy to Netlify (Recommended)
```bash
# 1. Push to GitHub
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_USERNAME/preachers-study.git
git push -u origin main

# 2. Connect to Netlify
# - Go to netlify.com
# - Click "Import an existing project"
# - Select your GitHub repo
# - Add ANTHROPIC_API_KEY environment variable
# - Deploy!
```

#### Option 2: Local Development
```bash
# Install dependencies
npm install

# Set up environment variable
export ANTHROPIC_API_KEY="your-api-key-here"

# Run locally
netlify dev

# Visit http://localhost:8888
```

## What's Fixed From Original

| Issue | Original | Fixed |
|-------|----------|-------|
| **API Key Security** | Hardcoded in frontend | Stored in Netlify environment variables |
| **CORS Error** | Direct browser API calls failed | Netlify Function proxy |
| **Selector Error** | Could crash on missing elements | Added safety checks |
| **Production Ready** | Not deployable | Full Netlify configuration included |

## File Structure

```
.
├── index.html                 # Frontend application
├── netlify.toml              # Netlify configuration
├── package.json              # Dependencies
├── netlify/
│   └── functions/
│       └── study.js          # Backend API proxy
├── README.md                 # This file
└── DEPLOYMENT_GUIDE.md       # Detailed deployment instructions
```

## Configuration

### Environment Variables (Set in Netlify)
- `ANTHROPIC_API_KEY` - Your Anthropic API key

### Customization

**Change Claude Model** (in `netlify/functions/study.js`):
```javascript
model: 'claude-3-5-sonnet-20241022'  // Change this
```

**Adjust Response Length** (in `netlify/functions/study.js`):
```javascript
max_tokens: 2000  // Increase for longer responses
```

**Add More Quick Verses** (in `index.html`):
```html
<button class="qv" data-v="Your Scripture">Your Scripture</button>
```

## Cost

- **Hosting:** Free on Netlify
- **API:** ~$0.01-0.05 per study request (Claude API pricing)

Monitor usage in your Anthropic dashboard to control costs.

## Troubleshooting

**"API key not configured"**
- Add `ANTHROPIC_API_KEY` to Netlify environment variables

**"Failed to get response"**
- Check your API key is valid at console.anthropic.com
- Verify your Anthropic account has available credits

**Site loads but buttons don't work**
- Open browser DevTools (F12)
- Check Console tab for errors
- Verify netlify.toml is in root directory

## Browser Support

- Chrome/Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support
- Mobile browsers: ✅ Responsive design

## License

MIT

## Author

Demetrick Andrews & Faith Outreach Arkansas

---

**Need help?** See `DEPLOYMENT_GUIDE.md` for detailed instructions.
