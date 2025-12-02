<img src="https://berryaudio.org/images/hardware/dac/pcm5122-audio-board-a-1.jpg" width="400" />

[More Information](https://www.waveshare.com/pcm5122-audio-board-a.htm)

- The drivers for this board are automatically loaded.
- Hardware volume supported 

In order to use this as a playback device the following configuration is required.

### Berryaudio Setup
- [http://berryaudio.local:8080/settings/general](http://berryaudio.local:8080/settings/general)
- Mixer Device (Dropdown) select **hw:CARD=IQaudIODAC,DEV=0**

### Camilla DSP Config
- [http://berryaudio.local:8081/gui/index.html](http://berryaudio.local:8081/gui/index.html)
- Devices (Tab) -> Playback device -> device -> **hw:CARD=IQaudIODAC,DEV=0**
- Click on **Save to File** from the left hand side column
