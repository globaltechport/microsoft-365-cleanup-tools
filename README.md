# Microsoft 365 Cleanup Tools

This repository contains cleanup scripts and troubleshooting resources for resolving common Microsoft 365 and Office-related performance issues.

## Common Issues

* Outlook running slow
* Teams cache problems
* Office activation errors
* Corrupted Office profiles
* Microsoft 365 sign-in issues
* Sync problems
* Large Outlook OST/PST files

## Included Maintenance Tasks

* Teams cache cleanup
* Outlook temp file cleanup
* Office repair commands
* Credential cleanup guidance
* Microsoft 365 troubleshooting steps

## Teams Cache Cleanup

Close Microsoft Teams completely before running cleanup.

Common Teams cache location:

```text id="8t0nrl"
%appdata%\Microsoft\Teams
```

## Outlook Troubleshooting

### Start Outlook in Safe Mode

```cmd id="s5f8qa"
outlook.exe /safe
```

### Create New Outlook Profile

1. Open Control Panel
2. Select Mail
3. Create a new Outlook profile
4. Reconfigure the Microsoft 365 account

## Office Repair

Open Command Prompt as Administrator and run:

```cmd id="u6v3kp"
sfc /scannow
```

## Common Fixes

* Clear Teams cache
* Re-sign into Microsoft 365
* Repair Office installation
* Update Office applications
* Remove corrupted credentials

## Disclaimer

Always back up important data before performing maintenance or cleanup operations.

## About GlobalTechPort

GlobalTechPort provides remote computer repair and IT support services for businesses and home users across the USA and Canada.

Website: https://globaltechport.com
