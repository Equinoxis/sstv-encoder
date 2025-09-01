# SSTV Encoder

## Overview

**SSTV Encoder** is a browser-based tool that lets you convert images into Slow Scan Television (SSTV) audio signals directly in your browser. It supports popular ham radio SSTV formats such as Robot36, Scottie1, Martin1, and more. Allowing you to generate ready-to-transmit audio files without installing any software.

### Key Features

- Upload an image file (JPG, PNG, etc.)
- Convert images into SSTV audio tones
- Supports multiple SSTV modes: Robot36, Scottie1, Martin1, ScottieDX, etc.
- Real-time encoding progress and waveform preview
- Select transmission mode for speed/resolution trade-offs
- 100% client-side encoding, no server or external software required

## Live Demo

Try it here: [sstv-encoder.mathieurenaud.fr](https://sstv-encoder.mathieurenaud.fr)

## Technologies Used

- **JavaScript (Vanilla)** for encoding logic and UI
- **Web Audio API** for audio tone generation
- **SSTV Mode Specifications** for accurate VIS code and timing
- **HTML5 Canvas** for pre-processing and resizing images
- **Modular mode profiles** for Robot, Scottie, Martin, and more

## How to Use

1. Open the [live SSTV encoder](https://sstv-encoder.mathieurenaud.fr) in your browser.
2. Upload an image file.
3. Choose your preferred SSTV mode (Robot36, Scottie1, Martin1, etc.).
4. Click **Encode Image** to generate the SSTV audio file.
5. Play the file for transmission via your radio, or use the **Download Audio** button to save it.

## Supported Modes

- Robot36
- Robot72
- Scottie1
- Scottie2
- ScottieDX
- ScottieSDX
- Martin1
- Martin2

## Installation

No installation required. Just open the `index.html` file locally or use the hosted version online.

To run locally:

```bash
git clone https://github.com/Equinoxis/sstv-encoder.git
cd sstv-encoder
open index.html
```

## License

This project is licensed under the MIT License. See the [LICENSE](https://github.com/Equinoxis/sstv-decoder/blob/main/LICENSE) file for details.

## Author

**Mathieu Renaud**
[Website](https://resume.mathieurenaud.fr) · [GitHub](https://github.com/Equinoxis) · [LinkedIn](https://www.linkedin.com/in/mathieu-renaud-inge)

---

🔗 Project repository: [https://github.com/Equinoxis/sstv-decoder](https://github.com/Equinoxis/sstv-decoder)
