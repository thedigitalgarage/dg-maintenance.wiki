If the needs arises to add another node to the Digital Garage cluster, you will need to do the following:

## Create VM

1. Create VM on CloudSigma. Refer to TDG-CloudSigma VM Inventory for individual VM specs.
2. To create primary HDD, clone CentOS 7.3 Server image from CloudSigma library. Rename and resize drive accordingly.
3. Log in using default CloudSigma credentials. You should be prompted to change the password on first login, if not change the password immediately after logging in with the default password. **Use high-complexity password and _never_ use this account.**
4. Create the Ansible account. `echo "ansible-admin ALL = (root) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/ansible-admin` followed by` chmod 0440 /etc/sudoers.d/ansible-admin`
5. Switch to the ansible-admin account. `sudo su - ansible-admin`
6. Create the .ssh directory `mkdir .ssh` and enter the directory `cd .ssh`.
7. Copy the ansible-admin authorized_key to the directory. The simplest way to do this is to open the key with vim on any other machine in the cluster, then copy/paste it's contents to the same file on the new server.
8. Once the file has been created, change the permissions on it `chmod 600 authorized_key`
9. Leave the directory `cd ..` and set permissions on the .ssh directory `chmod 700 .ssh`.
10 Test the key by connecting to the new machine from io-admin as ansible-admin `ssh ansible-admin@192.168.14.xxx`. You should now be able to connect without a password.
5. Modify `/etc/hostname` to reflect specific VM.
6. Modify `/etc/hosts` as desired (This will be updated via Ansible later.)
7. Run nmtui. Rename Wired Ethernet Adapter to eth1 and configure network settings for specific VM.
8. Create your personal username (admins only): `useradd -d /home/USERNAME -m USERNAME`.
9. Set your password: `passwd USERNAME`.
10. Give your admin username passwordless sudo: `echo "USERNAME ALL = (root) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/USERNAME` followed by` chmod 0440 /etc/sudoers.d/USERNAME`.
11. 

## Run the Ansible Prep playbook

SSH on CloudSigma is finicky. If you add your key and attach to a VM it might import your key but, more often than not, it will not set the permissions correctly, preventing you from logging in. 

1. Confirm your SSH key has been copied to _**/home/USERNAME/.ssh/authorized_keys**_.
2. Confirm your permission level on the .ssh directory is set to 700 and everything inside it is set to 600.
3. Confirm that the owner of .ssh and authorized_keys is the user in whose home directory they are located.
4. Run `sudo sed -i "s/RSAAuthentication no/RSAAuthentication yes/g" /etc/ssh/sshd_config` to enable RSA Authentication.
5. Run `sudo sed -i "s/PubkeyAuthentication no/PubkeyAuthentication yes/g" /etc/ssh/sshd_config` to enable Pubkey Authentication.
6. Run `sudo sed -i "s/PasswordAuthentication yes/PasswordAuthentication no/g" /etc/ssh/sshd_config` to disable Password Authentication.
7. Restart the SSHD service: `sudo systemctl restart sshd.service`.

Reboot the VM with `reboot`. Once the VM is at the login prompt you should be able to log in via ssh using your key.

## Install Prerequisites

1. Install base packages: `sudo yum install git bind-utils iptables-services bridge-utils bash-completion ntp ntpdate ntp-doc mlocate multitail vim mc tree pyOpenSSL nano net-tools wget`
2. Update system packages: `sudo yum update`
3. Reboot.
4. Install EPEL repository: `sudo yum -y install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm`
5. Disable EPEL repo globally: `sudo sed -i -e "s/^enabled=1/enabled=0/" /etc/yum.repos.d/epel.repo`
6. Create the Ansible user: `sudo useradd`
7. Give the Ansible user passwordless sudo: `echo "ansible-admin ALL = (root) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/ansible-admin` and `sudo chmod 0440 /etc/sudoers.d/ansible-admin`.

## Install Docker

1. SSH to io-admin
2. su to ansible-admin
3. Edit `/opt/TDG-ansible/hosts/hosts-io` and add the new node information under the [new_nodes] section. 
4. Check /etc/hosts to make sure the new node has been added there. If it's not there add it. 
5. run `ansible-playbook /opt/TDG-ansible/playbook/new_node/new_node_docker.yml`