<h1 align="center">Aveva System Platform - Industrial SCADA and Historian on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-44cc11?style=flat" alt="Version v1.0"></p>
​
<p align="center"><i>Aveva System Platform - SCADA operations, alarm handling, historian data collection, industrial automation</i></p>

<p align="center"><img src="./assets/cover.png" alt="Aveva System Platform on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ Install in One Click</h2>

<p align="center">
  <a href="https://dangmarilyn59.github.io/aveva-system-platform/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Aveva System Platform

Aveva System Platform is AVEVA's supervisory control and data acquisition environment for industrial operations, combining visualization, alarm management, and historian collection in a single Windows-based architecture built on the ArchestrA framework.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 Pro 64-bit | Windows 11 Pro 64-bit |
| CPU | 4-core 2.5 GHz | 8-core 3.0 GHz or higher |
| RAM | 8 GB | 16 GB or more |
| Network | 1 Gbps Ethernet | Redundant 1 Gbps Ethernet |
| Storage | 100 GB SSD | 250 GB SSD or larger |
| Platform | SQL Server 2019 Express | SQL Server 2019 Standard |

## Recipes

### Recipe 1: Create a New Galaxy

Set up an isolated project database that stores your entire application model.

1. Open the System Platform IDE and choose File > New Galaxy.
2. Enter a galaxy name, then select the SQL Server instance and authentication mode.
3. Set the galaxy account credentials and confirm the model creation.
4. Sign in to the new galaxy from the IDE.

**Gotcha:** Galaxy names cannot be changed after creation, and a galaxy cannot be renamed or moved between SQL instances without a backup and restore.

### Recipe 2: Deploy an Automation Object to a Runtime Node
​
Push an object model from the IDE to a running platform so it executes live.

1. In the Model view, right-click the target object and select Assign to Platform.
2. Choose the target WinPlatform or AppEngine node from the deployment list.
3. Right-click the platform and select Deploy, then confirm the pending changes.
4. Verify the object status turns to "Deployed" in the Deployment view.

**Gotcha:** A deploy can fail silently if the platform node is offline or the service account lacks DCOM permissions on the target machine.

### Recipe 3: Configure an Alarm and Bind It to a Tag

Create a threshold alarm on an analog attribute and route it to the alarm summary.

1. Open the object editor for the tag and go to the Attributes tab.
2. Select the analog attribute and click the Alarm tab, then Add.
3. Set the limit value, priority, and alarm type (Hi, Lo, or Rate of Change).
4. Save the object and deploy the change to the runtime.

**Gotcha:** Alarm changes only take effect after redeployment, so editing in the IDE alone will not raise new alarms.

### Recipe 4: Export Historian Data to CSV

Pull a time-bounded tag history into a file for reporting or analysis.

1. Open the Historian Client or the Trend Pen configuration.
2. Select the tags and set the start and end timestamps.
3. Choose File > Export and pick CSV as the output format.
4. Set the sample interval and confirm the export path.

**Gotcha:** Large time ranges with short sample intervals can hit row limits in the export tool, so split the query into smaller windows.

### Recipe 5: Back Up and Restore a Galaxy

Capture a galaxy to a backup file and bring it back on the same or another server.

1. In the IDE, select Galaxy > Backup and choose a destination folder.
2. Confirm the galaxy is stopped or that the backup runs with the online option.
3. To restore, select Galaxy > Restore and browse to the backup file.
4. Enter the target SQL instance and supply credentials, then confirm.
​
**Gotcha:** Restoring over an existing galaxy requires the original galaxy to be stopped first, or the restore will abort.

### Recipe 6: Build a Basic Operator Graphic

Assemble a simple faceplate-driven screen for operators to view and acknowledge.

1. In the Graphics editor, create a new symbol and add an Industrial Graphic.
2. Drag an object reference onto the canvas and bind it to a tag.
3. Add a faceplate element and link it to the object's alarm and trend data.
4. Save the graphic and assign it to a navigation menu in the ViewApp.

**Gotcha:** Object references break if the source object is renamed or moved in the model, so finalize the model structure before building graphics.

## FAQ
​
### How do I migrate a galaxy to a newer System Platform version?

Use the Galaxy Backup and Restore path: back up on the old version, install the new version, then restore into a fresh SQL instance and run the upgrade step when prompted.

### Why does an object show "Not Deployed" after a successful deploy?

Usually the platform node is unreachable, the WinPlatform service is stopped, or the object has a pending change that was not included. Recheck the platform connection and redeploy the whole platform rather than a single object.

### Can I run multiple galaxies on one SQL Server instance?

Yes. Each galaxy is a separate database, and the IDE can connect to several galaxies at once. Keep galaxy names unique and size the SQL instance for the combined historian load.

### What is the difference between WinPlatform and AppEngine?

WinPlatform is the host node that runs the platform services on a Windows machine. AppEngine is the runtime engine inside it that executes automation objects and scripts.

## Notes

Aveva System Platform and ArchestrA are trademarks of AVEVA Group plc. Windows and SQL Server are trademarks of Microsoft Corporation. Feature names, dialogs, and version behavior may differ between releases, so confirm against the documentation for your installed version.

<!-- m:0c80aa49d4 -->
