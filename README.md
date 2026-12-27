# DK Photo to PDF

A lightweight, browser-based tool for turning photos into PDF documents and combining existing PDF files. The project is built as a static website with HTML, CSS and JavaScript.

**Live website:** https://dk-hunterx.github.io/Photo-to-Pdf/

## Features

### Photos to PDF
- Select multiple images from your device.
- Preview the selected images before creating a PDF.
- Reorder images using the up/down controls or drag and drop.
- Rotate individual images.
- Fit each image inside an A4 page while preserving its aspect ratio (no cropping).
- Preview the generated PDF and download it.
- Generated files use sequential names such as `DK-PDF-1.pdf`.

### PDF merger
- Select multiple PDF documents.
- Combine their pages into one PDF.
- Download the merged document with a sequential filename.

### Privacy
- Image conversion and PDF merging happen in your browser.
- The website does not send selected photos or PDF files to a project server.
- Your browser may keep the download counter in local storage.
- Avoid using a shared or untrusted device for private documents, and close the page when you finish.

## Try it

Open the live website:

https://dk-hunterx.github.io/Photo-to-Pdf/

No account or installation is required.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Select photos or PDF files and use the tools.

You can also serve the folder with Python:

```bash
python -m http.server 8000
```

Then open:

```
http://localhost:8000
```

## Technologies

- HTML5
- CSS3
- Vanilla JavaScript
- [jsPDF](https://github.com/parallax/jsPDF) for creating PDFs
- [pdf-lib](https://github.com/Hopding/pdf-lib) for merging PDFs

The PDF libraries are currently loaded from a CDN, so an internet connection is needed when the page loads unless those dependencies are made available locally. Browser support for image formats such as HEIC can vary.

## Browser compatibility

Use a recent version of Chrome, Firefox, Edge or Safari. Available image formats and PDF preview behavior depend on the browser and device.

## Contributing

Bug reports, ideas and improvements are welcome.

1. Open an issue describing the problem or feature.
2. For code changes, fork the repository and create a focused branch.
3. Test the change in a browser, including on a mobile screen.
4. Submit a pull request with a clear explanation and testing notes.

Please do not include private documents or personal photos in public issues.

## Known limitations

- The PDF libraries are loaded from a CDN.
- Very large images or PDFs may use significant device memory.
- Password-protected or encrypted PDFs may fail to merge.
- HEIC support depends on the browser.

## Project status

This is an actively developed personal project. Features and compatibility may change as it is improved.

---

Made with care by [Dk-Hunterx](https://github.com/Dk-Hunterx).
