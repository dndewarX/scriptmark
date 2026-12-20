# Scriptmark

Mark Moodle coursework in one window. Scriptmark puts each student's report next to your marking grid, tracks who is done, and exports the finished grids in a zip for Moodle. It runs on Windows and Linux.

## Download

Get the files from the [latest release](../../releases/latest):

- **Scriptmark Setup**: the program for Windows 10 (version 1809) or later, 64-bit.
- **Scriptmark AppImage**: the program for 64-bit Linux, such as Ubuntu 22.04 or later.
- **Scriptmark Marking Grid Template**: an Excel file for making your own rubric, with instructions and an example. The program can also save a copy for you.

**Windows:** run the setup file. You don't need administrator rights. Windows may say it protected your PC, because the installer isn't signed. To continue, choose **More info**, then **Run anyway**.

**Linux:** make the AppImage executable (in the file's Properties, or with `chmod +x`), then open it. To show Word reports, install LibreOffice Writer and Word-compatible fonts. On Ubuntu:

```
sudo apt install libreoffice-writer fonts-crosextra-carlito fonts-crosextra-caladea fonts-liberation
```

## How it works

1. Make your marking grid in Excel, using the template.
2. In Moodle, download all submissions as a zip.
3. In Scriptmark, choose **New assignment** and give it the grid and the zip.
4. Mark each student. Your work is saved as you type.
5. Choose **Export for Moodle**, then upload the zip in Moodle with "Upload multiple feedback files in a zip".

Try one or two students first, to check that your Moodle accepts the files as expected.

## Moving to another computer

To carry on marking somewhere else, choose **Export assignment…** in the Assignment menu. Scriptmark saves one `.scriptmark` file with the marking, the marking grid, the students' files and the PDF copies of their reports. On the other computer, choose **Open assignment file…** on the start screen. Files work between Windows and Linux.

If that computer already has the assignment, Scriptmark shows when each copy was last changed and lets you choose which to keep.

The file contains your students' work, ID numbers and marks. Keep it somewhere your university allows for student data.

## Good to know

- Word reports need Microsoft Word on Windows, or LibreOffice Writer on Linux. PDF reports need neither.
- Student work and marks stay on your computer, in a Scriptmark folder in Documents. The start screen shows where. Uninstalling doesn't remove them.
- To update, run the newer setup file on Windows, or use the newer AppImage on Linux.

Scriptmark is not affiliated with Moodle, Microsoft or LibreOffice.
