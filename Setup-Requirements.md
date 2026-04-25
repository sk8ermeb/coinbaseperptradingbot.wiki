## Requirements
Python 3.13.X available from the command line is the only requirement. So you must be able to run python3.13 --version or python --version and see that 3.13 is available. If you have multiple version's available just make sure python3.13 is also there in your command line. There is only one command required to run/install the program each time
### Linux/MacOS
**Ubuntu**
```
git clone https://github.com/sk8ermeb/coinbaseperptradingbot
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt update
sudo apt install python3.13
sudo apt install python3.13-venv
sudo curl -sS https://bootstrap.pypa.io/get-pip.py | sudo python3.13
./setup.sh
```
now python3.13 and pip is available on teh command line

### Windows
For windows you must also additionally have git installed a your system to run the linux pash script and python 3.13 must still be in your path. One you do open up git bash and run the same command 
`./setup.sh`

If you have write permissions to the folder it will automatically create the python virtual environment and install teh dependencies. See requirements.txt:
* coinbase-advanced-py==1.8.2
* uvicorn==0.38.0
* fastapi==0.121.2
* jinja2==3.1.6
* cryptography==46.0.3
* TA-Lib==0.6.8

## Config File
There are only a few options. But you can add TLS and a username and a password if you want to put this somewhere other than your own computer. See config.txt:

```
#change to 0.0.0.0 to allow other machines to connect
serverip:127.0.0.1

#change to 80 for default web port
serverport:8080

#don't require login to use the server
anonymous:true

#set a user name and password if anonomous is set to false.
#this will be a simple login for the site.
user:bob
pass:password

#set this to true if you want interactions to be encrypted
#definitely set to true if you set anonymous to false otherwise
#your password will be visible to the whole network. Also
#set port to 443 if you want the default port for TLS. You
#can use your own cert and key by matching the names in the
#data file data/server.crt and data/server.pem for the cert and
#key respectively. The system will autgenerate one if they aren't
#present
tls:false
```

If you want to host this somewhere not on your computer user the following config:
```
serverip:0.0.0.0
serverport:8080
anonymous:false
user:<username>
pass:<yourpassword>
tis:true
```

This will automatically create a usable certificate for hosting web pages. If you want to use an actual valid certificate just replace the ones it creates in `data/server.crt` and `data/server.pem`. 

## Manual Setup
If you encounter any problems with the setup script you can do everything manually. (go into git bash first if on windows) From the root directory:
1. Setup the python virtual environment if its not there
`python3.13 -m venv`
1. Go into the virtual environment
`source venv/bin/activate`
1. Install all the requirements
`pip install -r requirements.txt`
1. Run the web server
`python server/run.py`

## Run
Open up any browser on the same machine and type in the ip and port in the config file, `127.0.0.1:8080` by default. Other computer on the network can access the same thing if you changed you ip 0.0.0.0 then you need to type in the ip of the computer its running on
## Coinbase Credentials
You need to create your secret key for API trading on coinbase and enter it in the settings tab for it to be able to retrieve data or execute orders
