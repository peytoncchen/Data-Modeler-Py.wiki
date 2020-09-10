## Instructions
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
  python3 freezingfiles/setup.py py2app
  ```