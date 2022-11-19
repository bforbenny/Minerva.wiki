# Pre-Requisite
- Windows Computer
- [AutoHotKey](https://www.autohotkey.com/) ver &geq; 1.1.33

# Installation
1. Download and copy the *entire repository* to local drive (e.g. D:\AHK\Minerva\)

## Auto-Start
There are two easy ways to have this program automatically start when you login.

### Procedure 1: Auto-Start folder (RECOMMENDED)
1. Open the folder where you saved the files (e.g. D:\AHK\Minerva\)
2. Right click on `Minerva4.ahk` and Copy
3. Go to `shell:startup` from File Explorer or Windows Run
4. Paste Shortcut in this folder, feel free to rename

### Procedure 2: Task Scheduler
1. Open Task Scheduler (`taskschd.msc`)
2. On the Action Panel, Right click and go `Action` > `Create Basic Task`
3. Fill the name (e.g. Minerva4) and description and press `Next`
4. Choose `When I log on` and go to `Next`
5. Choose `Start a program` and click `Next`
6. Click on `Browse`, find the folder where you saved the files (e.g. D:\AHK\Minerva), and pick Minerva4.ahk
7. In the `Open In` field, you will need to fill in with the folder where you saved the files (e.g. D:\AHK\Minerva)