<div align="center">
<img src="cover.png" width="340" alt="ObsidianDock Classic promotional artwork">
<h1>ObsidianDock Classic</h1>
<p>Keep your apps, files and folders together by project on Windows.</p>

**Windows x64** · **Preview 1** · **Arabic settings** · **C# / WPF / .NET 10**

[Download for Windows](https://github.com/moibrahim0115/ObsidianDock/releases) · [الدليل العربي](README.ar.md) · [Send feedback](https://github.com/moibrahim0115/ObsidianDock/issues/new/choose)
</div>

## Start with one project

Drag your editor, project folder and notes into a group. Select its heading, press **F2**, and give it a name. When you return to the project, hover over a running app to preview its window.

| Task | How it works |
| --- | --- |
| Organize shortcuts | Drop local files, folders or apps onto a group. |
| Rename a group | Press **F2**, then **Enter** to save or **Esc** to cancel. |
| Find an open window | Hover for a live thumbnail provided by Windows Desktop Window Manager. |
| Check resource usage | Choose CPU, RAM and GPU meters. Sensor availability varies by device and driver. |
| Move through a crowded dock | Scroll with the mouse wheel when the dock is at the top or bottom of the screen. |

## Run the portable preview

1. Open [Releases](https://github.com/moibrahim0115/ObsidianDock/releases) and download **ObsidianDock-Classic-Preview1-win-x64.zip** and **SHA256SUMS.txt**. GitHub's automatic source archives contain documentation only.
2. In PowerShell, run the following command in your download folder and compare the result with the checksum file.

   ```powershell
   Get-FileHash .\ObsidianDock-Classic-Preview1-win-x64.zip -Algorithm SHA256
   ```

3. Close any running copy. Extract the entire archive to a writable local folder and run `App\ObsidianDock.exe`. Keep the bundled runtime files together.

**Preview status.** This build is unsigned. The internal version is 6.2.0. The release label is Preview 1. The settings interface is in Arabic. The cover is an illustration.

## Troubleshooting

- **Dock missing?** Close the existing process, then try `2_Safe_Mode.cmd` for temporary settings.
- **Startup fails?** Run `1_Start.cmd` and keep the console open. Review `Launch.log` and `App\startup.log` if present.
- **Moving or upgrading?** Close the dock and back up `App\dock_config.json`. Restore it beside the executable.
- **Removing the dock?** Disable launch at sign-in if enabled, close the app, then remove the extracted folder.

## Feedback and distribution

[Report a bug or suggest a feature](https://github.com/moibrahim0115/ObsidianDock/issues/new/choose). Remove usernames, file paths and private window titles before sharing screenshots or log excerpts. Avoid posting full settings files.

This repository hosts documentation and binary previews. The application source and build project are not distributed here.
