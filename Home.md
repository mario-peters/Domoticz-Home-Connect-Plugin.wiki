Welcome to the Domoticz Home Connect Plugin wiki!

# Description
This plugin makes it possible to monitor Home Connect devices in Domoticz.

# Features
Currently the following Home Connect scopes ([API Home Connect](https://developer.home-connect.com/docs/authorization/scope)) are supported
* Dishwasher-Monitor
* Washer-Monitor

# Configuration
* Username. This is the username which you use in the Home Connect app
* Password. This is the password which you use in the Home Connect app
* Port. This is the port on which the httplistener will listen for commands from the homeconnectSSE.sh script
* Scope. This is the scope of the devices according to the Home Connect API (see Features for supported scopes)

# Installation
## Default installation
* Clone this Github project directly in the plugin directory of Domoticz. Make sure the rights of the files are correct for the Domotica-user.
* (Re)Start Domoticz.
* Install the plugin in Domoticz and make sure that the firewall of the underlying OS allows the configured port.
* Go to the "Plugin" directory in Domoticz and open the "Domoticz-Home-Connect-Plugin" directory.
* make a copy of the homeconnectSSE.sh file and name it after your device (for example homeconnectSSE_Dishwasher.sh).
* edit this new file and change the <...> in the following lines:
* * yg 
> DEVICE_NAME=<Dishwasher or Washer\>
> DOMOTICZ_IP= <IP address of Domoticz\>
> DOMOTICZ_PORT= <port of hardware config in Domoticz\>
> DAEMON_LOG= <log location\>$DAEMON_NAME.log
> DAEMON_USER= <username\>
* For every Domoticz device run the new file as a service (you also make a cronjob for it). In the Domoticz log you will see the service connecting to the plugin for the authorization to Home-Connect. When you start the device you will see logging the "DAEMON_LOG"-logfile and als status information in the Domoticz log and in the Utility tab in Domoticz.