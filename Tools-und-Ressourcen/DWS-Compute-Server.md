#Ressourcen #Forschung 

### Set-up and usage of DWS Compute Server 
This guide shows how to run experiments using Jupyter Notebook and Tensorboard on the DWS Compute Servers. 
#### Setup (only once) 
###### Connect to VPN 
Use your normal VPN client (e.g. Cisco AnnyConnect) to connect to `vpn.uni-mannheim.de`. 
###### Reserve ports for communication with DWS Compute Server 
To communicate with the server, you will need to use certain ports on the server. To ensure that these ports are not used by multiple users at the same time, users are supposed to note their ports in the [DWS Wiki](https://wiki.dws.informatik.uni-mannheim.de/doku.php?id=knowledge:runjupyternotebookoncomputeserver#used_ports_jupyter_notebook). 
###### Connect to DWS Server via ssh 
You need the name of the server (e.g. `<server> := dws-04`), your user name (e.g. `<user> := mpernpei`) and the ports that you want to forward to your localhost (e.g. `<port_jupyter> := 8908, <port_tensorboard> := 6009`). 
Next, add the following to your ssh config file, replacing the placeholder with the appropriate values: 
```
Host <server>
HostName <server>.informatik.uni-mannheim.de
User <user>   
LocalForward <port_jupyter> localhost:<port_jupyter>
LocalForward <port_tensorboard> localhost:<port_tensorboard>
``` 

Now you can connect to the server `<server>` by calling `ssh <server>` in your terminal (you will be prompted for your password). When you're connected, the current directory is `/home/<user>`. You should switch to `/work-ceph/<user>` since storage capacity in the `/home/` folder is limited. To do so, type `cd /work-ceph/<user>`. 
###### Install the required applications/libraries on the server 
- [Install conda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/linux.html)
- Create a virtual environment for Jupyter Notebook: `conda create --name jupyter python=3`
- Activate the environment: `conda activate jupyter` 
- Install required packages within the environment: `pip install tensorflow` etc. 
- To make use of GPUs, install _cudatoolkit_: `pip install cudatoolkit` 
###### Configure Jupyter Notebook 
Create a Jupyter Notebook config file with the content 

```
c.NotebookApp.ip = '0.0.0.0' # will bind on all interfaces c.NotebookApp.open_browser = False 
c.NotebookApp.port = <port_jupyter>
```
###### Start applications on the server 
Always use `nice` to start an application on the server and run it in the background using `&`. Otherwise, you can't use any other commands in the ssh terminal while the application is running. For example, to start Jupyter Notebook, type `nice -n 5 nohup jupyter notebook &` (you don't have to specify the port since this has already been done in the config file). For Tensorboard, the command is `nice -n 5 nohup tensorboard --port=<port_tensorboard> --logdir=/work-ceph/<user>/tensorboard &`. 
###### Check which applications are currently running 
- `ps -u <user>` lists all your running processes 
- `lsof -i -P -n | grep LISTEN` lists all open ports 
- For an interactive process view, use `htop` 
- `watch nvidia-smi` shows GPU utilization 
#### Usage (every time) 
###### Connect to VPN 
Use your normal VPN client (e.g. Cisco AnnyConnect) to connect to `vpn.uni-mannheim.de`. ### Check current server workload Open the [DWS Monitor](http://moni.dws.informatik.uni-mannheim.de/?overview) to see the server workload and to choose your Compute Server accordingly. 
###### Connect to DWS Server via ssh
Connect to the server `<server>` by calling `ssh <server>` in your terminal (you will be prompted for your password). 
###### Use the server for computations in your browser 
When Jupyter Notebook is running on port `<port_jupyter>` on the server, and you have forwarded this port to your machine in the ssh config file, you should be able to open `localhost:<port_jupyter>` in your browser and use Jupyter Notebook. The same holds for Tensorboard. 
###### Use the server for computations from your IDE 
Open a Jupyter Notebook in your IDE and switch from the default _Managed Jupyter Server_ to the _Configured Jupyter Server_ `http://localhost:<port_jupyter>/`. Note that the packages you import in the notebook must be installed on the DWS server (in the active virtual environment), not on your machine. 
###### Shutdown 
Quit the ssh connection by typing `exit` in the terminal window. You don't have to quit your running applications. This way, you can immediately use Jupyter Notebook and Tensorboard after you log in next time.
