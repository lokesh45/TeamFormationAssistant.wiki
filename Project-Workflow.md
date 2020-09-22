# Workflow

1. First and foremost you need to install NodeJS in your system. Please use this link as a guide to setup NodeJs<br> https://nodejs.org/en/docs/guides

2. Then Fork/Clone the repository.

3. Open 2 different terminals and navigate to the repository.

4. Open NodeJS folder in terminal-1 and run the command "node server.js". This would setup the server for the application. Do not close the terminal until unless you want to close the application itself. The server runs at port 3001 on the localhost. Here is the link:http://localhost:3001

5. Now the next step is to run our client, for this in the home directory, using terminal-2 run the command "npm start". This would kick start your application and you will be navigated to the web page. The client runs at port 3000 on the localhost. Here is the link:http://localhost:3000

#### Note

If you face any errors in running the server or client dont worry that may be because of express version mismatch, Please run these commands in both home directory and NodeJS directory,

1. node uninstall express.

2. node install express.

3. node install

Running these 3 commands in both the locations, would help update the packages as per the requirement.