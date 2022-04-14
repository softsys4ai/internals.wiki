# Access to GPU server
* Step 1: log in to the ssh proxy server using the account. 54.197.93.250 is the IP of the proxy server and may be updated. Please ensure that the IP and the private key are up to date before issuing the connection.
   > `ssh -i <private_key_to_proxy_server> aisys@54.197.93.250`

* Step 2: Use the existing reverse ssh tunnel to connect to the GPU server using the user account, aisys
   > `ssh -p 22122  aisys@localhost`

* Step 3: Switch to your user account in the GPU server 
   > `su - <your username>`

# To check which GPUs are currently used
> `nvidia-smi`
* Check the memory-Usage.

# To reserve GPUs resources
Please update the Google sheet, [Resource_Reservation_on_GPU_Server](https://docs.google.com/spreadsheets/d/1Hf3_9NI1RZkJTQ0SLZ0nRWAN7qsdBhjKU5mAvP-jiic/edit#gid=0), and send a message in the slack channel, gpu-reservation, if your reservation will be more than one week or will take over all GPUs.

# Data Transfer
Inside /nfs/general/ in the GPU server, there is a folder under your username. This folder can be used to automatically transfer your files between the GPU workstation and the data-archiving server, which can be accessed through a web portal (https://pjamshid-nas.us6.quickconnect.to/).

When transferring files into the data-archiving server, copy/move your files to your folder inside  /nfs/general/, say the folder,  /nfs/general/suj. You will observe that the ownership of the files inside  /nfs/general/suj will change to “1028 users” where 1028 is the user id of ‘suj’ in the data-archiving server. 

When transferring files to the GPU server, if you can access to the campus network, you can use the command ‘scp’ with your credential in the GPU server. But if can not access to the campus network, you can login the web portal of the data-archiving server, open ‘File Station’ and then drag files into your folder under the shared directory ‘DataTransfer’.