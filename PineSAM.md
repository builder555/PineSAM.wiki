PineSAM is a Bluetooth BLE app to control the Pinecil V2 through a browser.

## I. PineSAM USAGE

1. Click on PineSAM logo to reveal the unique BLE name of your Pinecil.
1. Notice will appear under the PineSAM logo if a new PineSAM release is available for download.
1. Current PineSAM version number is next to the Github Cat in the top right of the screen.
1. Clicking on the waving cat links to the main Github PineSAM repo.
1. Show Hints: toggles on/off to display help messages from Pinecil and PineSAM.
1. Temperature automatically adjusts based on °C or °F setting.
1. Colors are designed to work in Light or Dark view mode on PC and Phone Browsers.
1. Thermostat icon changes into 100 different color hues as the live temperature changes.

### Save Changes to Flash
* In Work HUD view, leave _Save to Flash_ **OFF** (not needed and preserves flash cycles).
* Toggle this on ''only'' before changing settings on the Pinecil so they persist on reboot.

Steps to Change Settings:
 1. toggle on the _Save to Flash_ (grey is off)
 2. change all desired settings
 3. once complete, toggle it off.
 4. if using the Work HUD view, it is best to leave this _off_. The +/- buttons on PineSAM are pressed often while soldering and no reason to constantly flash to pinecil for each temperature change.

##  II. Work HUD View

<img src="https://user-images.githubusercontent.com/97197236/226766444-dbbdfd41-b10b-460f-afd5-f1fd2909022d.png" width="450" align="right" style="float:left">

1. This is a HUD window designed as an all-in-one single view that can be used during soldering.
1. Phone: designed to be completely viewable on vertical screen.
1. In this view one can control Set temperature with buttons +/- and view important stats, e.g., live temperature.
1. It is best to have the "save to flash" toggle **Off ** while using the Work HUD to save on pinecil flash cycles since one might be frequently changing the temperature with the +/- buttons on screen.
1. Power Bar: bottom bar shows the Input Voltage, the Current Watts pinecil is drawing, and the Peak Watts used during the session.

### Preset buttons 
 1. Allows quick change of user customizable temperatures (exclusive to PineSAM and not available on Pinecil iron directly).
 2. Preset buttons can be customized and saved instantly to desired temperature.
 3. Presets are saved to the html file where the python script is running and will persist if one uses the same PC again.

Steps:
 1. set the number desired with the [-][+] buttons.
 2. then long hold the Preset 1/2 you want to save to, click OK on the confirmation box.
 3. it will save what is currently shown in the Set °C at the top.
<br clear="both">

## III. Settings Categories

<img src="https://user-images.githubusercontent.com/97197236/226770828-7bbdb0ec-20ac-444d-be57-a5b27e3e075f.png"  width="500" align="right" style="float:left">

* For familiarity, Settings are grouped in a similar way as seen on Pinecil (and as organized in Ralim's IronOS firmware).
* Categories can be clicked to collapse and reduce screen clutter.
* Setting numbers can be changed two ways: moving the slider or simply typing on the box next to the slider.
* Drop-down menus are used for clarity of text choices.
* Toggle choices are used for all check box items ☑  seen on the pinecil (e.g. detailed idle).
<br clear="both" >

<details>
  <summary>
    
#### Full settings view

  </summary>

<img src="https://github.com/builder555/PineSAM/blob/master/images/full_settings.png" width="900"> 

</details>
<br clear="right"/>

### Debug Category
* Debug is a special category in Pinecil that is usually hidden and not used unless troubleshooting an issue.
* On Pinecil, the debug menu is accesed by Long hold [-] and then use the [+] to scroll through the values ([see here](https://ralim.github.io/IronOS/DebugMenu/)).
* PineSAM currently displays the raw values as sent by the Pinecil and does no change to the values; therefore, these may not match exactly what you see on the Pinecil Debug screen.
* Not all values are available yet, e.g., PD Debug values can only be seen on Pinecil.

### Terminal Script
* the python script that runs the backend server inside a terminal (e.g. powershell)
* It has useful information for devs and for troubleshooting.
* BLE MAC address of the pinecil is on line "Found pinecil at" C4:xx:xx:xx:xx:xx
