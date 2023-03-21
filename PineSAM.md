PineSAM is a BLE app to control the Pinecil V2 through a browser.

## I. PineSAM USAGE

1. Click on PineSAM logo to reveal the unique BLE name of your Pinecil.
1. Current PineSAM version number is next to the Github Cat in the top corner of the screen.
1. Clicking on the waving cat links to the main Github PineSAM webpage.
1. Show Hints: toggles on/off to display help hints from Pinecil and PineSAM messages
1. Temperature automatically adjusts based on °C or °F setting.
1. Colors will work in Light or Dark view.

### Save Changes to Flash
* In Work HUD view, leave _Save to Flash_ **OFF** (not needed and preserves flash cycles).
* Toggle this On ''only'' before changing settings on the Pinecil so they persist on reboot.

* Steps to Change Settings:
 1. toggle on the _Save to Flash_ (grey is off)
 2. change all desired settings
 3. once complete, toggle it off.
 4. if using the work hud view, it is best to leave this _off_. One changes the +/- buttons often while soldering and no reason to constantly flash to pinecil for each temperature change.

##  II. Work HUD View

<img src="https://user-images.githubusercontent.com/97197236/225712539-b70a76fe-f50d-4c1b-ae3f-2fc755d374b7.png" width="450"  align="right" style="float:left">

1. This is a HUD window designed as an all-in-one single view that can be used during soldering.
2. Phone: designed to be completely viewable on vertical screen.
3. In this view one can control Set temperature with buttons +/- and view important stats, e.g., live temperature.
4. It is best to have the "save to flash" toggle **Off ** while using the Work HUD to save on pinecil flash cycles since one might be frequently changing the temperature with the +/- buttons on screen.
5. Power Bar: bottom bar shows the Input Voltage, the Current Watts pinecil is drawing, and the Peak Watts used during the session.

### Preset buttons 
 1. Exclusive feature of PineSAM that allows quick change of user defined, commonly used temperatures
 2. two presets below the live temperature can be customized and saved on the fly (a feature not available inside Pinecil).
 3. Set the temperature desired with the [-][+] buttons
 4. then long hold the Preset you want to save to, when the confirmation box opens, click ok, it will save what was last in the Set °C.

## III. Settings Categories
* Main settings are grouped in the same way as on the Pinecil per Ralim's IronOS firmware.
* Categories can be collapsed to reduce screen clutter for less used options.
* Setting numbers can be changed by moving the slider or simply typing on the box next to the slider
* Text options are in drop-down menus
* Some items are a toggle, these are similar to the check box choices on the pinecil


