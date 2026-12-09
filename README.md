# Blazor Rich Text Editor - Import & Export (RTF)

A Blazor sample project showing RTF import and export using Syncfusion [Blazor Rich Text Editor](https://www.syncfusion.com/rich-text-editor-sdk/blazor-rich-text-editor) component.

## Overview

This repository contains a minimal Blazor application that demonstrates how to import RTF documents into the Syncfusion Rich Text Editor and how to export editor content back to RTF files. The sample focuses on the essential integration points needed to enable RTF workflows in a Blazor app.

## Features

- **RTF import support** - Demonstrates how to import Rich Text Format (RTF) documents into the Rich Text Editor for further editing.
- **RTF export functionality** - Enables users to export Rich Text Editor content as RTF documents while preserving formatting.
- **Round-trip document processing** - Supports a complete workflow for importing, editing, and exporting RTF content.
- **Rich formatting preservation** - Retains text styles, fonts, headings, paragraphs, lists, and other formatting elements during import and export operations.
- **File upload and Download integration** - Allows users to load RTF files into the editor and save modified content back to RTF format.
- **Seamless content editing** - Enables imported RTF content to be viewed, edited, and enhanced using Rich Text Editor features.
- **Document portability** - Facilitates content exchange between the Rich Text Editor and applications that support the RTF format.
- **Legacy document compatibility** - Helps modern web applications work with existing RTF-based documents and workflows.
- **Syncfusion Rich Text Editor integration** - Showcases RTF import and export capabilities available in the Syncfusion Blazor Rich Text Editor component.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`RTE_Import-Export RTF.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the (`RTE_Import-Export RTF.csproj`) file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Usage

- Use the editor UI to import an RTF file and verify content rendering.
- Use the export action to download or save the current editor content as an RTF file.

## Troubleshooting

- Ensure NuGet packages are restored and the project builds before running.
- If export fails, check browser console and server logs for errors and confirm any required licenses are configured.

## Support

This sample is provided for demonstration purposes. For issues, open an issue in the repository.

## References

- **Documentation**: https://help.syncfusion.com/rich-text-editor-sdk/blazor/rich-text-editor/import-export

- **Online examples**:
    - https://blazor.syncfusion.com/demos/rich-text-editor/import-word?theme=fluent2
    - https://blazor.syncfusion.com/demos/rich-text-editor/export-word?theme=fluent2

>Looking for the full Blazor Rich Text Editor component overview, features, pricing, and documentation? Visit the [Blazor Rich Text Editor](https://www.syncfusion.com/rich-text-editor-sdk/blazor-rich-text-editor) page.
