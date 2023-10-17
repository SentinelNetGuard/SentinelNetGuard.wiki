### Desktop Client(SentinelNetGuard Secure Connect)
To install SentinelNetGuard Secure Connect you have to download the installer or the portable (.exe) file from the public repo(As of 2023/10/17 the repo is private).

Then just run through the installer like you would with any other program. You should then be able to run "SentinelNetGuard-Secure-Connect" as an application.

When you've opened the application you'll be prompted to enter a login code. This code is obtained from the SentinelNetGuard website at https://sentinel.gibb.club/ where you can generate a new account, or login to an already existing one. Copy your login code and enter it into the desktop application to log in.

### Node(How do I host a Node?)
To host a node you'll first have to make sure you have a suitable server up and running. This could be anything from a Raspberry Pi, to a full installation of Ubuntu. It does not have to be a server running the server software, but it simplifies the installation quite a bit.

Once you have your server ready, make sure you have sudo Privileges and that you have direct ssh/terminal access.

When you're ready to host your node you can simply go to https://sentinel.gibb.club/main.php where you can create a new node instance. When creating a node instance in the web UI, you're not actually creating the node, this is mainly a reference to the node-server you'll be hosting in a bit.

When you have your instance ready, press the name of the instance to get to the node-control-panel. Here you can see information about your node. For a simple set up just click to copy the premade command under "Quick Host Setup" and paste it into your host-machines terminal. The setup script will automatically configure your node according to your "UNID"(Unique Node ID) and your "private_key"(Used to verify that you're the owner of the node, DO NOT SHARE WITH OTHERS). If everything goes well, you should now be seeing SentinelNetGuardNode on your screen and be hosting your first node! Congratulations.

(The Setup-script is currently made for Linux-based hosts only, but a windows and mac script will come shortly)