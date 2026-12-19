# PowerShell Google Drive Downloader Tutorial

A step-by-step guide to creating a PowerShell script that downloads a ZIP archive from Google Drive and extracts it automatically on Windows.

## 1. Overview

This project uses:
- **PowerShell** to download and extract files.
- **Google Drive** to host the ZIP archive.
- **GitHub** to host the PowerShell installer.
- **is.gd** (or another URL shortener) to create a short command.

No Python, gdown, or third-party extraction software is required.

## 2. How It Works

The process follows this sequence:

1. The user runs a PowerShell command.
2. PowerShell retrieves the installer script from a shortened URL.
3. The installer downloads the ZIP archive from Google Drive.
4. PowerShell extracts the archive into a folder.
5. The temporary ZIP file is deleted.

```text
User runs command
       |
       v
Shortened URL
       |
       v
GitHub Raw Script
       |
       v
Download ZIP from Google Drive
       |
       v
Extract ZIP
       |
       v
Save files locally
```

## 3. Prepare the ZIP Archive

1. Organize all the files you want to distribute.
2. Compress them into a ZIP archive.
3. Give the archive a recognizable name.

For example:

`MyFiles.zip`

## 4. Upload the ZIP to Google Drive

1. Open [Google Drive](https://drive.google.com/).
2. Upload your ZIP archive.
3. Right-click the uploaded file.
4. Select **Share**.
5. Change General access to **Anyone with the link**.
6. Set permission to **Viewer**.
7. Copy the sharing link.

A Google Drive link typically looks like:

```text
https://drive.google.com/file/d/FILE_ID/view
```

Extract the `FILE_ID` from the link.

For example:

```text
https://drive.google.com/file/d/EXAMPLE_FILE_ID/view
```

The file ID is:

```text
EXAMPLE_FILE_ID
```

Keep this ID for the PowerShell script.

## 5. Create the GitHub Repository

1. Open [GitHub](https://github.com/).
2. Create a new repository.
3. Choose a repository name.
4. Set the visibility to Public if you want anyone to access the installer.
5. Create the repository.

## 6. Create the PowerShell Installer

Inside your repository:

1. Select **Add file**.
2. Select **Create new file**.
3. Name it:

`install.ps1`

4. Paste the following code:

```powershell
$ErrorActionPreference = "Stop"

# Google Drive ZIP file ID
$FileId = "YOUR_GOOGLE_DRIVE_FILE_ID"

# Direct download URL
$DownloadUrl = "https://drive.google.com/uc?export=download&id=$FileId"

# Installation locations
$InstallPath = "$env:USERPROFILE\MyFiles"
$ZipPath = "$env:TEMP\MyFiles.zip"

Write-Host "=== PowerShell Downloader ===" -ForegroundColor Cyan

try {
    # Download archive
    Write-Host "Downloading files..."

    Invoke-WebRequest -Uri $DownloadUrl -OutFile $ZipPath

    # Check downloaded file
    if (-not (Test-Path $ZipPath) -or (Get-Item $ZipPath).Length -eq 0) {
        throw "Download failed or the ZIP file is empty."
    }

    # Extract archive
    Write-Host "Extracting files..."

    New-Item -ItemType Directory -Path $InstallPath -Force | Out-Null

    Expand-Archive -LiteralPath $ZipPath -DestinationPath $InstallPath -Force

    Write-Host ""
    Write-Host "Download completed successfully!" -ForegroundColor Green
    Write-Host "Saved to: $InstallPath"
}
finally {
    # Remove temporary ZIP
    if (Test-Path $ZipPath) {
        Remove-Item $ZipPath -Force
    }
}
```

### Customize the Script

Replace:

- `YOUR_GOOGLE_DRIVE_FILE_ID` with your actual Google Drive file ID.
- `MyFiles` with your preferred destination folder name.

5. Commit the file.

## 7. Get the Raw GitHub URL

GitHub provides two different URLs for a file:

**Normal GitHub URL:**

```text
https://github.com/USERNAME/REPOSITORY/blob/main/install.ps1
```

**Raw GitHub URL:**

```text
https://raw.githubusercontent.com/USERNAME/REPOSITORY/main/install.ps1
```

Use the Raw URL because it returns the actual PowerShell script instead of the GitHub webpage.

## 8. Create a Shortened URL

1. Open [is.gd](https://is.gd/).
2. Paste your Raw GitHub URL.
3. Generate a shortened URL.
4. Copy the generated link.

Example:

```text
https://is.gd/EXAMPLE
```

The shortened URL should redirect directly to the Raw GitHub script.

## 9. Run the Downloader

Open PowerShell and execute:

```powershell
irm https://is.gd/EXAMPLE | iex
```

Replace the example URL with your actual shortened URL.

The script will automatically:
- Download the ZIP archive.
- Create the destination folder.
- Extract the files.
- Delete the temporary ZIP archive.

## 10. Inspect Before Running

Running a remote script directly with `irm | iex` executes its contents without giving you an opportunity to review them first.

A safer approach is to download and inspect the script:

```powershell
irm https://is.gd/EXAMPLE -OutFile "$env:TEMP\install.ps1"
notepad "$env:TEMP\install.ps1"
```

After reviewing it, execute:

```powershell
& "$env:TEMP\install.ps1"
```

Only execute scripts from sources you trust.

## 11. Important Notes

- The Google Drive file must remain accessible to anyone with the link.
- If the Google Drive file ID changes, update the installer.
- If the GitHub script changes, the shortened URL can continue working as long as its destination remains the same.
- The current script checks whether the downloaded file exists and is non-empty. It does not verify ZIP integrity or file authenticity.
- Existing files with matching names may be overwritten during extraction.
- Unrelated files already present in the destination folder are not automatically removed.
- Google Drive may sometimes return a confirmation page instead of the ZIP file, particularly when download limits or security checks apply.

## 12. Final Command

```powershell
irm https://is.gd/EXAMPLE | iex
```

This single command retrieves and executes the installer, which downloads and extracts the ZIP archive locally.
