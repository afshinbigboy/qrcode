
# QR-Code Project

This repository contains code and resources for generating QR-codes. The project is organized for easy experimentation and extension.

## Project Structure

```
qrcode/
├── README.md
├── requirements.py
├── res/
│   ├── qr_aaa.png
│   ├── ...
│   └── qr_xxx.png
└── src/
	 └── qrcode_gen.ipynb
```

- **requirements.py**: Python script for managing dependencies.
- **res/**: Contains source codes for QR-code image generation.
- **src/qrcode_gen.ipynb**: Jupyter notebook for QR code generation and deep learning experiments.

## Features
- Generate QR codes using custom or standard methods.

## Getting Started

1. **Clone the repository**
	```zsh
	git clone https://github.com/afshinbigboy/qrcode.git
	cd qrcode
	```
2. **Install dependencies**
	Ensure you have Python 3.8+ installed. Install required packages:
	```zsh
	pip install -r requirements.py
	```
3. **Run the notebook**
	Open `src/qrcode_gen.ipynb` in Jupyter Lab or VS Code and follow the instructions in the notebook.

## Usage
- Modify the notebook to experiment with different QR code images.
- Use the images in `res/`.

## Contributing
Pull requests and suggestions are welcome! Please open an issue for major changes.

