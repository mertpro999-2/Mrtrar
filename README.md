# Mrtrar 4.0 – Mert Archive Manager

**Mrtrar** is a Windows archive manager built with Python and Tkinter. It provides a simple Turkish-language interface for creating, opening, and extracting archive files.

## Features

- Turkish-language graphical interface
- Create and extract ZIP, 7Z, and MRT archives
- Open and extract RAR and TAR archives
- Support for GZ, BZ2, and XZ formats
- Password-protected ZIP and MRT archives
- AES-256 encryption support for MRT archives
- Optional drag-and-drop support
- Fast, Normal, and Maximum compression settings
- Progress display and cancellation during archive creation
- Windows installer with .mrt file association

## Platform

- Windows 10 and Windows 11
- 64-bit Windows recommended

## Build and installation

The project is still under development. The Windows build process uses:

- Python
- PyInstaller
- Inno Setup 6 or 7

After the source files are added to this repository, run build_and_setup.bat on Windows to build the application and installer.

## Technologies

- Python
- Tkinter
- py7zr
- pyzipper
- tkinterdnd2
- PyInstaller
- Inno Setup

## Important notes

- MRT files are currently ZIP-compatible archives with optional AES-256 encryption. A fully custom MRT format is a future goal.
- RAR archives can be opened and extracted, but cannot be created.
- Extraction progress and cancellation are currently limited.
- The application and installer still need broader testing on Windows systems.

## License

Mrtrar is distributed under the **Mrtrar Custom License**. You may use, study, modify, and improve the software under its terms. Malicious and harmful uses are prohibited.
See the [LICENSE](LICENSE) file for the complete terms.

❤️ Support Mrtrar

"If you would like to support the development of Mrtrar, you will be able to make voluntary contributions in the future. Your support is valuable to us!"

**Developed by Ahmet Mert (MertPro9)**

*Mrtrar – Your archives, your control.*
