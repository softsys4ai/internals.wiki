# Step 1: Set up the GPU server
Create, in the GPU server (OS is Ubuntu), there is a sudo user, aisys, and there is a pair of private-public keys associated with the user aisys. That is, inside the campus network, one can access the GPU server by using the private key for the user aisys.

# Step 2: Create a new VPS in a cloud service provider, e.g. AWS
* Create a VPS (OS is Ubuntu) with an IP. 54.197.93.250
* Create a sudo user, aisys, with a password, in the VPS
* Enable ssh service in the VPS
  ```
  sudo apt update
  sudo apt install openssh-server
  sudo systemctl status ssh
  ```
* Create a pair of ssh keys for the user aisys in the VPS
* Enable the access to the VPS using the private key for aisys by attaching the public key to the file /home/aisys/.ssh/known_hosts in the VPS
* Copy private key to the GPU server and distribute to users who need to access the VPS

# Step 3: Set up the reverse ssh tunnel
* Initiate the reverse ssh tunnel from the GPU server by setting up a system service such that it will be automatically restarted if it is out of service.
* To set up the system service, aisys_tunnel.service, A template is shown below. Whenever using a new VPS, it needs to replace, in /etc/systemd/system/aisys_tunnel.service, **the private key** (the id_rsa_vps file in the template) for accessing the new VPS and **the public IP** (54.197.93.250 in the template) of the VPS with the new ones. After updating the aisys_tunnel.service, it will need to disable the current aisys_tunnel.service, and then enable the update aisys_tunnel.serivce.
``` 
 [Unit]
 Description=Maintain Tunnel
 After=network.target
 
 [Service]
 User=aisys
 ExecStart=/usr/bin/ssh -i /home/aisys/.ssh/id_rsa_vps  -o ServerAliveInterval=60 -o ExitOnForwardFailure=yes -gnNT -  R 22122:localhost:22 aisys@54.197.93.250
 RestartSec=15
 Restart=always
 KillMode=mixed
 
 [Install]
 WantedBy=multi-user.target
```

# Step 4: Connect to the reverse ssh tunnel without explicitly specifying the private key
* Copy the private key, which is used to access the gpu server, to the VPS at ~/.ssh/id_rsa. Having the default path (default key name, id_rsa) is to have ssh automatically pick it when the VPS connects to the reverse tunnel.
 
# Step 5: Testing
* On a local machine, open a terminal and connect to the VPS:
  > `ssh -I <private key to access the VPS> aisys@<IP of the VPS>`
* On the VPS, connect to the reverser ssh tunnel:
  > `ssh -p 22122 aisys@localhost`
* On the GPU server, switch to your own user instead of using login user, aisys
  > `su - <your user account on the GPU server>`
 

# Reference:
 1.  [README-setup-tunnel-as-systemd-service.md](https://gist.github.com/drmalex07/c0f9304deea566842490)
 2.  [Self healing reverse SSH setup with system](https://blog.stigok.com/2018/04/22/self-healing-reverse-ssh-systemd-service.html)
 3.  [How to Set Up SSH Keys on Ubuntu 20.04](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys-on-ubuntu-20-04)
 4.  [Set up SSH public key authentication to connect to a remote system](https://kb.iu.edu/d/aews)
 5.  [SSH reverse tunnel - disable request for password when using key authentication](https://unix.stackexchange.com/questions/583771/ssh-reverse-tunnel-disable-request-for-password-when-using-key-authentificatio)
 6.  [How to Fix SSH Failed Permission Denied](https://phoenixnap.com/kb/ssh-permission-denied-publickey)
