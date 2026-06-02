# ⌨️ Educational Keylogger Demo

## ⚠️ IMPORTANT LEGAL DISCLAIMER


## 🌐 Live Demo

**Try it live:** [https://task4-keylogger.onrender.com](https://task4-keylogger.onrender.com)

## What This Tool Does

This is an **educational demonstration** of how keyloggers work. It:

- Logs every key pressed in the test area
- Shows keystrokes in real-time
- Displays special keys (Enter, Space, Backspace, etc.)
- Allows downloading the keystroke log as a text file
- Works ONLY in your browser on your computer

## Features

- ✅ Start/Stop logging controls
- ✅ Real-time keystroke display
- ✅ Special key detection (Enter, Space, Backspace, Arrows, Tab, etc.)
- ✅ Keystroke counter
- ✅ Download log as .txt file
- ✅ Clear log button
- ✅ Timestamp tracking
- ✅ Educational explanation of how keyloggers work

## How to Use (Educational Demo)

1. Click **"Start Logging"**
2. Type in the test input area
3. Watch keystrokes appear in the log
4. Click **"Stop Logging"** when done
5. Click **"Download Log File"** to save the keystrokes

## Special Keys Displayed

| Key | Display |
|-----|---------|
| Enter | [ENTER] |
| Space | [SPACE] |
| Backspace | [BACKSPACE] |
| Tab | [TAB] |
| Escape | [ESC] |
| Arrow Keys | [UP], [DOWN], [LEFT], [RIGHT] |

## Why This Is Educational

Understanding how keyloggers work helps you:
- Recognize potential security threats
- Protect yourself from malicious software
- Learn about event handling in JavaScript
- Understand browser security mechanisms

## How It Works (Technical)

```javascript
// This is how keyloggers capture keystrokes
element.addEventListener('keydown', function(event) {
    // Record the key that was pressed
    logKeystroke(event.key);
});

Technologies Used
HTML5

CSS3

JavaScript (DOM Events, File API)

Legal and Ethical Use
✅ ACCEPTABLE USE:

Testing on your own computer

Learning about cybersecurity

Educational demonstrations

Security research (with proper authorization)

❌ UNACCEPTABLE USE:

Monitoring others without consent

Installing on someone else's device

Stealing passwords or personal information

Any malicious purpose

Author
Kotta Laya - Skill Craft Technology Intern

Date
May 2026
