# How to build a swancolorHD custom
  
Prerequisite :  
- Surface mounting of the swancolorHD_custom [main pcb](https://github.com/SourceK78/swancolorHD/tree/main/PCB_CSUTOM/main_pcb) has been completed.  
- Surface mounting of the swancolorHD_custom [pogo-pin pcb](https://github.com/SourceK78/swancolorHD/tree/main/PCB_CSUTOM/pogo-pin_pcb) has been completed.  

1. Gather the necessary parts.  
   Please refer to each board and shell page for the necessary parts.
   - [main pcb](https://github.com/SourceK78/swancolorHD/tree/main/PCB_CSUTOM/main_pcb)  
   - [pogo-pin pcb](https://github.com/SourceK78/swancolorHD/tree/main/PCB_CSUTOM/pogo-pin_pcb)
   - [shell](https://github.com/SourceK78/swancolorHD/tree/main/PCB_CSUTOM/stl)
![image](./assets/custom/00_swancolorHD_custom_parts.JPG)  
![image](./assets/custom/15_swancolorHD_custom_shell_parts.JPG)  

2. Solder the JST PH 2.0 connector to the main pcb.  
![image](./assets/custom/01_JST_PH_2.0%20connector.JPG)  

3. Solder the spdt slide switch to the main pcb.  
   Please perform this only when connecting swantroller with BLE.   
![image](./assets/custom/02_spdt_slide_switch.JPG)  

4. Split the header pin into 2 pins x 4 pcs and solder them.  
![image](./assets/custom/03_split_header_pins.JPG)  
![image](./assets/custom/04_header_pins.JPG)  

5. Splits a 40-pin header socket into 24-pin and 15-pin.  
   If you have a 24-pin and a 15-pin header socket, this step is not necessary.  
![image](./assets/custom/05_split_header_sockets-1.JPG)  
![image](./assets/custom/06_split_header_sockets-2.JPG)  
![image](./assets/custom/07_split_header_sockets-3.JPG)  

6. Remove one pin from the end of the 8-pin header socket to make it 7-pin.  
   If you have a 7-pin header socket, this step is not necessary.  
![image](./assets/custom/08_remove_header_socket_pin.JPG)  

7. Solder the header socket to the main pcb.  
![image](./assets/custom/09_header_sockets.JPG)  

8. Solder the PlayStation controller connector to the main pcb.  
   Although it is a little difficult to install, try to attach the connector as low as possible.  
![image](./assets/custom/10_ps_controller_connector-1.JPG)  
![image](./assets/custom/10_ps_controller_connector-2.JPG)  

9. Solder the JST PH 2.0 connector wire to the self-locking switch.  
![image](./assets/custom/11_main_power_switch.JPG)  

10. Solder the JST PH 2.0 connector wire to the battery contacts (TAKACHI:IT-4SP).  
    If battery contacts are difficult to obtain, you may need to solder wires directly to the battery contacts on the WonderSwan color board.  
![image](./assets/custom/12_ws_power_contacts-1.JPG)  
![image](./assets/custom/12_ws_power_contacts-2.JPG)  

11. Attach jumper pins to the 4 places header pins and work on the main pcb is complete.
![image](./assets/custom/13_complete_custom_pcb.JPG)  

12. Flash the bitstream to Tang nano 9k.  
    Please refer to [Wiki instructions](./02-Flash-Tang-nano-9k).  

13. Upload the sketch to Arduino nano.  
    Please refer to [Wiki instructions](./01-build-swancoloHD#2-upload-a-controller-sketch-to-arduino-nano).  
    However, the sketch to be upload is controller4ps.ino located in the "\swancolorHD-main\controller4ps" folder.  

14. Install Tang nano 9k and Arduino nano to the main pcb.  
    If you want to connect swantroller with BLE, also install ESP32-C3.  
![image](./assets/custom/14_install_devices.JPG)  

15. Attach the insert nut to the bottom shell using a soldering iron.  
    Be careful not to let the soldering iron touch the surrounding shell shape.  
![image](./assets/custom/16_bottom_shell_insert_nuts.JPG)  

16. Attach the insert nut to the top shell using a soldering iron.  
![image](./assets/custom/17_top_shell_insert_nuts.JPG)  

17. Attach the WonderSwan color power button to the top shell.  
    Please attach while referring to the image.  
![image](./assets/custom/18_ws_power_button-1.JPG)  
![image](./assets/custom/19_ws_power_button-2.JPG)  
![image](./assets/custom/20_ws_power_button-3.JPG)  

18. Attach the battery contacts to the top shell.  
    This is not necessary if you solder the power wire directly to the WonderSwan color board.  
![image](./assets/custom/21_set_ws_power_contacts-1.JPG)  
![image](./assets/custom/22_set_ws_power_contacts-2.JPG)  

19. Attach the main pcb to the bottom shell.  
    When the pcb is in the correct position, the protrusions on the shell will fit into the grooves in the controller connector.  
    If you are installing the ESP32-C3, attach the included antenna and place it in an appropriate location.  
![image](./assets/custom/23_set_custom_pcb-1.JPG)  
![image](./assets/custom/24_set_custom_pcb-2.JPG)  
![image](./assets/custom/29_set_custom_pcb-3.JPG)  

20. Attach the USB power connector to the bottom shell.  
    It's a little difficult to insert, but if you insert it diagonally from one side, you can install it successfully.  
    Once installed, insert the cable connector into "USB_PW (5V)".  
![image](./assets/custom/25_set_usb_power_connector.JPG)  

21. Attach the self-locking switch to the bottom shell.  
    Attaching rubber rings to the front and back of the shell will make it harder for the nut to loosen, but it is not necessary.  
    Once installed, insert the cable connector into "SWITCH".  
![image](./assets/custom/26_set_main_power_switch-1.JPG)  
![image](./assets/custom/27_set_main_power_switch-2.JPG)  

22. Work on the bottom shell is complete.  
![image](./assets/custom/28_complete_bottom_shell.JPG)  

23. Insert the FFC into the WonderSwan color board.  
    Insert the cable with the contacts facing upward.  
    Once inserted, fold the cable back in the opposite direction.  
![image](./assets/custom/30_set_ws_pcb_ffc-1.JPG)  
![image](./assets/custom/31_set_ws_pcb_ffc-2.JPG)  

24. Attach the WonderSwan color board to the top shell.  
    It can be installed by laying the board diagonally against the battery terminal and sliding it.  
    When the board is in the correct position, the cartridge slot will look like the image.  
![image](./assets/custom/32_set_ws_pcb-1.JPG)  
![image](./assets/custom/33_set_ws_pcb-2.JPG)  
![image](./assets/custom/34_set_ws_pcb-3.JPG)  

25. Insert the FFC into the pogo-pin pcb.  
![image](./assets/custom/35_set_pogopin_pcb_ffc.JPG)  

26. Attach the pogo-pin pcb to the top shell.  
    The position of the pogo-pin is critical, so please make sure that the pin in the visible position is in contact with the pad on the WonderSwan color board while adjusting.  
![image](./assets/custom/36_set_pogopin_pcb.JPG)  
![image](./assets/custom/36_pogopinn_board_adjust-1.png)  
![image](./assets/custom/36_pogopinn_board_adjust-2.png)  
![image](./assets/custom/36_pogopinn_board_adjust-3.png)  

27. Insert the FFC of the WonderSwan Color board into the LCD connector of the main pcb.  
![image](./assets/custom/37_connect_ffc-1.JPG)  

28. Insert the FFC of the pogo-pin pcb into the KEY+SOUND connector of the main pcb.  
![image](./assets/custom/38_connect_ffc-2.JPG)  

29. Connect the power cable connector of the WonderSwan Color board to WS_PW (1V5) on the main pcb.  
![image](./assets/custom/39_connect_ws_power_cable.JPG)  

30. Close the shell and screw it on.  
    When closing, be careful not to pinch the FFC or power cable.  
![image](./assets/custom/40_close_shell-1.JPG)  
![image](./assets/custom/41_close_shell-2.JPG)  

31. The swancolorHD custom is now complete!  
    Connect the USB Type-C cable, HDMI cable, and controller and enjoy the WonderSwan games!!  
![image](./assets/custom/42_complete_swancolorHD_consolizer.JPG)  