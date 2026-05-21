# Preachers Study Module - Netlify Deployment Guide

## What Was Fixed

Your original code had several critical issues that prevented it from working on Netlify:

### 1. **Security Issue: Exposed API Key**
- **Problem:** Your Anthropic API key was hardcoded in the frontend JavaScript
- **Risk:** Anyone could see your key in the browser and abuse your account
- **Solution:** API key is now stored securely in Netlify environment variables and only used on the backend

### 2. **CORS Error: "The string did not match the expected pattern"**
- **Problem:** The `anthropic-dangerous-direct-browser-access` header doesn't work in production browsers
- **Solution:** Created a Netlify Function that acts as a secure proxy between your frontend and Claude API

### 3. **Selector Error: Potential Runtime Crash**
- **Problem:** Line 128 could crash if a tab element with `data-t` attribute doesn't exist
- **Solution:** Added safety checks before querying selectors

## Project Structure

```
preachers-study/
├── index.html                 # Frontend (fixed)
├── netlify.toml              # Netlify configuration
├── package.json              # Dependencies
├── netlify/
│   └── functions/
│       └── study.js          # Backend API proxy (NEW)
└── DEPLOYMENT_GUIDE.md       # This file
```

## How It Works Now

1. **User enters scripture** → Frontend sends request to `/.netlify/functions/study`
2. **Netlify Function receives request** → Securely calls Claude API with your API key
3. **Claude API responds** → Function returns text to frontend
4. **Frontend displays result** → Beautiful formatted study appears

## Step-by-Step Deployment

### Step 1: Create a Netlify Account
1. Go to [netlify.com](https://netlify.com)
2. Click "Sign up" and create a free account
3. Verify your email

### Step 2: Connect Your GitHub Repository (Recommended)
1. Push this project to GitHub:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Preachers Study Module"
   git remote add origin https://github.com/YOUR_USERNAME/preachers-study.git
   git push -u origin main
   ```

2. In Netlify dashboard:
   - Click "Add new site" → "Import an existing project"
   - Select "GitHub"
   - Authorize Netlify to access your GitHub
   - Select the `preachers-study` repository
   - Click "Deploy site"

### Step 3: Set Your Anthropic API Key
1. In Netlify dashboard, go to your site
2. Click "Site settings" → "Build & deploy" → "Environment"
3. Click "Edit variables"
4. Add a new variable:
   - **Key:** `ANTHROPIC_API_KEY`
   - **Value:** Your Anthropic API key (get it from [console.anthropic.com](https://console.anthropic.com))
5. Click "Save"

### Step 4: Redeploy
1. In Netlify dashboard, go to "Deploys"
2. Click "Trigger deploy" → "Deploy site"
3. Wait for the deployment to complete (usually 30-60 seconds)

### Step 5: Test Your Site
1. Once deployment is complete, click the site URL
2. Enter a scripture reference (e.g., "John 3:16")
3. Click "Study"
4. Wait for the response (first request may take 10-15 seconds)

## Troubleshooting

### "API key not configured" Error
- **Solution:** Make sure you added `ANTHROPIC_API_KEY` to Netlify environment variables
- Go to Site settings → Build & deploy → Environment and verify it's there

### "Failed to get response from Claude API" Error
- **Possible causes:**
  - Your API key is invalid or expired
  - Your Anthropic account has no credits
  - The API is experiencing issues
- **Solution:** 
  - Check your API key at [console.anthropic.com](https://console.anthropic.com)
  - Ensure your account has available credits
  - Try again in a few minutes

### Function returns 404 or "Not Found"
- **Solution:** Make sure `netlify.toml` is in your root directory with correct function path

### Site loads but buttons don't work
- **Solution:** 
  - Open browser DevTools (F12)
  - Check the Console tab for error messages
  - Make sure the netlify.toml is deployed correctly

## Customization

### Change the Model
In `netlify/functions/study.js`, line 40, you can change:
```javascript
model: 'claude-3-5-sonnet-20241022'
```

Available models:
- `claude-3-5-sonnet-20241022` (recommended - fast & smart)
- `claude-3-opus-20250219` (most powerful but slower)
- `claude-3-haiku-20250307` (fastest but less capable)

### Adjust Response Length
In `netlify/functions/study.js`, line 41:
```javascript
max_tokens: 2000  // Change this number
```

Higher = longer responses but slower and more expensive

### Add More Quick Verses
In `index.html`, around line 45-50, add more buttons:
```html
<button class="qv" data-v="1 Corinthians 13:4-7">1 Corinthians 13:4-7</button>
```

## Cost Considerations

- **Netlify hosting:** FREE for this project
- **Claude API:** Paid per token used
  - Overview tab: ~1,500-2,000 tokens per request
  - Greek/Hebrew tabs: ~2,000-3,000 tokens per request
  - Sermon Seeds: ~3,000-4,000 tokens per request

**Estimate:** Each study request costs approximately $0.01-0.05 depending on the tab

Set up billing alerts in your Anthropic account to monitor usage.

## Security Notes

✅ **What's now secure:**
- API key is never exposed to the browser
- All API calls go through Netlify's secure backend
- Environment variables are encrypted

⚠️ **Still consider:**
- Add rate limiting if this becomes popular (to prevent API abuse)
- Consider adding authentication if you want to restrict access
- Monitor your Anthropic API usage to prevent unexpected bills

## Support

If you encounter issues:

1. Check the Netlify deployment logs:
   - Site → Deploys → Click the failed deploy → View logs

2. Check the function logs:
   - Site → Functions → Click "study" function → View logs

3. Check browser console (F12) for frontend errors

## Next Steps

1. **Deploy to production** following the steps above
2. **Test thoroughly** with various scripture references
3. **Monitor costs** in your Anthropic dashboard
4. **Share the URL** with your congregation or community
5. **Gather feedback** and iterate

---

**Created for:** Demetrick Andrews & Faith Outreach Arkansas  
**Last Updated:** 2026  
**License:** MIT
