Cyber Playground 2.0 — Quick Start

1) Terminal Playground (Python)
   - File: terminal_playground.py
   - Run:  python3 terminal_playground.py --name "Your Name"
   - Tip: Press Ctrl+C to exit. On Windows, it should work in Windows Terminal.
          If animation is choppy, enlarge the terminal and try again.

2) Terminal Playground (PowerShell, Windows)
   - File: CyberPlayground.ps1
   - Run:  PowerShell: Set-ExecutionPolicy -Scope Process Bypass
           .\CyberPlayground.ps1 -Name "Your Name"

3) Notion Widget (HTML/JS)
   - File: cyber_widget.html
   - To use in Notion, you need a public URL. Options:
      a) GitHub Pages: put the file in a repo and enable Pages.
      b) Netlify/Surge/Glitch: drag-drop to deploy and get a URL.
   - Once you have a URL, embed in Notion:
     /embed  -> paste: https://your-host/cyber_widget.html?name=YourName
   - You can change the greeting by editing '?name=YourName'.

Enjoy your rainbow letters, emojis, and code rain!