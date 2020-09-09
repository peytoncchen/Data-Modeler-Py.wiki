## Welcome to the Data Modeler for Power Calculations Wiki!
Data Modeler is an application designed to help scientists in the early-stages of designing an experiment with animal models or other subjects. It can generate data models to help scientists appropriately estimate the power of their experiment and adjust their experimental parameters accordingly. This application is an open-source project and you are welcome to clone the source code and add to or modify it.

## Running with Python 3 
- Requirements
  - Download and install [Python](https://www.python.org) 3.5+
  - Clone the project:
  ```
  git clone https://github.com/peytoncchen/Data-Modeler-Py.git
  ```
    - Or: download the source code into a zip file from the green button labelled 'Code'
  - (Optional but highly recommended): Make sure you are in the source code directory and set up a python virtual environment with
  ```
  python3 -m venv NameOfVenv
  ```
  - To activate the virtual environment:
  ```
  source venv/bin/activate
  ```
  - Make sure you are in the source code directory and install all necessary dependencies:
  ```
  pip install -r requirements.txt
  ```
  - Run!
  ```
  python3 datamodeler.py
  ```
  - If you want to compile into a single executable, you can use pyinstaller or py2exe (need to install yourself) or py2app (included in installing requirements.txt)
  ```
  python3 py2appfiles/setup.py py2app
  ```