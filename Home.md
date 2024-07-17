# Welcome to TransText's Wiki! 

This program was built in hopes of making file formatting more accessible for professionals in the transaltion world.

***

## Main
Click [here](https://github.com/DMartinV/TransText/blob/main/main.py) to browse the source file.
* Exit: option to close the application.
* Resources: option to view documentation of the application or the [GitHub repository](https://github.com/DMartinV/TransText).
* About: option to view the license and the about me.

![image](https://github.com/user-attachments/assets/0f4100ba-df08-467d-8cc5-64802ab1248a)

***

## Detect Encoding
Program that detects the character encoding of files. Click [here](https://github.com/DMartinV/TransText/tree/main/m1_detect_encoding ) to browse the source file.

This program has two versions: a command-line version and a GUI version.
### Command-line script

Usage: 

`$ python function_detectEncoding.py -i <file_path>`

Example: 

`$ python function_detectEncoding.py -i /path/file/name.txt`

### GUI
![image](https://github.com/user-attachments/assets/f6aa7df5-736f-4ab4-a84a-e1678dafc843)

***

## Convert Encoding
Feature that converts the encoding of a file. Click [here](https://github.com/DMartinV/TransText/tree/main/m2_convert_encoding ) to browse the source file.

This program has two versions: a command-line version and a GUI version.

### Command-line script
Usage: 

`$ python function_convertEncoding.py <sourceFile> -e <outputEncoding> [-o <outputFile>]`

Example:
 
`$ python function_convertEncoding.py /path/file.txt -e utf-8 -o /path/output/file.txt`

### GUI
![image](https://github.com/user-attachments/assets/ff7a7cf7-25fd-4ab4-8a52-952088298bf3)

## File to Text
Feature that extracts content from different file formats and saves it into plain text files. Click [here](https://github.com/DMartinV/TransText/tree/main/m3_file_text ) to browse the source file.

This program has two versions: a command-line version and a GUI version.

### Command-line script

Usage:

`$ python function_fileText.py <file> [-o <outputFile>]`

Example:

`$ python function_fileText.py /path/document.docx -o /path/output.txt`

### GUI
![image](https://github.com/user-attachments/assets/b30f9326-8a2b-470c-a1bb-b40fe6e6757f)

***

## PDF to Text
Feature that extracts content from PDF files and saves it into plain text files. Click [here](https://github.com/DMartinV/TransText/tree/main/m4_pdf_text ) to browse the source file.

This program has two versions: a command-line version and a GUI version.

### Command-line script

Usage:

`$ python function_pdfText.py [-i <pdf_file>] [-o <outputFile>]`

Example:

`$ python function_pdfText.py -i /path/document.pdf -o /path/output.txt`

### GUI
![image](https://github.com/user-attachments/assets/6b322410-7d62-40ca-8102-e846d6905cf0)

***

## Excel to Text
Feature that extracts content from Excel files and saves it into plain text files. Click [here](https://github.com/DMartinV/TransText/tree/main/m5_excel_text ) to browse the source file.

This program has two versions: a command-line version and a GUI version.

### Command-line script

Usage:

`$ python function_excelText.py [-i <excel_file>] [-o <outputFile>]`

Example:

`$ python function_excelText.py -i /path/document.xlsx -o /path/output.txt`

### GUI
![image](https://github.com/user-attachments/assets/cdf7e090-82c4-472a-93a7-b34361f89c6f)

***

## Image to Text
Feature that extracts textual content from images and saves it into a plain text file. Click [here](https://github.com/DMartinV/TransText/tree/main/m6_image_text )to browse the source file.

Before using this feature, you must install pytesseract. Click [here](https://github.com/tesseract-ocr/tessdoc/blob/main/Installation.md) to see the installation process.

This program has two versions: a command-line version and a GUI version.

### Command-line script

Usage:

`$ python function_imageText.py -i <image_path> [-l <language_code>] [-o <output_file>]`

Example:

`$ python function_imageText.py -i /path/image.jpg -l eng -o /path/output.txt`

### GUI
![image](https://github.com/user-attachments/assets/a9c208ad-1e39-4017-9360-8a3632ffde0d)
