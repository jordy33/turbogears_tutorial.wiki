Step 1: Import Erlang GPG Key
Run the following commands to import Erlang repository GPG key

```
wget -O- https://packages.erlang-solutions.com/ubuntu/erlang_solutions.asc | sudo apt-key add -
```

Step 2: Add the Erlang Repository
Once you have imported the key, add the repository to your Ubuntu 18.04 system by running the following commands:

```
echo "deb https://packages.erlang-solutions.com/ubuntu bionic contrib" | sudo tee /etc/apt/sources.list.d/rabbitmq.list
```

Step 3: Install Erlang
The last step is the actual installation of Erlang. Update your system package list and install Erlang
```
sudo apt update
sudo apt -y install erlang
```

To start  Erlang shell, run the command:
```
erl
```

```