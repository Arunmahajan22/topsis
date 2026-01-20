Title: TOPSIS Web Service Implementation
1. Methodology
The TOPSIS (Technique for Order of Preference by Similarity to Ideal Solution) follows a structured mathematical approach to multi-criteria decision making.

Data Collection: Input CSV file containing the alternatives and criteria.

Data Pre-Processing: Normalizing the decision matrix to ensure comparability across different units.

Model Training: Applying weights to the normalized matrix based on criteria importance.

Model Testing: Calculating the distance of each alternative from the Ideal Best (+) and Ideal Worst (-) solutions.

Result Analysis: Computing the TOPSIS score and ranking the alternatives.

2. Description
This web service allows users to upload a dataset and receive ranked results directly via email. It is built using Python (Flask) and Pandas for efficient data processing.

Functionality: Automates the TOPSIS ranking process.

Core Library: Uses NumPy for matrix calculations and Pandas for CSV handling.

Input Requirements: A CSV file with at least three columns (the first being the object name).

Other Information: Includes automated email delivery of results using SMTP.

3. Input / Output
The service requires specific inputs to calculate the relative closeness of each alternative to the ideal solution.
<img width="938" height="171" alt="Screenshot 2026-01-20 223528" src="https://github.com/user-attachments/assets/7573b281-7485-445d-a1fe-f10d2052fcaa" />

4. PyPI Package
The TOPSIS implementation is available as a Python package on PyPI.

PyPI Package Name:
Topsis-ArunMahajan-102303346
<img width="1464" height="85" alt="Screenshot 2026-01-20 174747" src="https://github.com/user-attachments/assets/b5128047-6ef5-47c0-a1c3-ffcf61d2e149" />


Installation Command:

pip install Topsis-ArunMahajan-102303346

Command Line Usage:

python topsis.py INPUT_FILE WEIGHTS IMPACTS OUTPUT_FILE

Example

python topsis.py data.csv "1,1,1,2" "+,+,-,+" result.csv

5. Live Link
The application is deployed and accessible at the following address:
https://arunmahajan07.pythonanywhere.com/

6. Screenshot of the Interface
The interface is designed to be clean and user-friendly, as shown below:
<img width="600" height="358" alt="image" src="https://github.com/user-attachments/assets/0f9ccc1d-5dda-4ad6-8316-6b195334b9eb" />

7.Error Handling

The program handles the following cases:

*Incorrect number of command-line arguments

*File not found exception

*Input file with less than three columns

*Non-numeric values in criteria columns

*Mismatch between number of weights, impacts, and criteria

*Invalid impact symbols

8. Conclusion:

This project provides a complete and automated solution for TOPSIS-based decision making using both a command-line interface and a web-based application.

9. Author:
    
Arun Mahajan

10. License:
    
This project is intended for academic and educational use.

