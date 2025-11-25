# How to use this repository
This repository is meant to check whether the transactions on the bankaccount also exist in E-boekhouden.

The setup of this repository is as follows:
1) Clone this respository into a local directory (preferably not a directory which syncs with OneDrive)
2) Setup a virtual environment if you like (recommended)
3) Run `pip install requirements.txt`
4) Prepare the input data:

## Preparing E-Boekhouden Data
This is downloaded as follows:
1) Go to grootboek current bankaccount
2) Select desired date range
3) Download .csv, this is located on the right just just above the first mutation. It is grouped together with a download to PDF icon and another one.
4) Rename this file to a convenient name and put it in the same directory as the main script.

## Preparing the bank file
1) Download csv seperated file from desired start to end date from Rabobank
2) Open in Excel and use function 'text to columns'
3) Remove all columns except for 'Date' and 'Amount'
4) Save as tab delimited semicolon delimited file.

# Running the code
Run the code with your IDE or through the command line with `python main.py` from the main directory of this repository.
It asks through the terminal for the input files + the begin and end date. 

Keep in mind that everytime the script runs it deletes some lines from the E-boekhouden file. Thus everytime you run this script you should make sure you input the original but renamed file in this repository!

The result is called 'Faults in the current bankaccount.csv', this is then passed to the treasurer who should solve these issues.

