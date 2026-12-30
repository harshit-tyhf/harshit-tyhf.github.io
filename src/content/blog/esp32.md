---
title: Bittersweet first experience with a microcontroller
date: 2026-12-20
tag: Electronics
excerpt: After a long wait, I got my hands on an ESP-32 Dev Board, but the experience was full of ups and downs
---
## My Introduction to them
During a networking event at our college, I was introduced to microcontrollers and how they're used to control various devices through mediums ranging from hard-wired circuits to Internet. 

From that point on, I wanted to try it myself practically. And now after months of waiting, I finally got some.

## What happened:

I got my father's old ESP-32 dev board on 18th Dec. I was very excited to try it out, so I immediately connected it to my laptop and was immediately disappointed. The Power LED on the board didn't turn on. After probably like an hour of 'troubleshooting' I realised I just needed to wiggle the micro-usb cable near the port on the board and the light decided to finally turn on.

<figure class="side">
  <img
    src="https://i.imgflip.com/8j6atd.jpg"
    alt="meme depicting me experience"
    loading="lazy"
  >
  <figcaption>
    Meme via
    <a href="https://imgflip.com/i/8j6atd">
      Imgflip
    </a>
  </figcaption>
</figure>

Then came the 2nd problem, I was constantly getting Brownout detections and my uploads were failing because connections weren't being established with the processor. Now this was the thing which took the most time to get past since I thought the board could be faulty since it's old and visibly worn (even the pins are bent) or the micro-USB cable I was using could be faulty since it's actually my game controller's charging cable. But turns out again after hours of 'troubleshooting' (on the next day) that all that was wrong was the port on my laptop which I was using to attach the cable. And using a different port was the fix. 

Then I got another error saying the device wasn't correctly entering download mode. This time after a single AI prompt I got the suggestion to hold the BOOT button on the board while trying to estabilish connection during the uploads and it worked. I was finally able to flash firmware on the board.

The first thing I did after that was to 
get the pinout diagram of the closest board I could find. 

<figure><img src="/files/post003/pinout.jpg" width="600" alt="Pinout diagram of the board"><figcaption>ESP32 DevKit V1 pinout diagram by Renzo Mischianti <a href="https://mischianti.org/doit-esp32-dev-kit-v1-high-resolution-pinout-and-specs/" target="_blank" rel="noopener noreferrer">source</a>. Licensed under CC BY-NC-ND. (I think it's the generic knockoff of the same.)</figcaption></figure>

Then I enabled OTA (Over-The-Air) Updates through another USB firmware update. It uses Wi-Fi connection to upload firmware instead of the (in my case) unreliable USB connection. 

First I tried ArduinoOTA with which I made the board connect to my laptop's hotspot and create a network port which I could access from the Arduino IDE and upload firmware. But that required some Windows Firewall perms so I thought I'd rather use the good old browser instead.

I took the example sketch <kbd>`OTAWebUpdater`</kbd> from Arduino IDE itself and customised it to make an access point which I can connect to through my laptop, access a webserver created by the board itself and upload the compiled binaries containing the firmware after going through an authentication system.

I tried it and uploaded another version of firmware (with just an extra line saying `Version 2!`):

<!-- <details>
<summary>Serial Monitor Output</summary> -->

```console collapse=15 title="Serial Monitor Output"
ets Jun  8 2016 00:22:57

rst:0x1 (POWERON_RESET),boot:0x13 (SPI_FAST_FLASH_BOOT)
configsip: 0, SPIWP:0xee
clk_drv:0x00,q_drv:0x00,d_drv:0x00,cs0_drv:0x00,hd_drv:0x00,wp_drv:0x00
mode:DIO, clock div:1
load:0x3fff0030,len:4876
ho 0 tail 12 room 4
load:0x40078000,len:16532
load:0x40080400,len:3500
entry 0x400805b4
AP: **********, PASS: **********
Web Server ready at http://esp32.local or http://192.168.4.1
Receiving Update: OTAWebUpdater.ino.bin, Size: 974848
ota: 7%
ota: 20%
ota: 34%
ota: 47%
ota: 60%
ota: 73%
ota: 85%
ota: 97%
Update Success: 974848 bytes
Rebooting...
ota: 100%
ets Jun  8 2016 00:22:57

rst:0xc (SW_CPU_RESET),boot:0x13 (SPI_FAST_FLASH_BOOT)
configsip: 0, SPIWP:0xee
clk_drv:0x00,q_drv:0x00,d_drv:0x00,cs0_drv:0x00,hd_drv:0x00,wp_drv:0x00
mode:DIO, clock div:1
load:0x3fff0030,len:4876
ho 0 tail 12 room 4
load:0x40078000,len:16532
load:0x40080400,len:3500
entry 0x400805b4
AP: **********, PASS: **********
Web Server ready at http://esp32.local or http://192.168.4.1
Version 2!
```

<!-- </details> -->

So it worked and thankfully I ended the day on a high note.

## What I'll do now

I'll try to dabble around with some LEDs, Resistors and understand how things work before moving on to projects and finally making something unique and useful. I'll try to write about it when I do, until then.

**Regards,**  
**Harshit Lakhotia**