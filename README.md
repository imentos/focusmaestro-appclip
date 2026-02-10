# Focus Maestro App Clip Website

This repository hosts the associated domain configuration for Focus Maestro's App Clip feature.

## Setup Instructions

1. Replace `YOUR_TEAM_ID` in `.well-known/apple-app-site-association` with your Apple Team ID
2. Replace `YOUR_APP_ID` in `index.html` with your App Store app ID
3. Push to GitHub
4. Enable GitHub Pages
5. Configure custom domain (optional)

## Files

- `.well-known/apple-app-site-association` - Required for App Clip verification
- `index.html` - Landing page for web visitors

## Associated Domain

After setup, add to Xcode:
- `appclips:username.github.io` (or your custom domain)
