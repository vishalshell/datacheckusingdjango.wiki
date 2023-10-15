## **DataCheckUsingDjango Wiki**

---

### **Home**

---

**Welcome to the DataCheckUsingDjango Wiki!**

This wiki contains comprehensive documentation, installation steps, FAQs, and more for the `DataCheckUsingDjango` project. Navigate through the sections below to get started!

**Table of Contents**
- [Introduction](#introduction)
- [Setup and Installation](#setup-and-installation)
- [Usage](#usage)
- [FAQ](#faq)
- [Contributions](#contributions)

---

### **Introduction**

---

`DataCheckUsingDjango` is a web application that enables users to upload Excel files and assess the quality of data within them. It evaluates datasets for missing values, duplicates, inconsistent data types, and more, providing detailed feedback for better data management.

---

### **Setup and Installation**

---

1. **Prerequisites**: Ensure Python (3.8 or newer) is installed on your system.
2. **Clone the Repository**: 
    ```bash
    git clone https://github.com/your-username/datacheckusingdjango.git
    ```
3. **Install Dependencies**: 
    ```bash
    cd datacheckusingdjango
    pip install -r requirements.txt
    ```
4. **Run Migrations**:
    ```bash
    python manage.py makemigrations
    python manage.py migrate
    ```
5. **Start the Server**:
    ```bash
    python manage.py runserver
    ```
6. Access the application at `http://127.0.0.1:8000/upload/`

---

### **Usage**

---

1. Navigate to the homepage.
2. Use the upload interface to select and upload your Excel file.
3. The system will process the file and display data quality insights, highlighting any issues found.
4. Optionally, download the rows with discrepancies for further analysis.

---

### **FAQ**

---

**Q: What formats of Excel files are supported?**
A: The application supports both `.xls` and `.xlsx` formats.

**Q: Are there any size limits for the Excel files?**
A: There's no specific limit imposed by the application itself, but larger files might take longer to process and might strain server resources.

**Q: Can I process multiple files at once?**
A: As of the current version, you can only process one file at a time. Batch processing might be added in future updates.

---

### **Contributions**

---

We welcome and value contributions! If you have suggestions or issues, please open an issue on GitHub. For code contributions or fixes, please fork the repository, make your changes, and submit a pull request.