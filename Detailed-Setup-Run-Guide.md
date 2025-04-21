Welcome! This guide assumes that you have your own [device emulation](https://www.waldo.com/blog/run-a-react-native-app) environment set up, and you want to test the project on your machine. You also need a version of the [Node Package Manager](https://nodejs.org/en/download).

# Project Installation / Set-up
In the directory of your choice:

`git clone https://github.com/abbi-gehl/MusiSyncCapstone.git`

`cd MusiSyncCapstone`

`npm install --save`

# Emulator Setup
## Android
Launch two android emulators of your choice. 

These will be refereed to as: `E-1` and `E-2`

In a `cmd` window:

`telnet localhost *The Port E-1 is running on*`

Then get your android emulator auth token, and execute:

`auth *your-token*`

From here:

`redir add tcp:4000:5000`


This will allow you to connect to E-1 from E-2 on the loop-back address on the port specified, being `10.0.2.2:4000`

# Testing

Launch the app on both emulators by running:

`npm run android`



