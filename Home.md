Welcome to the Smart-Home-Automation-Plug- wiki!

Smart plug is desinged to control only one appliances via Blynk Application, Google Assistant(integrated via IFTTT) & Amazon Alexa(integrated via IFTTT).

_**BLYNL APPLICATION SET-UP:-**_

Step 1. Download & Install "Blynk" Application from Play Store.
Step 2. Register by the email i'd.
step 3. Login & Create a Project.
Step 4. Chechk registered email for authentication token.

**Hardware Components:-**
1. NodeMCU ESP8266 12E
2. Rectifier(to give the power to nodemcu)
3. 1 channel Relay Module

**Connection:-**

Nodemcu VCC PIN connect with relay VCC PIN, 
NodeMCU GND PIN connect with relay GND PIN,
NodeMCU D0(Digital PIN) connect with Relay IN1 PIN,

**GIVE THE POWER FROM THE RECTIFIER TO THE NODEMCU:-**

connect rectifier +5V DC(VCC) with the nodemcu Vin PIN 
connect rectifier GND(-5V) with the Nodemcu PIN

**GOOGLE ASSISTANT CONFIGURATION & AMAZON ALEXA Integration:-**

**  this integration done by the IFTTT.**
Step 1:- create a account in IFTTT using email.
step 2:- Create your own Applet
step 3:- Search Google Assistant and webhook and integrate it via HTTP API
step 4:- search Amazon Alexa and Webhook and integrate it via HTTP API

HTTP API:- http://188.166.206.43/auth token/update/D16



