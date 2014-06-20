Welcome to the Ceph wiki!

With this procedure you will deploy a Ceph cluster made by one node running a metadata server, a monitor and acts as admin node too and 2 OSD nodes. The admin node will be "group0vm1" meanwhile the 2 OSDs will be "group0vm2" and "group0vm3".

On every cluster node create a "ceph" user and set to it a new password:

`sudo useradd -d /home/ceph -m ceph`

`sudo passwd ceph`

To provide full privileges to the user, add the following to /etc/sudoers.d/ceph:
echo "ceph ALL = (root) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/ceph
sudo chmod 0440 /etc/sudoers.d/ceph

Configure your admin node with password-less SSH access to each node running Ceph daemons (leave the passphrase empty), so on your admin node group0vm1 run:

ssh-keygen
Generating public/private key pair.
Enter file in which to save the key (/ceph-client/.ssh/id_rsa):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /ceph-client/.ssh/id_rsa.
Your public key has been saved in /ceph-client/.ssh/id_rsa.pub.

Copy the key to each cluster node:

ssh-copy-id ceph@ceph-server