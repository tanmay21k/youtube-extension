# YouTube Video Focus

A Chrome extension that helps you stay focused while watching YouTube by blacking out all content except the video player.

## Description

This extension removes distractions on YouTube by hiding everything except the video you're watching. It's perfect for:

- Minimizing distractions while learning
- Reducing cognitive load from recommended videos
- Focusing on educational content
- Improving viewing experience

## Features

- **Focus Mode**: Click "Focus on Video" to hide all YouTube recommendations and comments
- **Revert to Normal**: Restore the normal YouTube interface anytime with one click
- **Simple UI**: Intuitive popup with two easy-to-use buttons

## Installation

### From Source (Development)

1. Clone this repository or download the source files
2. Open Chrome and navigate to `chrome://extensions/`
3. Enable "Developer mode" (toggle in the top-right corner)
4. Click "Load unpacked"
5. Select the project directory

### Files

- `manifest.json` - Extension configuration and permissions
- `popup.html` - Extension popup interface
- `popup.js` - Popup button functionality
- `background.js` - Background service worker

## Usage

1. Click the extension icon in your Chrome toolbar
2. Click **"Focus on Video"** to hide distracting content
3. Click **"Revert to Normal"** to restore the standard YouTube layout

## Permissions

This extension requires:

- `activeTab` - To detect the active YouTube tab
- `scripting` - To inject focus/revert scripts into the page

## Author

Created by Tanmay Kulkarni

## License

MIT License - Feel free to modify and distribute
