# Deploy Grocery App to GitHub Pages

## Quick Command Line Deployment

### Prerequisites
- Git installed on your computer
- GitHub account created

### Steps

1. **Initialize Git in your project folder**
```bash
cd /path/to/your/project
git init
```

2. **Add your files**
```bash
git add index.html
git commit -m "Initial commit: Grocery app with AI and barcode scanning"
```

3. **Create a new repository on GitHub**
- Go to https://github.com/new
- Name it `grocery-app`
- Don't initialize with README
- Copy the repository URL

4. **Push to GitHub**
```bash
git remote add origin https://github.com/YOUR-USERNAME/grocery-app.git
git branch -M main
git push -u origin main
```

5. **Enable GitHub Pages**
- Go to your repository on GitHub
- Settings → Pages
- Source: main branch, / (root)
- Save

6. **Access your app**
Your app will be live at:
```
https://YOUR-USERNAME.github.io/grocery-app/
```

---

## Mobile Access

Once deployed, you can:
- Open the URL on your phone's browser
- Add to home screen for app-like experience:
  - **iPhone**: Safari → Share → "Add to Home Screen"
  - **Android**: Chrome → Menu (⋮) → "Add to Home Screen"

---

## Features That Work on Mobile

✓ Voice recognition (requires HTTPS - GitHub Pages provides this)
✓ Barcode scanning with camera
✓ Touch-friendly interface
✓ Responsive design
✓ AI assistant
✓ All tabs and features

---

## Updating Your App

When you make changes:

```bash
git add index.html
git commit -m "Update: description of changes"
git push
```

Changes will be live in 1-2 minutes.

---

## Troubleshooting

**Camera not working?**
- Make sure you're using HTTPS (GitHub Pages does this automatically)
- Grant camera permissions when prompted

**Voice not working?**
- Use Chrome, Edge, or Safari
- Grant microphone permissions

**App not loading?**
- Wait 2-3 minutes after first deployment
- Clear browser cache
- Check repository is public

---

## Security Note

Your Hugging Face API key is embedded in the code. For production use, consider:
1. Using environment variables
2. Setting up a backend proxy
3. Using API key restrictions on Hugging Face

For personal use, the current setup is fine.
