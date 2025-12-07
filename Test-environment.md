***The test environment is intended for developers.***

___
1. ***Install***
- We need a [Virtual Environment](https://docs.python.org/3/library/venv.html) to create an independent Python environment. We'll use `python3-venv (universe)` and in this example, *Ubuntu/debian*.

* Command to install the packages:
``` 
sudo apt-get install python3-venv  
```
* To create a virtual environment:
```
python3 -m venv /home/BENUTZER/venv-test 
```
* Activate the user: 
```
source /home/BENUTZER/venv-test/bin/activate
```
___ 
3. ***Dependencies***

* In the virtual environment:
```
pip install -r requirements.txt
pip install -r requirements-dev.txt
```
The reason is that the test needs the same packages as the main project.
___
3. ***Run test***

* Go to the `/assistant-proxy` folder and run:
```
pytest
```
* Standard output:

<img width="912" height="942" alt="Bildschirmfoto 2025-12-07 um 21 51 00" src="https://github.com/user-attachments/assets/1c5a9392-7d1c-4796-b234-2600091bad2e" />

---

