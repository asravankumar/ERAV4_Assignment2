# Image Text Extractor with Flask and Tesseract OCR

A simple web application built with Flask that allows users to upload an image and extract text from it using the Tesseract OCR engine. The extracted text is displayed side-by-side with the uploaded image in a clean, responsive Bootstrap interface.

---

## Features

- Upload any image file (JPEG, PNG, etc.)
- Perform Optical Character Recognition (OCR) locally using Tesseract
- Display the uploaded image alongside the extracted text
- Responsive and user-friendly interface built with Bootstrap 5
- No external API keys or cloud services required — all processing happens locally

---

## Demo

After starting the Flask server, open the app in your browser at:

http://127.0.0.1:5000


Upload an image containing text and view the recognized text immediately below with the image side-by-side.

---

## Getting Started

### Prerequisites

- Python 3.7 or newer
- [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) installed on your system and accessible from the command line

### Installation

1. Clone this repository:

git clone https://github.com/your-username/image-text-extractor.git
cd image-text-extractor


2. (Recommended) Create a virtual environment and activate it:

python3 -m venv venv
source venv/bin/activate # Linux/MacOS
venv\Scripts\activate # Windows


3. Install Python dependencies:

pip install -r requirements.txt


4. Ensure Tesseract OCR is installed:

- **Ubuntu:**  
  ```
  sudo apt update
  sudo apt install tesseract-ocr
  ```
- **MacOS (Homebrew):**  
  ```
  brew install tesseract
  ```
- **Windows:**  
  Download installer from [Tesseract at UB Mannheim](https://github.com/tesseract-ocr/tesseract/wiki) and add to PATH.

### Running the Application

python app.py


Visit `http://127.0.0.1:5000` in your web browser.

---

## Project Structure

├── app.py # Main Flask application
├── requirements.txt # Python dependencies
├── templates/
│ └── index.html # HTML template with Bootstrap
├── uploads/ # Folder to store uploaded images (auto-created)
└── README.md # Project documentation


---

## Dependencies

- Flask - Web framework
- Pillow - Image processing
- pytesseract - Python wrapper for Tesseract OCR

---

## Notes

- The app saves uploaded images to a local `uploads/` folder.
- Ensure the uploads folder is writable by the application.
- Large images might take longer to process; consider resizing for performance.

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Contact

For questions or issues, please open an issue or contact [your-email@example.com].
