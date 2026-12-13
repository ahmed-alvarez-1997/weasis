<h1 align="center">Weasis - DICOM Medical Image Viewer for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-2ea44f?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><i>Weasis - DICOM viewer, PACS client, medical imaging, DICOM files</i></p>

<p align="center"><img src="./assets/cover.png" alt="Weasis on Windows, reference page banner" width="100%"></p>

<h2 align="center">🔧 Windows Installer</h2>

<p align="center">
  <a href="https://ahmed-alvarez-1997.github.io/weasis/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Weasis

Weasis is an open-source DICOM viewer for clinical image review, developed by the Weasis Team. It opens local DICOM studies, connects to PACS servers over DICOMweb and WADO, and supports multi-modality viewing on the desktop.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz |
| RAM | 4 GB | 8 GB or more |
| GPU / network | Integrated graphics, 10 Mbps link | Dedicated GPU, 100 Mbps link to PACS |
| Storage | 500 MB free for install and cache | 20 GB free for local DICOM cache |
| Java | Bundled JRE in the Windows installer | Bundled JRE, kept current with releases |

## Recipes

### Recipe 1: Open a local DICOM folder

Load a study stored on disk without any server connection.

1. Click **File > Open DICOM**.
2. Select the folder containing the DICOM files and confirm.
3. Wait for the import progress bar to finish.
4. Pick the series from the thumbnail panel on the left.

**Gotcha:** Weasis reads folders recursively, so pointing at a parent directory imports every nested study at once.

### Recipe 2: Connect to a PACS server
​
Add a DICOMweb or WADO endpoint so studies load from the archive.

1. Open **File > Preferences > DICOM node**.
2. Click **Add** and choose the node type (DICOMweb, WADO, or DIMSE).
3. Enter the AE title, host, port, and path, then save.
4. Use **File > Open from DICOM node** and enter a Patient ID or Accession Number.

**Gotcha:** A wrong AE title or missing TLS certificate fails silently at query time, so test with a known Patient ID first.

### Recipe 3: Measure a lesion on a CT slice

Take a distance and region measurement in Hounsfield units.

1. Select the series and scroll to the target slice.
2. Pick the **Line** tool from the measurement toolbar and drag across the lesion.
3. Switch to the **Ellipse** tool and outline the region of interest.
4. Read the length, area, and mean HU from the annotation overlay.

**Gotcha:** Measurements attach to the current series; switching series hides them until you return.

### Recipe 4: Adjust window level for soft tissue
​
Change contrast and brightness for a CT or MR series.

1. Right-click the image and choose **Window/Level** from the context menu.
2. Drag the mouse to set width and center interactively.
3. Or pick a preset such as **Soft tissue** or **Bone** from the preset list.
4. Press **Reset** in the toolbar to restore the default window.

**Gotcha:** Presets apply only to the active series, and a manual drag overwrites the preset values without warning.
​
### Recipe 5: Export a study as JPEG or PDF

Produce a shareable file from a loaded series.

1. Open the study and select the series to export.
2. Choose **File > Export** and pick the output format.
3. Set the destination folder and image quality.
4. Click **Export** and confirm the file count in the progress dialog.

**Gotcha:** Patient metadata is stripped from JPEG output but retained in DICOM export, so check before sharing.

### Recipe 6: Build a MPR view from a volume

Reformat an axial CT series into coronal and sagittal planes.

1. Load a volumetric series with thin slices.
2. Open the **2D/3D** menu and select **MPR**.
3. Drag the crosshair in any viewport to move the reformatted planes.
4. Use the layout buttons to show axial, coronal, and sagittal side by side.

**Gotcha:** MPR needs contiguous slices with matching geometry; gaps or mixed series produce distorted reformats.

## FAQ

### How do I reset Weasis preferences to defaults?

Open **File > Preferences**, click **Reset** at the bottom of the dialog, and restart the application. Custom DICOM nodes and layout changes are removed.

### Can Weasis open a study directly from a CD or USB drive?

Yes. Use **File > Open DICOM** and point at the mounted drive or folder. Weasis indexes the media and lists each study for selection.

### Where does Weasis store its local DICOM cache?

The cache lives under your Windows user profile in the Weasis application data folder. You can change the location and size limit in **File > Preferences > Cache**.

### Does Weasis support multi-monitor layouts?

Yes. Drag a viewport to a second display, or use the layout selector to split the viewer across screens. Window positions are saved per workspace.

## Notes

Weasis is developed by the Weasis Team and distributed under the open-source LGPL license. DICOM is a registered trademark of the National Electrical Manufacturers Association. Windows is a trademark of Microsoft Corporation.

<!-- m:96964be9b6 -->

