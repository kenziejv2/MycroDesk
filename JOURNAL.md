---
title: "MycroDesk"
github: "https://github.com/kenziejv2/MycroDesk"
description: "A custom macro pad featuring an ESP32-S3-WROOM-1 that acts like a native USB-HID controller. Includes a reversible 16-pin USB-C interface, AMS1117-3.3 power regulation, and modular peripheral support. I'm building this because it's pretty cool ngl. \n\nIt's also planned to have an OLED display for a built-in timer, paired with a rotary knob that lets you set the countdown and control your desktop's master volume (+media playback!)."
created_at: "2026-11-21"
total_time: "26h 18m"
---

# November 21, 2026: Completed the core schematics & power architechture
<!-- fabricate:entry 3589 -->

Today, I completed the core schematics on KiCad for my project. This is my first time doing like this, but **what I did was:**
1. Configured the core ESP32-S3-WROOM-1 module layout alongside with reset (EN) and boot (GPIO 0) control circuits.
2. Add the AMS1117-3.3 power regulation stage to reduce the 5V VBUS with appropriate input and output filtering capacitors.
3. Set up the USB-C data interface and ground net consolidation.

Also, I'm learning KiCad while progressing (with some help from my dad) :D

It did **good!** I even re-checked the hardware guidelines with my connections so that I won't get any bugs or errors that could've been fatal (I hope...).

![](https://fabricate.hackclub-assets.com/8fd4aa5decf63f19c30808b0d56719753581c491c171a2c89cbdd15b146644d1/image-png/Screenshot%202026-11-21%20231103.png)

**Total time spent: 3h 18m**

# November 22, 2026: Completed & verified the MycroDesk schematics
<!-- fabricate:entry 3676 -->

Today, I just found out about ERC and tested it. I got like **26 ERRORS** and **4 WARNINGS.** 
So, I took some time to fix it and also continuing my project.

**What I did was:**
1. Fix those bad errors and warnings. I placed No Connect Flags into each unused pins and Power Flag for power nets where input weren't actively "connected"
2. Added Rotary Encoder (EC11) and connected Phase A to GPIO17, B to GPIO18, and Common to GND. I also add No Connect Flags to each unused S1 and S2.
3. Added the 4-pin SSD1306 I2C OLED display connector (J2) and route each pins (1 -> GND, 2 -> 3.3V, 3 -> `I2C_SCL` -> GPIO1, 4 -> `I2C_SDA` -> GPIO2)

Then, I tested the ERC and **no signs of errors or warnings!** Now, I can declare that it did good this time :)

