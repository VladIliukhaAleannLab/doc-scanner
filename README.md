# DocScanner WASM

A completely client-side document scanner that works in your browser. 
It uses OpenCV.js (WebAssembly) to process document photos, remove shadows, and generate a clean PDF.

## Features
- **Privacy First:** All processing happens in your browser. No data is sent to any server.
- **Background Normalization:** Automatically removes shadows and uneven lighting.
- **Clean Edges:** Detects the document and masks out the background.
- **Zero Dependencies:** No Python or server required for hosting.

## How to use
1. Upload a ZIP archive containing your document photos.
2. Wait for OpenCV.js to load and process the images.
3. Download the generated PDF.

Built with OpenCV.js, JSZip, and jsPDF.
