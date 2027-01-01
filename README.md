# OrthoCraft Scoop bucket

Installs [OrthoCraft](https://github.com/OrthoCraft/OrthoCraft) with [Scoop](https://scoop.sh).
It needs Windows 10 or 11 and an NVIDIA graphics card. The download is about 1.6 GB.

If you don't have Scoop yet, open PowerShell (not as administrator) and run these one at a time:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

```powershell
Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
```

Adding a bucket needs Git. If you don't have it:

```powershell
scoop install git
```

Then add the OrthoCraft bucket and install:

```powershell
scoop bucket add orthocraft https://github.com/OrthoCraft/scoop-bucket
```

```powershell
scoop install orthocraft
```

## Uninstall

If you installed with Scoop:

```powershell
scoop uninstall orthocraft
```

To remove Scoop itself too, along with everything installed with it:

```powershell
scoop uninstall scoop
```

Your project files stay.
