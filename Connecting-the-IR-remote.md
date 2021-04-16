# Connecting the IR Remove

![](https://user-images.githubusercontent.com/692308/115026056-52819480-9ec2-11eb-9605-79eb39246e28.jpg)

Here you see the IR receiver connected to the bread board.

![](https://user-images.githubusercontent.com/692308/115024929-06822000-9ec1-11eb-95e8-71681b5f7533.jpg)

The pins on the IR receiver are (from left to right)
```
  out (data) --> connected to 3.3V 
  gnd        --> connected to GND
  vcc        --> connected to pin GPIO15
```

## Configuration
Open the WLED web interface in your browser, the IP address is shown on the display

Configure the IR port (Config -> LED Preferences, and scroll down) to use pin 15.
![](https://user-images.githubusercontent.com/692308/115025479-b35c9d00-9ec1-11eb-95dc-09557607554b.png)

Next configure the Remote (Config -> Sync Interfaces) to use "21-key RGB"
![](https://user-images.githubusercontent.com/692308/115026058-531a2b00-9ec2-11eb-97fb-2a8fb019d5b8.png)