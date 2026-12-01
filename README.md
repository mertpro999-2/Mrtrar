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

# MVT Custom License

**Copyright (c) 2026 Ahmet Mert Gündüz. All rights reserved.**

## 1. Permission to Use and Modify
Permission is granted to use, study, modify, improve, and develop the MVT software and its source code, provided that all conditions of this license are followed.

## 2. Copyright Ownership
All original code, designs, names, and materials belonging to MVT remain the intellectual property of **Ahmet Mert Gündüz**. Modifying or improving the software does not transfer ownership of the original work.

## 3. Prohibited Uses
MVT and any modified or derivative versions must not be used for:
- Illegal activities or criminal purposes.
- Malware, viruses, spyware, or other harmful software.
- Harming, exploiting, deceiving, or compromising other people or their devices.
- Any malicious or abusive purpose.

## 4. Sharing and Distribution
Modified versions may be shared and distributed, provided that:
- This license and the original copyright notice remain included.
- Changes are clearly identified.
- The original creator, Ahmet Mert Gündüz, is properly credited.
- The software is not presented as the original, unmodified version.

## 5. Sharing Your Improvements
If you develop your own version, improvements, features, or modifications of MVT, the creator would be very happy if you shared or sent your work to **Ahmet Mert Gündüz**. This is entirely voluntary, but your contributions and ideas would be greatly appreciated!

## 6. No Warranty
The software is provided "AS IS", without warranty of any kind. The creator is not responsible for damages or problems resulting from its use.

## 7. Acceptance
By using, modifying, or distributing MVT, you agree to follow the terms of this license.

**Created by Ahmet Mert Gündüz**  
**MVT – Built to be improved.**


**Developed by MertPro9**

*Mrtrar – Your archives, your control.*
