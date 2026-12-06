# FileReceipt

### Development Transparency
This application was developed with AI assistance and has undergone human review and testing. The program itself does not use AI. As with any AI-assisted software, additional scrutiny and verification are recommended before critical use.

---

### * Version 1.5.4 is under development and testing. (12/6/2026) *

**Found a bug, have a feature request, or need help using the app?**
[View open issues](https://github.com/btc-git/FileReceipt/issues) or
[open a new issue](https://github.com/btc-git/FileReceipt/issues/new/choose).
Issues are public. Redact sensitive details from any information, screenshots,
or logs you submit.

FileReceipt is a program that quickly catalogs user-selected files and folders. It creates a precise inventory of files that are nested within folders, subfolders, and zip files, eliminating the need for time-consuming manual inspection and documentation. It also calculates a hash value for each file, which can help determine whether file contents are identical or have changed.

Having a record of files transferred between parties can be useful for coordination and resolving disputes. For example, the sender can create a FileReceipt before sending (or use [another method](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash?view=powershell-7.3) to catalog information), creating a record of what they're sending. Similarly, the receiver can create a FileReceipt upon receipt to document what they've received. These two catalogs can be compared to ensure consistency and can be regenerated at any point to verify both parties possess identical files. [File verification](https://en.wikipedia.org/wiki/File_verification) using [cryptographic hash functions](https://en.wikipedia.org/wiki/Cryptographic_hash_function) is a [reliable and widely accepted](https://csrc.nist.gov/Projects/Hash-Functions) method to [ensure data integrity](https://learn.microsoft.com/en-us/dotnet/standard/security/ensuring-data-integrity-with-hash-codes).

Click [here](https://github.com/btc-git/FileReceipt/releases/latest) to download the latest version.

<p align="center">
  <img src="screenshots/FileReceipt-v1.5.4.png" alt="FileReceipt v1.5.4 main window" width="90%">
</p>

### FileReceipt records the following information for each file:

- File Path
- File Name
- File Hash
- File Size
- Folder Path
- Folder Name

### FileReceipt also records:
- Errors encountered during processing
- Empty Files (0 bytes)
- Empty Folders (0 items)
- Files with matching hashes
- Processing statistics:
  - Total number of files cataloged
  - Total number of folders cataloged
  - Number of zip archives found
  - Total input size (bytes)
  - Total cataloged file size (bytes)
  - Duplicate groups and redundant duplicate files
  - Empty files and folders
  - Processing errors
  - Date/time generated
  - FileReceipt version
  - Recursion threshold used
- File type statistics:
  - Count and total size per file extension
  - Sorted by total size (largest first)

## Usage

To use FileReceipt:
1. Add files and folders to the file list box by either dragging and dropping or clicking the "Browse for Files" button.
2. Once files have been added to the list, click "Generate FileReceipt" and select a location to save the FileReceipt.
3. After the processing is complete, the folder where your FileReceipt was saved will open.

FileReceipt works [recursively](https://en.wikipedia.org/wiki/Recursion_(computer_science)), meaning if you add a folder or zip file to the list, it will search inside and catalog all the files, folders, and zip files within it. By adding the top-level folder or zip file, you can catalog the entire directory structure and contents of everything nested inside.

FileReceipt calculates a [hash value](https://en.wikipedia.org/wiki/Cryptographic_hash_function) for each file that it catalogs. A hash is a repeatable fingerprint of the file's contents, not proof of the file's source or originality. When SHA-256 is used, matching hashes provide extremely strong evidence that two files contain identical data, while different hashes show that their contents differ. Recalculating the hash later can therefore show whether the file's contents have changed.

FileReceipt uses hash algorithm [SHA-256](https://en.wikipedia.org/wiki/SHA-2) by default, but can be changed to use SHA-512, SHA-1, MD5, or other common algorithms. Changing the hash algorithm may be necessary to coordinate with other programs or individuals. When comparing files, in order for the hash values of identical files to match, the same hash algorithm must be used.

The "Zip Recursion Threshold" feature controls how zip archives are processed. Settings include: 1 (no recursion), 10, 100, 1000, or "Off" (unlimited). When set to "1", FileReceipt will only catalog the zip file itself without examining its contents. Other threshold settings will skip processing zip files containing more than the selected number of files. Directory records do not count toward the threshold. For example, if set to 100, any zip containing over 100 files will have its contents skipped (though the zip file itself is still cataloged). This threshold applies to both top-level zip files and nested zip files (zips within zips). Threshold-based omissions are listed in the Errors section so the report shows when archive contents were intentionally not cataloged.

Duplicate groups are based on matching hashes for non-empty files. Empty files are listed separately and are not included in duplicate groups. Processing errors identify files or folders that FileReceipt could not read and invalid zip archives; FileReceipt does not validate the internal format of arbitrary files such as PDFs, images, or videos.

#### NOTE: Enable the "Long File Path" option in Windows for most accurate results.
By default, Windows imposes a limit on the length of file paths and names, restricting them to approximately 260 characters combined. If a file path exceeds this limit due to long folder names or file names, some programs will not be able to open the file, even if the file is visible in Windows File Explorer.

| -------------- Folder Path --------------- || ----- File Name ----- |

C:\DocumentsFolder\WorkProjectsFolder\SampleDocument.PDF

| ---------- Total File Path Length: 56 Characters Long ----------- |

To overcome this limitation, the "Long File Paths" option must be manually enabled in Windows. If this option is not enabled, FileReceipt will not correctly catalog files with long file paths and may record errors or omit files from the catalog.

WARNING: Modifying the Windows Registry can be dangerous and render your computer unusable. Seek assistance from your IT department or proceed with caution before making changes.

Visit the following pages for information and instructions on enabling "Long File Paths":
   - [Long File Paths in Windows](https://learn.microsoft.com/en-us/windows/win32/fileio/maximum-file-path-limitation?tabs=registry)
   - [Enabling Long File Paths](https://www.autodesk.com/support/technical/article/caas/sfdcarticles/sfdcarticles/The-Windows-10-default-path-length-limitation-MAX-PATH-is-256-characters.html)

## Download (for most users)

Download the latest version of FileReceipt on GitHub [here](https://github.com/btc-git/FileReceipt/releases/latest).
- `FileReceipt.exe` is currently unsigned. Windows may show a [Microsoft Defender SmartScreen warning](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/) or identify the publisher as unknown. Download the executable only from the official FileReceipt GitHub release and verify its SHA-256 against the value in the release notes. If the source and hash are correct, click **More info** and then **Run anyway** to continue. Do not bypass the warning for an executable from another source or with a mismatched hash.

## Build (for developers)

Prerequisites: [Python 3.x](https://www.python.org/) and [PyQt5](https://pypi.org/project/PyQt5/)

Source Code: All FileReceipt source code and files are on the GitHub [repository](https://github.com/btc-git/FileReceipt).

### Windows Build Instructions (macOS build coming soon)
1. Install Python 3.x: 
   - Download Python 3.x from the official Python [website](https://www.python.org/downloads/).
   - Follow the installation instructions provided by the Python installer.
2. Install dependencies:
   - Open a command prompt or terminal.
   - Run the following command:
     ```
     pip install pyqt5 pyinstaller tzlocal
     ```
3. Build the standalone executable:
   - Open a command prompt or terminal.
   - Navigate to the directory where you have the FileReceipt.py and other repository files located.
   - Run the following command to build the standalone executable using the checked-in PyInstaller specification:
     ```     
     pyinstaller --clean --noconfirm FileReceipt.spec
     ```
   Note: Run this command from the repository directory. The executable will be created at `dist\FileReceipt.exe`.

The application and executable share [fricon.ico](fricon.ico), generated from the original [fricon.png](fricon.png) artwork. Keep the 16, 20, 24, 32, 40, 48, 64, 96, 128, and 256 pixel icon sizes when replacing it so Windows can display sharp icons at different display scales.

### Tests

The regression tests use Python's standard library and do not require an additional test package. From the repository directory, run:

```
python -m unittest discover -s tests -v
```

## Update History
12/6/2026 - Released v1.5.4 with a UTF-8 byte-order mark so spreadsheet applications correctly recognize Unicode file and folder names. Added an in-app About / Transparency dialog and clarified unsigned-executable guidance.

11/15/2026 - Improved icon sharpness with native sizes from 16 to 256 pixels while preserving the original artwork.

11/15/2026 - Added GitHub issue-reporting guidance below the development notice and compact documentation, report, and issue-list links in the application footer, with privacy guidance on hover.

11/11/2026 - Updated the hash explanation to distinguish content matching from proof of source or originality. Changed nested zip hashing to stream decompressed file data in chunks instead of loading an entire archive member into memory.

11/11/2026 - Corrected empty-file statistics and failed-read reporting. Prevented overlapping selections from cataloging the same physical file more than once. Improved zip threshold reporting and file counting, cataloged implicit zip folders, recorded folder traversal errors, and added reusable regression tests.

5/27/2026 - Improved folder labeling in catalog (folders now show their name alongside the [Folder] tag). Renamed columns to "File / Folder Name" and "File / Folder Path" to reflect that folders are listed alongside files. Added File Type Statistics section to report.

5/1/2026 - Added item number and file name columns to catalog table. Fixed size stats double-counting when zips are expanded; added Input Size and per-file extraction progress. Added summary counts for duplicate groups, redundant duplicates, empty files, empty folders, and errors to statistics section.

12/12/2025 - Fixed deep nested zip processing. Corrected temp directory handling and file extraction path reconstruction for zips within zips within zips. Added processing statistics to CSV output (file counts, archive sizes, etc.).

2/26/2025 - Added dropdown to configure zip recursion threshold. Users can now select a threshold (1, 10, 100, 1000, or unlimited) to control how files within zip archives are processed.

9/20/2024 - Removed text file output.

3/17/2024 - Changed zip file processing to utilize disk space (temp file) instead of RAM to avoid crashing when processing very large files. Added a threshold preventing recursive cataloging of zip files containing more than 1,000 files.

## License
FileReceipt is licensed under the GNU General Public License v3.0.
See the [LICENSE](https://github.com/btc-git/FileReceipt/blob/main/LICENSE.txt) file in the project for the full license text.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
See the GNU General Public License for more details. 

You should have received a copy of the GNU General Public License along with this program. If not, see <https://www.gnu.org/licenses/>.

## Contact
Brian@CrimLawTech.com

Copyright (c) 2025 CrimLawTech LLC
