To implement this application first clone the repos

1. [Middle Tier Server Code( Node js and Mongo)](https://github.com/aakankshaduggal/cs5200-project-spring2020)
1. [Font End Code (React Js)](https://github.com/priyankachapala/react-project)

Open Terminals Tab at the two folders and execute the command to install all the required libraries
```zsh
npm install
```
Type the following command at cs5200-project-spring2020 terminal
```zsh
cd project-mongo
npm install mongoose
npm install express --save
```

Now kill any process running on port=30001
First find the PID using this command
```zsh
sudo lsof -i :3001
```
If nothing shows up after running this command then it means that port=3001 is empty.
else type this command
Now kill using the PID
```zsh
kill -9 <PID>
```

Type the following command at the terminal tab opened on cs5200-project-spring2020  folder
```zsh
node server.js
```
Run the following command at the react-project terminal
```zsh
npm start
```

The index page of the application will be displayed.


If you run into any issues with react
run the following command to get details about the vulnerabilities 
```zsh
npm audit
```
If there are any vulnerabilities present, it will show the details and also the commands to fix the vulnerabilities 

