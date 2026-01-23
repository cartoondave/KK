# Year 6 Assessment Tracker - KK

GitHub Pages deployment with auto-sync to Google Sheets.

## Features
- Auto-loads data from Google Sheets on login
- Auto-syncs all changes to Google Sheets
- Works on any device, any browser
- No cache clearing needed
- Year 6 Australian Curriculum v9

## Deployment Instructions

### 1. Create GitHub Repository
```bash
# In your local terminal:
cd path/to/this/folder
git init
git add .
git commit -m "Initial commit - Year 6 KK Tracker"
git branch -M main
git remote add origin https://github.com/cartoondave/KK.git
git push -u origin main
```

### 2. Enable GitHub Pages
1. Go to https://github.com/cartoondave/KK/settings/pages
2. Under "Source", select "main" branch
3. Click "Save"
4. Wait 1-2 minutes for deployment
5. Your app will be live at: https://cartoondave.github.io/KK

### 3. Access Your App
- Open: https://cartoondave.github.io/KK
- Login with PIN: 1234
- Data automatically loads from Google Sheets
- All changes auto-sync to Google Sheets

### 4. Share with Colleagues
Just share the URL: https://cartoondave.github.io/KK
Everyone sees the same data from Google Sheets.

## Google Sheets URL
Pre-configured to: https://script.google.com/macros/s/AKfycbwVyHuNh-OR5EpElRfTeOC9rTVvznAtgr6j4Szy6LrZijsTVWhCwRcHp2DTJ1BjyhChBg/exec

## Updating the App
To update the code:
```bash
# Make your changes to the files
git add .
git commit -m "Description of changes"
git push
```
GitHub Pages will automatically redeploy in 1-2 minutes.

## Support
- Default PIN: 1234 (change in Settings)
- Clear cache if needed: Settings → Clear All Cache & Reload
- Test connection: Settings → Test Connection
