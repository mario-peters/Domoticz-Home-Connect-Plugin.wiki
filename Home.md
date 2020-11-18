Welcome to the Domoticz Home Connect Plugin wiki!

# Description
This plugin makes it possible to monitor Home Connect devices in Domoticz.

# Features
Currently the following Home Connect scopes ([API Home Connect](https://developer.home-connect.com/docs/authorization/scope)) are supported
* Dishwasher (scope: "IdentifyAppliance Monitor Settings")
* Washer (scope: "IdentifyAppliance Monitor Settings")
* Oven (scope: "IdentifyAppliance Monitor Settings")
* Dryer (scope: "IdentifyAppliance Monitor Settings")
* Hood (scope: "IdentifyAppliance Monitor Settings")

# Configuration
* Username. This is the username which you use in the Home Connect app
* Password. This is the password which you use in the Home Connect app
* Port. This is the port on which the httplistener will listen for commands from the homeconnectSSE.sh script
* Scope. This is the scope of the devices according to the Home Connect API (see Features for supported scopes)
* Custom icons. Option for choosing custom icons. Default is False.
* Client ID. Client ID of the on the Home Connect developer website registered application.
* Device E-number. Unique E-number of Siemens/Bosch device.

# Installation
## Default installation
* Create a Developer account on https://developer.home-connect.com
* Register an application with the following parameters:
** OAuth Flow = "Device Flow"
** Home Connect User Account for Testing = e-mailaddress which is also used in the mobile Home Connect app
** One Time Token = don't click this checkbox
** Client Secret Always Required = No
* Clone this Github project directly in the plugin directory of Domoticz. Make sure the rights of the files are correct for the Domotica-user.
* (Re)Start Domoticz.
* Install the plugin in Domoticz and make sure that the firewall of the underlying OS allows the configured port. Configure the Client ID which you created during the registration of the application in your developer Home Connect account. You can find the E-number on the physical Siemens device. The E-number is optional in v.3.1.1. for migrating from v.3.1.0. It will be required in newer versions.
* Go to the "Plugin" directory in Domoticz and open the "Domoticz-Home-Connect-Plugin" directory.
* make a copy of the homeconnectSSE.sh file and name it after your device (for example homeconnectSSE_Dishwasher.sh).
* edit this new file and change the <...> in the following lines:
  * PYTHON
  * DIR
  * DEVICE_NAME
  * DOMOTICZ_IP
  * DOMOTICZ_PORT
  * DAEMON_LOG
  * DAEMON_USER
* For every Domoticz device run the new file as a service (you also make a cronjob for it). In the Domoticz log you will see the service connecting to the plugin for the authorization to Home-Connect. When you start the device you will see logging the "DAEMON_LOG"-logfile and als status information in the Domoticz log and in the Utility tab in Domoticz.