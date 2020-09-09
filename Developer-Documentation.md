## Overview of the app design
The main file, ```datamodeler.py```, is the main file that calls functions from other files and sets up the UI according to user inputs. More complex calculations as well as the objects which used to store user inputs. To modify button logic, GUI elements, events, and other user inputs, edit in the ```datamodeler.py``` file. The functions are stored chronologically in button order on the GUI, with miscellaneous decomposed function all the way at the bottom of the file. To modify the heavier calculations, string processing, and statistical model analysis, you can find these functions in the ```modules/``` folder.


### PyQt5
This program is build on top of the **PyQt5** GUI package. Static UI elements were created using **QtDesigner**, an interactive GUI for designing GUI's from **QtCreator**. This outputs a ```.ui``` file which can be turned into a ```.py``` file with a command. In order to modify the ```.ui``` file, follow these steps:
 - Download and install QtDesigner or QtCreator (QtCreator comes with QtDesigner).
 - Open ```Mainwindow.ui``` with Qt's software, you now have access to change and modify the GUI as you wish.
 - To convert the ```.ui``` file into ```.py```, save the ```.ui``` file and run the following command in the command line:
  ```
  pyuic5 -x Mainwindow.ui -o modules/Mainwindow.py
  ```
- This will translate the ```Mainwindow.ui``` file into a python file which will automatically be integrated into the larger ```datamodeler.py``` file.

### File Breakdowns
- ```datamodeler.py```: Main file that handles all the button logic, user inputs, calls other files/functions
- ```Mainwindow.ui```: File utilized by QtDesigner for static UI elements
- ```modules/Mainwindow.py```: File generated from ```pyuic5``` that sets up bare-bones static UI components in usable Python file format
- ```modules/autofillCP.py```: Functions utilized for Cartesian Product autofill feature for lower sample sizes, allows for full factorial design, uses ````itertools.product```
- ```modules/autofillLD.py```: Functions utilized for Quasi-Random Low Discrepancy sequence algorithm, second option for auto-gen grid.
  - Check out this paper for more information: http://extremelearning.com.au/unreasonable-effectiveness-of-quasirandom-sequences/
- ```modules/displaypd.py```: Holds class object for standard displaying of pandas dataframes in QTableViews, based on PyQt's MVC-like architecture
- ```modules/exportxlsx.py```: Holds functions which allow for parsing all data from app, formatting, and exporting .xlsx files from the current session
- ```modules/generateglm.py```: One of the most important files, contains all the functions necessary for GLM analysis of data and returns the results
- ```modules/inputs.py```: Defines Inputs object, stores input data in various lists, handles functions for translating QLineEdit data to storing of data
- ```modules/results.py```: Defines Results object, stores result data in various lists, handles functions for generating dependent variable values, error values, and some logic for storage
- ```modules/textmanager.py```: Holds functions for the export buttons (export text file of runs and export SAS runs)
- ```modules/verify.py```: Contains functions that verify user inputs in app or imported files to make sure they conform to the expected input

 