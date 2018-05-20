##  Reference:

http://www.pi-in-the-sky.com/data/uploads/pits-manual.pdf
http://www.pi-in-the-sky.com/

Pi-In-The-Sky manual: pits-manual.pdf (http://www.pi-in-the-sky.com/data/uploads/pits-manual.pdf)

https://store.uputronics.com/index.php?route=product/product&product_id=96&search=pi+in+the+sky

 http://www.daveakerman.com/?p=1732

Components: raspberryPi 0, pi-in-the-sky board (HAB-PATSZERO4-KIT), pi-3 module B+ with LoRa board (HAB-LORA-4N)

connect raspberryPi-0 to monitor, log in into raspPi using
username: pi

password: raspberry

connect to screen before power
place GPS outside

Reconfigure the tracker service to change the name, then restart the tracker service:

sudo nano /boot/pisky.txt
The payload line is initially
payload=CHANGEME changed to FABHAB

Installed on the base laptop the software for the Radio Receiver (SDR): https://airspy.com/download/

Follow instructions here (https://ukhas.org.uk/guides:sdr_tracker) to make the SDR software recognise and install the SDR dongle.

Then folow instructions to find the signal and optimise the SDR#.

The problem is now install dl-fldigi which is a software that needs to be built and compiled using cygwin: https://ukhas.org.uk/projects:dl-fldigi. 

Make sure to run the fldigi in HAB mode (there are 2 executables in the installation folder).

Use this page to configure fldigi: http://www.pi-in-the-sky.com/index.php?id=decoding-with-dl-fldigi

Important
If you have a monitor connected to the Pi via HDMI, this will prevent APRS from working (it
redirects the sound output to HDMI instead of PWM). So, if the APRS signal is just a
carrier with no modulation, remove the HDMI cable and reboot. Or (we have yet to test
this) you can achieve the same by using raspi-config to direct audio to the audio jack
instead of HDMI.

Lora raspberryPi hostname has been renamed lorafabhab

## Capture the radio signals on your laptop

We used CubicSDR (https://cubicsdr.com/) for tuning the radio dongle NooElec R820T SDR
We used VB Audio Virtual Cable (https://www.vb-audio.com/Cable/) to pipe the audio captured with CubicSDR to the Default Playback device to FL-digi, for decoding the signal.
We used FL-digi (http://www.w1hkj.com/) in HAB mode as per the manual above.

So CubicSDR should be set on USB and USB settings> Audio Out should be set to Cable Input (VB-Audio Virtual Cable) so that the audio is piped through to fl-digi which must be configured in DL Client> Configure>Audio to capture from AVC.
It is important that in CubicSDR the tuning is done so that the 2 little peaks of the radio signals coming from the payload are both covered.
It could take some time to tune, but fl-digi will show nice waterfalls with some red areas, which are the areas with highest signal intensity.

## Why it took quite a few days to get this clear in our heads and make it work

We spent quite some time figuring out how to tune the signal in CubicSDR. The waterfalls are those tracks of signal that you see tracing down your screen.
Then we got really stuck because Audio Virtual Cable wasn't configured correctly. So, what happened is that we could see a signal waterfall in fl-digi but it wasn't coming from the AVC but from the microphone directly. Therefore the signal was disturbed and only incidentally we could see the callsign of our payload.

So, the settings that we did to make the Virtual Audio cable work was the following:
* install Virtual Audio Cable
* configure VAC as default playback in Sound>Playback Devices
* in Sound>Recording devices, right-click on VAC and select properties. Then under Listen, tick Listen to this device and click OK.

If you get stuck, check fl-digi that should show a signal waterfall even when the volume of the laptop soud is set to zero (so even when you don't physically hear any noise/whistling).

