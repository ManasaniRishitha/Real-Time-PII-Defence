# 🔒 Real-Time PII Defense

An AI-powered Python application that detects and protects Personally Identifiable Information (PII) from text and datasets. The project combines **Named Entity Recognition (NER)** with **Regular Expressions (Regex)** to accurately identify and mask sensitive information before data is stored or shared.

---

## 📌 Features

- Detects Personally Identifiable Information (PII) in real time.
- Uses **Named Entity Recognition (NER)** for identifying personal names and entities.
- Uses **Regex pattern matching** for structured data detection.
- Masks sensitive information automatically.
- Reads and processes CSV datasets using Pandas.
- Generates a sanitized output file while preserving the original data.
- Easy to extend with additional PII patterns.

---

## 🔍 Detects the Following Information

- 👤 Person Names
- 📧 Email Addresses
- 📱 Phone Numbers
- 🆔 Aadhaar Numbers
- 💳 PAN Numbers
- 🏦 Bank Account Numbers
- 🔢 IFSC Codes
- 📍 Other custom sensitive information

---

## 🛠️ Tech Stack

- Python
- Regular Expressions (Regex)
- Pandas
- CSV
- Named Entity Recognition (NER)
- Git
- GitHub
- VS Code

---

## 📂 Project Structure

```
Real-Time-PII-Defense/
│
├── data/
│   ├── input.csv
│   └── output.csv
│
├── src/
│   ├── detector.py
│   ├── masker.py
│   └── main.py
│
├── requirements.txt
├── README.md
└── LICENSE
```

---

## ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/your-username/Real-Time-PII-Defense.git
```

Move into the project directory

```bash
cd Real-Time-PII-Defense
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Usage

Run the application

```bash
python main.py
```

The program will:

1. Read the input CSV file.
2. Detect sensitive information.
3. Mask all detected PII.
4. Save the sanitized data to the output CSV file.

---

## 📸 Example

### Input

| Name | Email | Phone |
|------|-------|-------|
| Rahul Sharma | rahul@gmail.com | 9876543210 |

### Output

| Name | Email | Phone |
|------|-------|-------|
| R***** S****** | r****@gmail.com | ******3210 |

---

## 🎯 Applications

- Data Privacy
- Healthcare Systems
- Banking Applications
- HR Management
- Customer Support Systems
- Government Portals
- Compliance with Privacy Regulations

---

## 🚀 Future Enhancements

- Web-based user interface using Flask or Streamlit.
- Support for PDF and Word document scanning.
- OCR support for image-based documents.
- Deep Learning-based NER models for higher accuracy.
- REST API integration.
- Multi-language PII detection.

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push to your branch.
5. Open a Pull Request.

---

## 📜 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Rishitha Manasani**

If you found this project helpful, consider giving it a ⭐ on GitHub!