![](https://fabricate.hackclub-assets.com/4193a6ecfc791fd066d854d37089c6d63f25afa58fa589dd2ae21b6d3e1105f1/image-png/Screenshot%202026-11-22%20095400.png)

**Total time spent: 2h 30m**

# November 24, 2026: Tried to make a PCB
<!-- fabricate:entry 3834 -->

Soo... For the past few days, I've been working on my PCB. Here's a progress! 
I've learned how to design a custom PCB from tutorials and tried it myself. It's hard but worth it :D

Basically, I've learned about placing components and copper traces :)

Stay tuned for the next progress!

![](https://fabricate.hackclub-assets.com/e0e99643bc39d7d1144a0d7d079a7c0e3639d62e6a57c59cb17a61bcc49a8cdc/image-png/Screenshot%202026-11-24%20190948.png)
![](https://fabricate.hackclub-assets.com/1daf03292327b3db2fe25ac4e6afc2686e22f3c079a211c4414db509ebb16d02/image-png/Screenshot%202026-11-24%20191739.png)

**Total time spent: 2h 24m**

# November 25, 2026: Routed the 6 main keys
<!-- fabricate:entry 3890 -->

I did some trace jumping because of how dense the wires. Overall? It's awesome!
Sometimes, I ended up trying to re-design the routing lol :P

But, it's looking great! I know some of you maybe aren't satisfied about my wiring, I'll try to fix it!

![](https://fabricate.hackclub-assets.com/6fe66be5e8a85174e06b8b6156a09b37f389b21b76c7bf8b89fa3d700cf2e92a/image-png/Screenshot%202026-11-25%20201749.png)
![](https://fabricate.hackclub-assets.com/8bb18d3118e22bff7a682a980e95845064a69462ad8c823d43a408cb4499f025/image-png/Screenshot%202026-11-25%20201957.png)

**Total time spent: 1h 18m**

# November 26, 2026: Completed Routing the PCB
<!-- fabricate:entry 3947 -->

**FINALLY, I DID IT!**
I've routed my PCB :D

I've routed the Rotary Encoder and the evil switch >:)
Afterwards, I've used Copper Ground on both F.Cu and B.Cu layers and did some via stitching to keep it stable! I got 0 errors and warnings when I did DRC! 

This is fun ngl :))

![](https://fabricate.hackclub-assets.com/1bd2cdc24819c25dc8b154d17251fbb0a97bbcb1a48c4d0614ab2532936ae0ce/image-png/Screenshot%202026-11-26%20180557.png)
![](https://fabricate.hackclub-assets.com/d2bd13f953585fdc9d0f524a3d7e6709c5a9e461afc3ea08c40d00a170b916ef/image-png/Screenshot%202026-11-26%20180643.png)
![](https://fabricate.hackclub-assets.com/d51918e441833ded1c130398d28b9c650547e1287aab7b01f9d2037652477625/image-jpeg/WhatsApp%20Image%202026-11-26%20at%2018.08.11.jpeg)
![](https://fabricate.hackclub-assets.com/ec0139e94053e1920d42dc62220ad70438621268afb288310c034641c5ae613a/image-jpeg/WhatsApp%20Image%202026-11-26%20at%2018.09.14.jpeg)
![](https://fabricate.hackclub-assets.com/bd88cb8893e4a501908701add8fbcccfb8ee0cca87696d013c26f85d2ee829eb/image-jpeg/WhatsApp%20Image%202026-11-26%20at%2018.09.34.jpeg)

**Total time spent: 3h 12m**

# November 28, 2026: Designed a rough shape for the case in Onshape
<!-- fabricate:entry 4074 -->

I've designed a rough shape for the case today. I used my PCB 3D model for a reference so I could get the dimension right. 

**LENGTH: 150 mm**
**WIDTH: 88 mm**
**HEIGHT: 20 mm**

I'm using Onshape for making this, still learning though.

![](https://fabricate.hackclub-assets.com/3537868a06060e53dad255ff4937b84ff28e7d70bf6261333cb95926707a2433/image-png/Screenshot%202026-11-28%20064024.png)
![](https://fabricate.hackclub-assets.com/4a7e5c1915ebd4f56af9f52bb84e078c7e23fc3a246e5d6491262974631c7a9b/image-png/Screenshot%202026-11-28%20064053.png)
![](https://fabricate.hackclub-assets.com/48988f43075b1833d1a2b5d1efa8bb68fb21616f818632e9f9c2356d2eeeb123/image-png/Screenshot%202026-11-28%20064128.png)
![](https://fabricate.hackclub-assets.com/79811c1de776db65a6b5251d501b42e67ddb82d7e91f24821f60bac04ff3467d/image-png/Screenshot%202026-11-28%20064144.png)

**Total time spent: 1h 24m**

# November 29, 2026: Routed the switch to the microcontroller
<!-- fabricate:entry 4176 -->

I forgot to route the S1 at the Rotary Encoder to the microcontroller. 
NOW, I've routed it. Only took me like 45 minutes :P

I also need to update the schematics too lol, but it's easy

![](https://fabricate.hackclub-assets.com/9273bff24b4b787b80b4d7ca8dc88672a6c0e8b284f93faa5c7850a1e66fcc90/image-png/Screenshot%202026-11-29%20145222.png)
![](https://fabricate.hackclub-assets.com/8d0769048da679d313843d8b9fd513e9e55d240fb66992149235b253563684e4/image-png/Screenshot%202026-11-29%20145231.png)
![](https://fabricate.hackclub-assets.com/7aa1c66e076ab68c55784b6b9ad492fe1a53b763c14b9c89df6bb3e0a215e9f3/image-png/Screenshot%202026-11-29%20145240.png)
![](https://fabricate.hackclub-assets.com/cd9b09510590fdebcbcc31d99f7ceae2d3497af8a63785462ce7c3a2fce32113/image-png/Screenshot%202026-11-29%20145629.png)
![](https://fabricate.hackclub-assets.com/6561f276d139fc185d0c2185dcb984aaf129f9e31e4317a04f8fdf855e7dd409/image-png/Screenshot%202026-11-29%20145746.png)
![](https://fabricate.hackclub-assets.com/1cf6500c29323e60ad6e1db4ebcb29cac63276d0d250c078ccc7aa1313e607f7/image-png/Screenshot%202026-11-29%20145802.png)
![](https://fabricate.hackclub-assets.com/9478293d9eb1612311a4955520744bb877f0b1f2abf3f701a0316d0cad026918/image-png/Screenshot%202026-11-29%20145820.png)

**Total time spent: 42m**

# December 5, 2026: Updated the PCB and the case
<!-- fabricate:entry 4755 -->

Sorry for not journaling in a while, it was exam.

ANYWAYS, I realized that I can add 3D .STEP models for clear reference. So, I tried to do that and... I got upside-down OLED. I changed the rotation of the J2 connector and the wiring, so now it's not upside-down anymore!

I also learned how to make proper case, so I updated my previous rough case design (now has bottom case to cover the poking pins) :D

![](https://fabricate.hackclub-assets.com/3792afab06fddb8c00617d4aa7f5923256f6abdd1afcc9d7f60b6eb407e09ceb/image-png/Screenshot%202026-12-05%20183429.png)
![](https://fabricate.hackclub-assets.com/0fe6291c8bc25bd61951c3655b1cd5eab86ef43715393da8a0ce2d6e2540b64c/image-png/Screenshot%202026-12-05%20195828.png)
![](https://fabricate.hackclub-assets.com/8230217d1f81a63d09494e402da81af794ec45fd8492c81c18502857eb99e5f4/image-png/Screenshot%202026-12-05%20183908.png)
![](https://fabricate.hackclub-assets.com/58df2154ffbb85667fef5de7c9b1abf41894813b9ea2f24bd65aa57bc65360b2/image-png/Screenshot%202026-12-05%20195557.png)
![](https://fabricate.hackclub-assets.com/ddff35486d93bcc336d8bfc65715062681bd665eee78d1e923c240ae0cb8b548/image-png/Screenshot%202026-12-05%20200041.png)

**Total time spent: 3h 30m**

# December 6, 2026: Re-design the PCB for compactness
<!-- fabricate:entry 4917 -->

Looking at the PCB for a while, I think it needs a re-design. So, I took my sweet time to re-design and re-wiring the PCB to make it more compact. 

I also realized that I can add custom images, so I asked my friends and some agreed to add their own OC to my PCB lol :P

I also re-design the case to match the PCB now. :)

![](https://fabricate.hackclub-assets.com/9a567c503a92b4644206b0da4f32b02b670078b1d27d1e08a220b34a22b40c49/image-png/Screenshot%202026-12-06%20233937.png)
![](https://fabricate.hackclub-assets.com/64fbeb6ed47799059743e99ee26ecbde8a03d2c85abdba05a304ec79a9cfe42b/image-png/Screenshot%202026-12-06%20234006.png)
![](https://fabricate.hackclub-assets.com/8ea0d3edde58b5e96af9002ef87e6cbd2ebe0328bad2a4a5e72a88d8e6f4d1d1/image-png/Screenshot%202026-12-06%20234020.png)
![](https://fabricate.hackclub-assets.com/f722a9658d1d4354da63ef9e7b6b06266837adca558ada44b2bb7ad85cf03ba5/image-png/Screenshot%202026-12-06%20234050.png)
![](https://fabricate.hackclub-assets.com/5e3a59f8c60c5dabd1bcb26eb77c9d4062f91d6e4b52005bc3f2a2ee71503e56/image-png/Screenshot%202026-12-06%20234512.png)
![](https://fabricate.hackclub-assets.com/ae4d29017cf0442913185c4da550b13fdb146f4b7172710008a0794a652d91c8/image-png/Screenshot%202026-12-06%20234705.png)

**Total time spent: 6h 30m**

# December 7, 2026: Fixed the buttons placement
<!-- fabricate:entry 5037 -->

I just realized that each gap between 2 center of the switches are pretty small that two keycaps will collides. 

So, I made the PCB a little wider to fit the buttons and aiming atleast >18mm gap between two center of the switches :)

I also added a custom 3D model of a keycap just to make sure it fits perfectly. Sooo, I need to re-design the case again.

![](https://fabricate.hackclub-assets.com/c7ed8ca1054786303ef84885ee2cc68eda218a22e81606b1070bf323962c31ba/image-png/Screenshot%202026-12-07%20161638.png)
![](https://fabricate.hackclub-assets.com/ad826f19751371dda18a4c0c1bd2585cb34721156b56db4ffe47dc4da506fa54/image-png/Screenshot%202026-12-07%20161932.png)
![](https://fabricate.hackclub-assets.com/aacb8a8cd08c5900d7b17bc3e733fe3034bc6a1c4f1576d63de93bdbf592dda4/image-png/Screenshot%202026-12-07%20162046.png)

**Total time spent: 1h 30m**
