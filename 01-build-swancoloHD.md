# How to build a swancolorHD
  
Prerequisite : Surface mounting of the swancolorHD pcb has been completed.  
    
## 1. Download swancolorHD data from github
  
Access the URL below and select "Download ZIP" from the "Code" button on the top right.  
[https://github.com/zwenergy/swancolorHD](https://github.com/zwenergy/swancolorHD)  
or  
[https://github.com/SourceK78/swancolorHD](https://github.com/SourceK78/swancolorHD)  
Once the download is complete, unzip it to any location.  
  
![image](./assets/build_swancolohd-001.png)  

## 2. Upload a controller sketch to Arduino nano
  
Connect arduino nano to your PC and use [Arduino IDE](https://www.arduino.cc/en/software) to upload controller.ino in the folder "swancolorHD-main\controller" that you unzipped in step 1.  
Please search on Google to find out how to install and write Arduino IDE.  
To put it simply, open controller.ino from Arduino IDE's File → Open, select the following items from the Tools menu, and select Sketch → Upload to arduino nano.  
  
- Items to select from the tool menu
  - Board: Arduino Nano  
  - Processor: ATmega328P  
  - Serial port: Check from device manager ports (COM & LTP).  

![image](./assets/build_swancolohd-002.png)  
  
![image](./assets/build_swancolohd-003.png)  

## 3. Mount Tang Nano 9k and Arduino nano into swancolorHD pcb

It is recommended to solder the header socket to swancolorHD pcb so that it can be removed later.  
Also, if you use the case I designed, you will need to mout a socket.  

![image](./assets/build_swancolohd-004.png)  

## 4. Mount SNES controller connector
  
Mount the SNES controller connector into the swancolorHD pcb.  
If you already have a case, attach the pcb to the case, place the connector according to the case, and lightly solder one pin of the connector.  
After that, it is safe to remove the pcb from the case and do the remaining soldering.  

## 5. Flash the bitstream to "tang nano 9k"

Please refer to the URL below to flash the bitstream to "tang nano 9k".  
[https://github.com/SourceK78/swancolorHD/wiki/Flash-Tang-nano-9k](https://github.com/SourceK78/swancolorHD/wiki/Flash-Tang-nano-9k)  

## 6. Connect WonderSwanColor and swancolorHD with a flat cable

Connect the contacts of the flat cable on the WonderSwan color side facing upward, and on the swancolorHD side, connect the contacts downward.  
The flat cable is 24pin 0.5mm pitch A-Type with a length of 15cm.  

![image](./assets/build_swancolohd-005.png)  

## 7. Check HDMI output

Connect the Tang Nano 9k to the monitor displaying it with an HDMI cable, connect the USB cable to swancolorHD and supply power, install the battery of WonderSwanColor, and then short the power switch on the WonderSwanColor pcb.  
(Don't forget to insert some kind of software into the wonderswan color)  
If everything goes well so far, you should see the game screen displayed on your monitor.  
If it does not appear, bridge the area shown in [this post](https://twitter.com/zwenergy0/status/1702027654906425425) (red square near the HDMI connector of Tang Nano) with solder, etc. Please take a look.  
(You may also try shorting it with a flathead screwdriver before soldering.)  
If it still doesn't appear, go back to step 5 and try writing another bitstream file to see if it can be displayed.  
  
WonderSwanColor is turned on by shorting the top or bottom left and right pair of the four patterns on the power switch.  
Shorting it again will turn it off.  

![image](./assets/build_swancolohd-006.png)  

If you connect a SNES controller, you can also check portrait and landscape switching using the select button.  

## 8. Wire the signals of WonderSwanColor and swancolorHD pcb

This is the most difficult point.  
Access [this page](https://github.com/SourceK78/swancolorHD) and do your best to wire according to the contents described in the "PCB Wiring Diagram" section.  
 (You can also solder to the test points shown in [this image](https://github.com/SourceK78/swancolorHD/blob/main/assets/wiring2.png).)  
The pattern on the WonderSwanColor may peel off easily, so use thin and soft lead wires other than the battery part, and fix them with tape or resin to avoid unnecessary stress on the soldered parts of the lead wires. 
It is best to avoid applying excessive force.  
I put a universal board and an L-shaped header pin + socket in between so that it can be separated from swancolorHD.  
My finished state looks like this.  

![image](./assets/build_swancolohd-007.png)  

![image](./assets/build_swancolohd-008.png)  
Caution : These two images were created at different times and have different pin orders.  
 
## 9. Power on swancolorHD

Everything is ready.  
While I was excited, I connected the USB cable to swancolorHD and supplied power.  
If there are no problems, the screen should be displayed on the monitor and you should be able to hear sound.  
Now, enjoy the fun stationary WonderSwan Color Life with the SNES controller.  
  
I am using the "8bitdo Retro Receiver for SNES" to operate the PS5's Dual Sense.  
The USB cable for power supply is equipped with a switch to turn the power ON/OFF.  
In addition, a tact switch is soldered to the power switch terminal of the Wonder Swan Color shown in step 7, so that the Wonder Swan Color can be turned on and off after power is supplied.  
As a result, even in a wireless controller environment, you can safely replace software without calling up the WonderSwan Color option screen (by pressing the START button while turning on the power) or turning on/off the power supply USB cable.  

![image](./assets/build_swancolohd-009.png)  

Used tact switch 6X6X7.3mm  
https://ja.aliexpress.com/item/1005004754383183.html  

## 10. Others

[Here](https://github.com/SourceK78/swancolorHD/tree/main/stl) is the STL file of the case for swancolorHD.  
Although it can be created with a 3D printer, it has not been sufficiently verified, so please make careful adjustments before creating and assembling it.  