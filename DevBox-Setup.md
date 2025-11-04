## Format check list

- [ ] Check if `WinGet` is installed on your system.

    ```powershell
    Get-Command winget;
    winget source update;
    ```
    if throws an error, install it from the link below  
    https://github.com/microsoft/winget-cli/releases/latest

    run the command below to identify if you have any package that needs update

    ``` powershell
    winget upgrade;
    ```
- [ ] Check if `PowerShell` is installed on your system.  

    > [!TIP]  
    > **Windows PowerShell** (also known as `powershell` is the default shell for Windows and has blue icon, while **PowerShell** (also known as `pwsh`) is a cross-platform shell and has black icon.  
    > `$profile` will give you the path of the profile file for the current shell.  
    > - **Windows PowerShell** profile file is located at `~\Documents\WindowsPowerShell\Microsoft.PowerShell_profile.ps1`  
    > - **PowerShell** profile file is located at `~\Documents\PowerShell\Microsoft.PowerShell_profile.ps1`  

    ```powershell
    Get-Command pwsh;
    ```

    if throws an error, run the command below to install it
    
    ```powershell
    winget install --id Microsoft.Powershell;
    ```

    > [!NOTE]  
    > Now on we will only use `pwsh` command to refer to `PowerShell`.  

    ```pwsh
    Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser;
    ```

- [ ] Check if `Windows Terminal` is installed on your system. 

    ```pwsh
    Get-Command wt;
    ```
    
    if throws an error, run the command below to install it

    ```pwsh
    winget install --id Microsoft.WindowsTerminal;
    ```

- [ ] Check if "Git" is installed on your system.

    ```pwsh
    Get-Command git;
    ```

    if throws an error, run the command below to install it

    ```pwsh
    winget install --id Git.Git;
    ```

- [ ] Get environment setup repo

  > [!TIP]  
  > `%USERPROFILE%` = `$env:userprofile` = `$HOME` = `~`  > *e.g. `C:\Users\MyUser`*

    ```pwsh
    ## Source directories
    $sourcePath = Join-Path $env:USERPROFILE 'Source';

    # Create base directories
    New-Item -ItemType "Directory" -Path $sourcePath -Force;

    # Local structure
    $localPath = Join-Path $sourcePath 'local';
    New-Item -ItemType "Directory" -Path $localPath -Force;
    New-Item -ItemType "Directory" -Path (Join-Path $localPath 'docs') -Force;

    # GitHub root
    $githubPath = Join-Path $sourcePath 'github';
    New-Item -ItemType "Directory" -Path $githubPath -Force;

    $repoPath = Join-Path $githubPath "cilerler";
    New-Item -ItemType "Directory" -Path $repoPath -Force;

    Set-Location $repoPath;
    git clone https://github.com/cilerler/berrin.git;

    Remove-Module AllModules; 
    Import-Module "$env:userprofile\Source\github\cilerler\berrin\AllModules";
    Initialize-Berrin;
    ```

- [ ] Check if `OhMyPost` is installed on your system.

    ```pwsh
    Get-Command oh-my-posh;
    ```

    if throws an error, run the command below to install it

    ```pwsh
    winget install --id JanDeDobbeleer.OhMyPosh;
    ```

    > [!TIP]  
    > More info can be found [here](https://docs.microsoft.com/en-us/windows/terminal/tutorials/custom-prompt-setup)

- [ ] Initialize-OhMyPosh
- [ ] Add-Folders
- [ ] Add-QuickPins
- [ ] Enable-Features *(run as `Administrator`)*
- [ ] You may find the rest of the application list I use at [here](../wiki/documents/WinGet.ps1)


## Beyond Compare

Visual Studio   

```
-*.vssscc;-*.vspscc;-*.dbmdl;-bin\;-obj\;-.git\;-.vs\;-TestResults\;-node_modules\;-bower_components\;-typings\
```


## Git

### Default settings

```pwsh
git config --global user.name "Your Name";
git config --global user.email "youremail@yourdomain.com";
git config --global fetch.prune true;
git config --global core.autocrlf true;
git config --global init.defaultBranch "main";
git config --global core.editor "code --wait";

git config --global diff.tool bc;
git config --global difftool.bc.path "$env:LOCALAPPDATA/Programs/Beyond Compare 5/bcomp.exe";
git config --global merge.tool bc;
git config --global mergetool.bc.path "$env:LOCALAPPDATA/Programs/Beyond Compare 5/bcomp.exe";

git config --global core.longpaths true;
# run as `Administrator`
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem" -Name "LongPathsEnabled" -Value 1;
```


## DotNet Tools

```pwsh
dotnet tool install --global aspire.cli;
dotnet tool install --global dotnet-aspnet-codegenerator;
dotnet tool install --global dotnet-counters;
dotnet tool install --global dotnet-ef;
dotnet tool install --global dotnet-sql-cache;
dotnet tool install --global microsoft.dotnet.mage;

dotnet tool install --global apiport;
dotnet tool install --global azuresigntool;
dotnet tool install --global docfx;
dotnet tool install --global dotnet-outdated-tool;
dotnet tool install --global dotnet-project-licenses;
dotnet tool install --global git-flow-version;
dotnet tool install --global gitversion.tool;
dotnet tool install --global microsoft.dotnet-interactive;
dotnet tool install --global microsoft.odata.cli;
dotnet tool install --global microsoft.openapi.kiota;
dotnet tool install --global microsoft.sqlpackage;
dotnet tool install --global microsoft.sqlserver.sqltoolsservicelayer.tool;
dotnet tool install --global plantumlclassdiagramgenerator;
dotnet tool install --global try-convert;
dotnet tool install --global upgrade-assistant;
```


## SQL Module

```pwsh
Install-Module -Name SqlServer;
```


## Manual Backups

- Remote Desktop connections
- BeyondCompare
- LinqPad

## General

- [Chrome](../wiki/documents/Chrome.html)

## Extensions

- [WinGet](../wiki/documents/WinGet.ps1)
- [Visual Studio Code](../wiki/documents/VisualStudioCode.ps1)
- [Visual Studio](../wiki/documents/extensions.vsext)
  - [JetBrains ReSharper](https://visualstudiogallery.msdn.microsoft.com/EA4AC039-1B5C-4D11-804E-9BEDE2E63ECF/) $
  - [JetBrains dotPeek](http://www.jetbrains.com/decompiler/)
  - [SQLprompt](https://www.red-gate.com/products/sql-development/sql-prompt/) $
  - [SQLsearch](https://www.red-gate.com/products/sql-development/sql-search/)

