***(To do after resolving issue #16)***
## Flask 
Please ensure that python3 is already installed in the system.

Set up Flask in order to use the python script as an api from NodeJS. Follow the steps in order to achieve this.<br />
Go to the root of the repository and run 'cd api'.

Set up a virtual environment.<br />
For Unix-based systems, run<br />
  **$ python3 -m venv venv**<br />
  **$ source venv/bin/activate**<br />
   **(venv) $ _**<br /><br />
   
For Windows based systems, run<br />
  **$ python -m venv venv**<br />
  **$ source venv/Scripts/activate**<br />
   **(venv) $ _**<br /><br />

Install flask and dotenv packages for python.<br />
  **$ pip install flask python-dotenv**<br /><br />

Now, run the Flask server<br />
  **(venv) $ flask run**<br /><br />

The api is now active on http://127.0.0.1:5000/