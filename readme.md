# Luke Duggan 

# Google Cloud 

# Video

## [Flask on cloud vm](https://www.loom.com/share/7b04be178f40480bb33db8e28d578949)

1. VM creation

- The first thing you need to do is create a vm.
- Machine configuration can all be left as is just change the machine type to e2-micro.
- Next change os and storage from debian to ubuntu and click "select".
- Then you will go to networking and under firewall select both "allow http traffic" and  "allow https traffic".
- Finally you click "create" to create the vm instance


![VM Creation](images/gc-vm-creation.png)


2. Networking (Port 5003 Open)
- After creating the vm instance go into the "set up fire wall rules".
- Next name the rule and give it a description. 
- Scroll down to "targets" and select all instances in the network.
- Then scroll down and click "TCP" and for the "Ports" section put "5003".
- Finally go to "Source IPv4 ranges" and put "0.0.0.0/0" and then click "create".


![Networking Port 5003](images/gc-networking-port-5003-open.png)


3. OS Update & Python Install

- Yow will go back to your vm instance and then click on "SSH" which will open another browser for the coding of the instance.
- The first thing that needed to be done was to update the OS which was done with the command "sudo apt update && sudo apt upgrade -y".


![OS Update](images/gc-os-update.png)


- After evertything is finished downloading to install git, python, and pip you will use the command "sudo apt install git python3 python3-pip python3.13-venv -y".


![Python Install](images/gc-python-install.png)


4. Flask App Running

- To deploy the flask we need to first copy the flask template command "git clone https://github.com/hantswilliams/HHA-504-2025-FlaskStarter.git".
- Next put in the command "cd HHA-504-2025-FlaskStarter/" which will then have you in the template.
- Then put in the command "python3 -m venv venv" to create a virtual environment.
- Next to activate the virtual environment "source venv/bin/activate".
- Then to install the requirements.txt you put in the command "pip install -r requirements.txt".
- Finally to run the app on port 5003 you put in the command "python3 app.py".


![Flask App Running](images/gc-flask-app-running.png)


- You will then go into another browser and put in the external IP additionally ending it with ":5003".


![Flask App Browser](images/gc-flask-app-running-browser.png)


5. Public IP Access


![Public IP Address](images/gc-public-ip-address.png)