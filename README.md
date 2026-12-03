# Hybrid DWT+DCT Image Steganography

A multi-threaded Python desktop application (built with Tkinter) for embedding cryptographic tokens into standard Web-JPEGs and losslessly reconstructing high-resolution (4K/8K+) source images.

---

## Overview

Traditional spatial-domain steganography (like LSB) breaks immediately when an image is re-saved as a JPEG or slightly resized. This project solves that problem by combining **frequency-domain watermarking** with **hybrid key-file encryption**:

1. **Generator (`steganography_generator.py`):** Embeds a compact 48-bit cryptographic token into the luminance frequency domain of a carrier image using a **2D Haar Discrete Wavelet Transform (DWT)** combined with a **Discrete Cosine Transform (DCT)**, then exports the carrier as a standard Web-JPEG (`quality=85`). Simultaneously, the source image is compressed row-by-row, encrypted with the token, and saved into a companion `_key.json` file.
2. **Decoder (`steganography_decoder.py`):** Extracts the hidden token from the carrier image—even if the image suffered slight cropping, pixel shifts, or minor scaling—and uses it to decrypt, decompress, and SHA-256 verify every pixel row to reconstruct the exact, lossless RGBA original.

---

## Key Features

- **JPEG-Resilient Frequency Embedding:** Operates on the Y (luminance) channel using Haar DWT (`LL` subband) and $4 \times 4$ DCT mid-band coefficients, surviving standard Web-JPEG compression.
- **Minimal Visual Footprint:** Embeds a maximum of **384 blocks** ($8 \times 8$ px each) concentrated in the center 25% of the carrier image, guided by an AC-energy texture mask to keep artifacts invisible.
- **Resilient Token Recovery:** Automatically searches across spatial offsets ($\pm 16$ px) and minor resolution changes ($\pm 8$ px) using multi-threading to recover the token even after slight image transformations.
- **Supports Arbitrarily Large Images (4K / 8K+):** Because image pixel data is zlib-compressed per row and stored in the encrypted JSON key rather than squeezed into carrier pixels, source images of any resolution can be hidden inside small carrier images.
- **Cryptographic Integrity:**
  - Encrypted via a custom SHA-256 CTR-mode XOR stream cipher derived from the embedded token and random seed.
  - Every reconstructed pixel row is verified against an 8-character SHA-256 checksum to guarantee bit-exact restoration.
- **Responsive Multi-Threaded GUI:** Heavy mathematical transforms, compression, and decoding run in background worker threads so the Tkinter interface never freezes.

---

## Project Structure

```text
├── steganography_generator.py   # GUI app to embed a source image into a carrier Web-JPEG + JSON key
└── steganography_decoder.py     # GUI app to extract the token and reconstruct the lossless PNG
```

---

## Requirements & Installation

### Prerequisites
- Python **3.10+**
- `tkinter` (usually included with standard Python installations; on Linux, install via `sudo apt install python3-tk`)

### Install Dependencies
Install the required numerical and imaging libraries (`numpy` and `Pillow`):

```bash
pip install numpy Pillow
```

---

## Usage

### 1. Encoding (Generator)
Run the generator application:

```bash
python steganography_generator.py
```

1. **Select Source Image:** Choose the secret image you want to hide (PNG, JPG, WebP, BMP, TIFF; supports transparency/RGBA and 4K/8K+ resolutions).
2. **Select Carrier Image:** Choose the cover image that will carry the hidden token (must be large enough to hold at least $48 \times 4 = 192$ blocks of $8 \times 8$ px).
3. **Convert (Minimal Blocks):** Computes the DWT+DCT embedding, compresses and encrypts the source image rows, and previews the resulting Web-JPEG.
4. **Save (+ Key):** Saves two files:
   - `<name>.jpg` — The Web-JPEG carrier image.
   - `<name>_key.json` — The companion key file containing metadata, row hashes, and encrypted image data.

---

### 2. Decoding (Decoder)
Run the decoder application:

```bash
python steganography_decoder.py
```

1. **Select Carrier Image:** Load the `<name>.jpg` carrier image. *(If `<name>_key.json` is in the same folder, it will be loaded automatically.)*
2. **Select Key (.json):** Manually select the `_key.json` file if it was not auto-detected.
3. **Decode (Multi-Thread):** Searches the carrier's frequency domain for the token, decrypts the payload, and verifies all row hashes.
4. **Save Original Image (PNG):** Exports the pixel-accurate, lossless RGBA image as a `.png` file.

---

## Technical Architecture

| Component | Specification |
| :--- | :--- |
| **Color Space** | `YCbCr` (embedding applied strictly to the `Y` luminance plane) |
| **Transform Pipeline** | 1-Level 2D Haar DWT $\rightarrow$ $4 \times 4$ DCT on `LL` subband |
| **Target Frequencies** | Mid-band coordinates: `(0,1), (1,0), (1,1), (0,2), (2,0)` |
| **Token Size** | 6 bytes (48 bits), repeated 4× to 8× across center blocks |
| **Stream Cipher** | SHA-256 counter-mode keystream XORed with zlib-compressed RGBA rows |
| **Integrity Check** | 48-bit token hash check + per-row 32-bit SHA-256 verification |

---

## License

This project is open-source and available under the [MIT License](LICENSE).
