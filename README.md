# ComputerHand

**English** · [العربية](README.ar.md)

ComputerHand gives the AI app you already use a hand on your Windows PC. You ask in plain words; it opens programs, clicks, types and fills in settings while you watch.

It works with **Antigravity, Claude Code, Codex, Cursor, Gemini CLI and OpenCode**, and it is **free for personal use**.

### [⬇ Download ComputerHand for Windows](https://github.com/montasrrm-create/ComputerHand-Download/releases/latest/download/ComputerHand-Setup.exe)

Windows 10 or 11, 64-bit · 42 MB · nothing else to install

![ComputerHand using the Windows calculator, with an orange frame around the screen](images/working.png)

*An orange frame shows whenever ComputerHand is in control of the screen.*

## Set it up

**1. Run the file you downloaded.** If Windows shows "Windows protected your PC", press **More info**, then **Run anyway**. This appears because the file is not code-signed.

**2. Press the green install button (تثبيت).** The installer checks your PC first and shows a tick next to everything that is ready.

<img src="images/installer.png" alt="The installer, with every requirement ticked" width="480">

**3. Check the list of connected apps, then press إنهاء (Finish).** The installer finds the AI apps on your PC and connects them for you.

<img src="images/installed.png" alt="The installer after finishing, listing the connected apps" width="480">

**4. Close your AI app, open it again and start a new conversation.** It can now use ComputerHand.

## Try it

Type one of these in your AI app:

- Use ComputerHand to open the calculator and work out 250 × 12.
- Use ComputerHand to tell me how much free space each drive has.
- Use ComputerHand to make a folder on my desktop called Work.

## You stay in control

- **It asks before sensitive steps.** By default it asks before it deletes, sends, pays or installs anything. You can make it stricter or more independent.
- **It pauses when you use the mouse or keyboard,** and carries on when you stop.
- **Passwords, codes and "are you human" checks stay with you.** It asks you to do those yourself.
- **Your settings and history stay on your PC.** The AI app you connect still sees what it needs for the task, such as the text of the window it is working in.

![The permissions page in the ComputerHand app](images/permissions.png)

## The ComputerHand app

You can also open ComputerHand from the Start menu and ask it directly, without another AI app. It needs an API key, or a Codex, Claude Code or Antigravity account on the same PC. Its window is in Arabic.

![The ComputerHand app](images/app.png)

## If something goes wrong

| What you see | What to do |
|---|---|
| Your AI app does not know ComputerHand | Close the app completely, open it again and start a new conversation. |
| You installed an AI app after ComputerHand | Run the installer again. It connects the new app and keeps your settings. |
| A step stops and nothing moves | Look for a question from ComputerHand waiting for your answer. |

**Update:** when a new version is out, your AI app tells you and asks before installing it.

**Remove:** Windows Settings → Installed apps → ComputerHand.

**Install without a window:** `ComputerHand-Setup.exe /S`

**Check the file:** its SHA-256 is in `SHA256SUMS.txt` on the [download page](https://github.com/montasrrm-create/ComputerHand-Download/releases/latest).

## License

ComputerHand is free for personal, non-commercial use. Without written permission you may not use it in a business or for paid work, sell it, share copies of it, rename it, build it into another product or service, or try to extract its source code. Sharing the link to this page is welcome.

The full terms are in [LICENSE](LICENSE). They apply from version 1.3.1. For business use, [open an issue](https://github.com/montasrrm-create/ComputerHand-Download/issues).
