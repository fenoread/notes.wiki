### Installation
Verify installation: go to CMD.exe, then enter

`python --version`, 

then the correct version software will shown up. 
### Set up a virtual environment 
Navigate to the home directory, for example, `C:\Users\z3302987\`. Set the working folder within the directory
```
mkdir djangogirls
cd djangogirls
```
Set the virtualenv in the new folder, and call it myvenv. Type `python3 -m venv myvenv` in the directory, such as 
```
C:\Users\z3302987\djangogirls> C:\Python34\python -m venv myvenv
```
To start the virtualenv, enter the code in the directory
```
C:\Users\z3302987\djangogirls> myvenv\Scripts\activate
```
###Installing Django
A latest version of `pip` is required for Django. Under virtualenv and in the directory, enter
```
pip install --upgrade pip
```
Once installed, run
```
pip install django~=1.10.0
```

