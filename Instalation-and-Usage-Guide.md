# Installation

1. Install all the libs:

    `pip install -Ur requirements.txt`

2. Close your browser and run our graphical client:

    `python3 GUI.py`

3. Installation complete!
# Usage

1. Start the programm:

    `python3 GUI.py`

![](https://github.com/ZuozHK19/T2DA/blob/master/images/Programm_on_startup.png)

2. Press the green button

3. Read the initial analysis on the screen

4. Press "Show Report"

5. Study the report and see what you can learn from it!

# Console instructions

You can also use our tool on the command line:

1. Close your browser, then run:

    `python sqlreader.py`

Optionally put a copy of your cached SQLite database in the private folder if you want to keep your browser running.

2. Now pipe the resulting extracted content into our data packager, and save the resulting output, like this:

    `cat private/websites.csv | python packager.py datapackage > datapackage/data/places_100.csv`

3. Look at the contents of the datapackage folder for the resulting (anonymized) data and report.

4. ???

5. Profit!!!
