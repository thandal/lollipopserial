# lollipopserial

https://thandal.github.io/lollipopserial/

Record the Lollipop in-mouth sender in the browser by reading the receiver's USB serial port
instead of its microphone, so the phone's or computer's audio system never touches the sound.
Each radio packet is decoded from IMA ADPCM to 16 kHz mono 16-bit WAV, exactly as the sender
sent it.

- Connects over USB on Android Chrome, or through the serial port on desktop Chrome.
- Fills packets lost on the radio with silence of the same length, so the timing stays right,
  and counts how many were lost.
- Shows the level, the packet rate, and the sender's battery, signal strength, uptime and
  temperature, and warns when audio stops or the sender restarts.
- Writes the audio to the browser's own storage every 5 seconds, so closing the page or a crash
  loses only the last few seconds. Recordings stay listed until deleted; Save downloads the WAV.
- Can keep the screen on while recording.

Everything runs in the browser; no audio leaves the device.
