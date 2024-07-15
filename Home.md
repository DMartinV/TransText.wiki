# Welcome to TransText's Wiki! 

This program was built in hopes of making file formatting more accessible for professionals in the transaltion world.

***

## Main
Click [here](https://github.com/DMartinV/TransText/blob/main/main.py) to browse the source file.
* Exit: option to close the application.
* Resources: option to view documentation of the application or the [GitHub repository](https://github.com/DMartinV/TransText).
* About: option to view the license and the about me.

![image](https://github.com/user-attachments/assets/dc7c5b19-0f3c-43a2-9163-de2be5908cad)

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

![image](https://github.com/user-attachments/assets/226bdee0-3dbc-444b-b000-e15a1e8271f2)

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

![image](https://github.com/user-attachments/assets/a94537cf-c6c4-4e09-bc55-91e5f98611c5)

## File to Text
Feature that extracts content from different file formats and saves it into plain text files. Click [here](https://github.com/DMartinV/TransText/tree/main/m3_file_text ) to browse the source file.

This program has two versions: a command-line version and a GUI version.

### Command-line script

Usage:

`$ python function_fileText.py <file> [-o <outputFile>]`

Example:

`$ python function_fileText.py /path/document.docx -o /path/output.txt`

### GUI

![image](https://github.com/user-attachments/assets/bfe4f08d-d0a6-42d6-bf98-d384ca5e4b2d)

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

![image](https://github.com/user-attachments/assets/f0b72283-2207-44ad-a40a-a187bb15d3bd)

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

![image](https://github.com/user-attachments/assets/d067db06-afc5-4116-ac00-fbc51dd216ab)

***

## Image to Text
Feature that extracts textual content from images and saves it into a plain text file. Click [here](https://github.com/DMartinV/TransText/tree/main/m6_image_text )to browse the source file.

This program has two versions: a command-line version and a GUI version.

### Command-line script

Usage:

`$ python function_imageText.py -i <image_path> [-l <language_code>] [-o <output_file>]`

Example:

`$ python function_imageText.py -i /path/image.jpg -l eng -o /path/output.txt`

### GUI

![image](https://github.com/user-attachments/assets/0294495d-a711-4538-8d6a-8fe372d0a3dc)

