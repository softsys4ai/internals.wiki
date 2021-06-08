# Access to GPU server
* Step 1: log in the ssh proxy server using the account
   > `ssh -i <private_key_to_proxy_server> aisys@174.129.82.203`

* Step 2: Use the existing reverse ssh tunnel to connect to the GPU server using the user account, aisys
   > `ssh -p 22122  aisys@localhost`

* Step 3: Switch to your user account in the GPU server 
   > `su - <your username>`

# To check which GPU's are currently in use
> `nvidia-smi`
Check the memory-Usage. As you can see in the below example GPU-0 is currently in use.
![GPU-Usage](https://drive.google.com/file/d/1Zk9sV_5l_8CRQvFXt4yA8V6FmyZLBzEi/view?usp=sharing)

# Data Transfer
Inside /nfs/general/ in the GPU server, there is a folder under your username. This folder can be used to automatically transfer your files between the GPU workstation and the data-archiving server, which can be accessed through a web portal (https://pjamshid-nas.us6.quickconnect.to/).

When transferring files into the data-archiving server, copy/move your files to your folder inside  /nfs/general/, say the folder,  /nfs/general/suj. You will observe that the ownership of the files inside  /nfs/general/suj will change to “1028 users” where 1028 is the user id of ‘suj’ in the data-archiving server. 

When transferring files to the GPU server, if you can access to the campus network, you can use the command ‘scp’ with your credential in the GPU server. But if can not access to the campus network, you can login the web portal of the data-archiving server, open ‘File Station’ and then drag files into your folder under the shared directory ‘DataTransfer’.