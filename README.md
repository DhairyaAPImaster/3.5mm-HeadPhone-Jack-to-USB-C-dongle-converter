# 3.5mm HeadPhone Jack to USB-C dongle converter
### by Dhairya

***ONSHAPE SOURCE LINK -> https://cad.onshape.com/documents/51630ec59c0c91bc1b9d82d7/w/685b80f3107df08ca2ec0068/e/1dd65a675d6d6809f76f06df?renderMode=0&uiState=6b29220195e37594955fb3a1***
***OSHWLAB LINK ->  https://oshwlab.com/dhairyak/project_eftmehtz***


## About the converter

**This is a small dongle that can be used to actually connect wired earphones to phones since a lot of the phones thesedays dont have a headphone jack port anymore, instead they only have a USB-C port :(**



## Features

- **Small pocket sized**
- **Digital to Analog Conversion** - It uses a PCM2704CDB DAC to convert digital audio from a phone's usb c port into left and right analog signals for wired earphones
- **Onboard ROM & Clock** - Includes an AT24C16 ROM and a 12 MHz crystal
- **Peak Audio Filtering** - 100 uF DC blocking (coupling) capacitors along with 22 nF capacitors and 16ohm resistors forming rc filtering branches


## PCB
### Schematic & Routing


<table>
  <tr align="center">
    <td><img src="https://github.com/user-attachments/assets/d663335e-6caa-44bf-a7f8-8e59393ed690" width="3000" alt="schematic1"></td>
  </tr>
  
<table>  
  </tr>
  
  <td align="center">
    <center><b> The DAC </b></center> 
    <img src="https://github.com/user-attachments/assets/b8a764cd-1b46-45f0-9f45-6e5b04adf8f5" width="500" alt="schematic1">
    <center><b> Front Layer Routing </b></center>  
    <img src="https://github.com/user-attachments/assets/09123d6c-14d0-4360-897a-f477f6b817ce" width="1000" alt="PCB front">  
  <td align="center">
     <center><b> The USB C </b></center> 
     <img src="https://github.com/user-attachments/assets/339699db-33c3-470a-a80d-51c3a16de433" width="500" alt="schematic1">
     <center><b> Back Layer Routing </b></center>  
     <img src="https://github.com/user-attachments/assets/cd10bb2a-77a1-4eda-99ec-02c2a3c42e2d" width="1000" alt="PCB back">
  
  </tr>
  <table align="center">
  <tr align="center">
  <td><img src="https://github.com/user-attachments/assets/f11969de-44eb-43c0-85a3-1e6a3e27bb96" width="400" alt="DAC Zoom"></td>
  </tr>
  </table>
</table>





## Renders and CAD

<table>
  </tr>
    <td><img src="https://github.com/user-attachments/assets/c2c0896d-cba1-479e-96f8-ea7f715ea80a" width="500" alt="Render25"></td>
    <td><img src="https://github.com/user-attachments/assets/8b636993-89ac-4e2a-9339-b8d7fc9a01f0" width="500" alt="Render24"></td>
    <td><img src="https://github.com/user-attachments/assets/1ea136b5-682d-4a01-a48c-f570a037f193" width="500" alt="Render26"></td>
  </tr>
  </tr>
    <td><img src="https://github.com/user-attachments/assets/b70cb9f3-8f1c-4b5e-a2e3-38acf0514a52" width="500" alt="Render23"></td>
    <td><img src="https://github.com/user-attachments/assets/b8d459e7-5cb9-43b1-9ebe-b23bf8c7e3ec" width="500" alt="Render22"></td>
    <td><img src="https://github.com/user-attachments/assets/41ad4101-b15a-416d-8587-ee8ad94f1f86" width="500" alt="Render17"></td>   
  </tr>
   
</table>



## How to replicate it (making it yourself) 

***Here are the steps to make this for yourself-***

- - ***ORDERING THE PCB***

- Step 1 - Basically Just Clone or downlaod this repo from github. U can do this by either going to the code button on this repo page and pressing download Zip or u can clone this Repo Or you can go to the Releases on this repo and download the Zip File there too (the fastest way to download is like just going to code and pressing download Zip Or by cloning the Repo.)

- Step 2 - Go to the `production` folder and find the 3d printing files and the PCB manufacturing files in the `3D printing` and `PCB` folders inside it respectively.

- Step 3 - Order the PCB and 3D print the case files yourself or get them 3d printed.



- **ASSEMBLING IT**

- Step 1 - WAIT WAIT WAIT for your parts to be delivered

- Step 2 - Once you have all the parts (PCB, CASE and the componets if u are hand soldering the components) place the PCB in the Case ***(u will need to first hand solder the components first if u are handsoldering it)***

- Step 3 - Put on the top cover of the case and glue it shut using super glue or CA glue or resin glue.

- Step 4 - Get a USB C male to male cable and then plug one side of the cable into the dongle and the other side into your phone.

- Step 5 - Then just plug in your wired earphones into the port and listen to music from your phone!!!



## Bill of Materials (BOM)

### Bill of Materials (BOM)

| Sl. No. | Component | Qty | Unit Price (USD) | Subtotal (USD) | Source |
|---:|---|---:|---:|---:|---|
| 1 | PCM2704CDB DAC | 1 | $10.99 | $10.99 | [DigiKey](https://www.digikey.com/en/products/detail/texas-instruments/PCM2704CDB/2799275) |
| 2 | AT24C16-HLF EEPROM Memory IC | 1 | $0.16 | $0.16 | [Robu.in](https://robu.in/product/at24c16-hlf-eeprom-memory-ic/) |
| 3 | 16-pin Female USB-C Connector | 1 | $0.34 | $0.34 | [Robu.in](https://robu.in/product/1-month-warranty-1043/) |
| 4 | PJ-306F Headphone Jack | 1 | $0.15 | $0.15 | [Robu.in](https://robu.in/product/audio-jack-pj306-3-5mm-female-connector/) |
| 5 | 12MHz Crystal | 1 | $0.14 | $0.14 | [Robu.in](https://robu.in/product/hc-49us-14-31818mhz-20pf-20ppm-2pin-dip-through-hole-crystal-pack-of-2/) |
| 6 | Passives (Resistors, Capacitors) | NA | NA | $2.34 | Robu.in |
| 7 | PCB | 5 | $2.00 | $2.00 | [JLCPCB](https://jlcpcb.com/) |
| | **TOTAL** | | | **$16.12** | |

**Shipping + Taxes ~ 10USD**


**Total BOM Cost: $26.12 USD**




## License 
This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.



## Credits 

***I used the following for making this project***

- ***EasyEDA*** - For PCB design
- ***FreeCAD*** - For designing the Case
- ***JLCPCB*** - Will be using to manufacture the PCB
- **[60-Agni keyboard](https://github.com/DhairyaAPImaster/60-Agni)** - Readme template
- **[INERTIA-102](https://github.com/Gusus169/INERTIA-102-The-Mechanical-Keyboard)** - Image formating
