## Prerequisite's 

- Download the latest Raspberry Pi Imager [https://www.raspberrypi.com/software/](https://www.raspberrypi.com/software/)
- Download the latest Berryaudio SD card image from the **Downloads** section on [https://github.com/berry-audio/berryaudio](https://github.com/berry-audio/berryaudio)
- Micro SD card reader
- A keyboard and an HDMI screen to connect your Pi _(So you can see it booting up)_

## Getting the SD Card ready
- Run Raspberry Pi Imager select your **Device**
- From the OS section scroll to the bottom and select **Custom Image**
- Browse and Select the Berryaudio SD card image you downloaded
- Select your storage as the SD card that you need to write the custom image to.
- Click on **Write** from the Writing section
_- Have a coffee and wait for berryaudio to be written to SD Card :)_

## Booting the OS
- Remove the SD Card and insert it into your Raspberry Pi
- Your Pi will now boot up resize paritions load drivers, once done you will reach a prompt
- Enter Username: **pi** and Password: **raspberry** _(optional)_


## Configuring Wifi 
_Incase your Pi is not connected using an ethernet port_
- Type the command `sudo raspi-config`
- Select **1.System Options** and then **Wireless LAN**
- Enter your Wifi Name & Password
- Once done use your tab keys to go **Back** and then **Finish**

## Welcome to Berryaudio
- If everything went well you should now be able to access berryaudio from your browser.
- Berryaudio [http://berryaudio.local:8080](http://berryaudio.local:8080)
- Camilla DSP [http://berryaudio.local:8081](http://berryaudio.local:8081)
- _Replace berryaudio.local with your raspberry pi ip address incase you have trouble reaching the above links_


