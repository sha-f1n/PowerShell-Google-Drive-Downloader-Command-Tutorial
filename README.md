PowerShell ZIP Downloader Using GitHub and Google Drive
This guide explains how to publish a PowerShell installer that downloads
a ZIP archive from Google Drive and extracts it into a user's profile
directory.
The example uses the ENG7144 project. Replace the project-specific
values when adapting it for another project.
How it works
The user runs a PowerShell command.
A shortened URL redirects to the raw `install.ps1` file hosted on
GitHub.
The script downloads a ZIP archive from Google Drive.
PowerShell extracts the archive into a local folder.
The temporary ZIP file is deleted.
Requirements: Windows PowerShell 5.1 or newer. Python, pip, and
7-Zip are not required.
1. Prepare the files
Put all the files you want to distribute into one folder. For example:
``` text
ENG7144/
├── icons/
│   ├── icon16.png
│   ├── icon48.png
│   └── icon128.png
├── background.js
├── content.js
├── index.html
├── manifest.json
├── popup.css
├── popup.html
└── popup.js
```
Compress the folder into a `.zip` archive.
Use ZIP rather than RAR. PowerShell's built-in `Expand-Archive` cmdlet
extracts ZIP archives but does not extract RAR archives.
2. Upload the ZIP to Google Drive
Open Google Drive.
Upload the ZIP archive.
Right-click the uploaded file and select Share.
Under General access, select Anyone with the link.
Set the permission to Viewer.
Copy the sharing link.
A typical Google Drive file link looks like this:
``` text
https://drive.google.com/file/d/FILE_ID/view?usp=sharing
```
The file ID is the part between `/d/` and `/view`.
For this example, the ZIP file ID is:
``` text
1zfXLsNYh9_zvZSH_-PHYpf_x-xwWBH8j
```
Keep the file ID. The installer uses it to construct a download URL.
Note: Google Drive may return an HTML confirmation page instead of
the ZIP for some files, especially large files or files subject to
download confirmation or quota restrictions. The basic script below
checks that the download is non-empty, but that check alone does not
prove the file is a valid ZIP. Test the download with the actual archive
before distributing the installer.
3. Create a GitHub repository
Open GitHub.
Sign in and select New repository.
Enter a repository name, such as `ENG7144`.
Choose Public if you want anyone to be able to retrieve the
installer.
Create the repository.
4. Create `install.ps1`
Inside the repository:
Select Add file.
Select Create new file.
Name the file `install.ps1`.
Paste the script below.
``` powershell
$ErrorActionPreference = "Stop"

# Google Drive ZIP file ID
$FileId = "1zfXLsNYh9_zvZSH_-PHYpf_x-xwWBH8j"

# Direct download URL
$DownloadUrl = "https://drive.google.com/uc?export=download&id=$FileId"

# Installation locations
$InstallPath = "$env:USERPROFILE\\ENG7144"
$ZipPath = "$env:TEMP\\ENG7144.zip"

Write-Host "=== ENG7144 Materials Downloader ===" -ForegroundColor Cyan

try {
    Write-Host "Downloading ENG7144 materials..."

    Invoke-WebRequest -Uri $DownloadUrl -OutFile $ZipPath

    if (-not (Test-Path $ZipPath) -or (Get-Item $ZipPath).Length -eq 0) {
        throw "Download failed or the ZIP file is empty."
    }

    Write-Host "Extracting materials..."

    New-Item -ItemType Directory -Path $InstallPath -Force | Out-Null

    Expand-Archive -LiteralPath $ZipPath -DestinationPath $InstallPath -Force

    Write-Host ""
    Write-Host "Download completed successfully!" -ForegroundColor Green
    Write-Host "Saved to: $InstallPath"
}
finally {
    if (Test-Path $ZipPath) {
        Remove-Item $ZipPath -Force
    }
}
```
Customize the script
For another project, change these values:
`$FileId`: the ID of your Google Drive ZIP file.
`$InstallPath`: the destination folder.
`$ZipPath`: the temporary ZIP filename.
For example, if the project is named `MyProject`, you could use:
``` powershell
$InstallPath = "$env:USERPROFILE\\MyProject"
$ZipPath = "$env:TEMP\\MyProject.zip"
```
The `-Force` option allows the installer to overwrite files with
matching names. It does not remove unrelated old files from the
destination folder.
5. Commit the installer to GitHub
Select Commit changes.
Commit the file to the `main` branch.
The normal GitHub file page has this format:
``` text
https://github.com/USERNAME/REPOSITORY/blob/main/install.ps1
```
For PowerShell to retrieve the script text, use the Raw URL. Its
format is:
``` text
https://raw.githubusercontent.com/USERNAME/REPOSITORY/main/install.ps1
```
For this example:
``` text
https://raw.githubusercontent.com/sha-f1n/ENG7144/main/install.ps1
```
6. Create a shortened URL
Open is.gd.
Paste the GitHub Raw URL.
Generate a shortened link.
Save the resulting short URL.
The example short URL is:
``` text
https://is.gd/hahora
```
The shortened URL must redirect to the GitHub Raw URL, not the
normal GitHub file page.
7. Inspect the published script
Before executing the installer, retrieve and display the script:
``` powershell
irm https://is.gd/hahora
```
Check that the output contains the correct Google Drive file ID,
download URL, and installation path.
This command displays the script. It does not execute it.
8. Run the installer
After reviewing the script, run:
``` powershell
irm https://is.gd/hahora | iex
```
This retrieves the script and executes it in the current PowerShell
session.
A safer review-first method is to save the script locally, inspect it,
and then run the local file:
``` powershell
irm https://is.gd/hahora -OutFile "$env:TEMP\\install.ps1"

notepad "$env:TEMP\\install.ps1"
```
After reviewing the contents, execute it:
``` powershell
& "$env:TEMP\\install.ps1"
```
9. Verify the extracted files
The example installer saves the extracted files to:
``` text
C:\\Users\\USERNAME\\ENG7144
```
Open the destination folder with:
``` powershell
explorer "$env:USERPROFILE\\ENG7144"
```
A successful run displays:
``` text
Download completed successfully!
Saved to: C:\\Users\\USERNAME\\ENG7144
```
10. Understand the workflow
``` text
User runs the PowerShell command
              |
              v
          is.gd short URL
              |
              v
       GitHub Raw install.ps1
              |
              v
     PowerShell runs the script
              |
              v
    Google Drive ZIP is downloaded
              |
              v
     Expand-Archive extracts files
              |
              v
       Files saved on the PC
```
11. Security and reliability notes
`irm` is an alias for `Invoke-RestMethod`.
`iex` is an alias for `Invoke-Expression`.
`irm URL | iex` executes the content returned by the URL. Do not run
it without reviewing and trusting the script.
A public GitHub repository is not automatically trustworthy. Anyone
with sufficient write access can change the script.
Anyone who can edit the shortened URL's destination may redirect
users elsewhere.
The Google Drive file must remain accessible to the users who run
the installer.
The basic script checks whether the downloaded file exists and is
non-empty. It does not verify the ZIP's integrity or authenticity.
For a stronger implementation, validate the archive before
extraction and publish a trusted SHA-256 hash through a separate
trusted channel.
The script overwrites files with matching names but leaves unrelated
files already present in the destination folder.
If Google Drive serves an HTML confirmation page, the ZIP extraction
will fail. Do not treat a successful HTTP download as proof that the
downloaded content is a valid archive.
Final command
The example installation command is:
``` powershell
irm https://is.gd/hahora | iex
```
Users need Windows PowerShell 5.1 or newer. They do not need Python,
pip, or 7-Zip.
