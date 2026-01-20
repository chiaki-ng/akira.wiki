**All features that were avaliable in chiaki-ng switch should be avaliable, like haptics, hwdecoding, login pin, bla bla** plus...

- **Basic support for remote play**. I didnt test this that much because I dont use it that much
- Select bitrate.
- Deprecate the original borealis version that was used and use xfangfang's fork of [borealis](https://github.com/xfangfang/borealis) with the [yoga](https://github.com/facebook/yoga) rendering engine
- Used [deko3d](https://github.com/devkitPro/deko3d) for rendering rather than openGL. 
- Added gyro reset event (and handled it).
- allow users to select which (left/right) would be used for gyro, default left
- No longer need to compile switch-dav1d and switch-ffmpeg with hwaccel support as these have been brought into devkitpro
- Just used the devkitpro builder docker image 
- Removed mbedTLS entirely and replace with libnx/software crypto built on hardware-accelerated crypto/micro-ecc depending on what algorithm is needed. [forked chiaki-ng:](https://github.com/xlanor/chiaki-ng/blob/5907140e730ff975a01aa8a6eca51ac5c6ca9f41/lib/src/crypto/libnx/README.md). 
- Use libNX starting from 4.1.0 and used a [custom](https://github.com/xlanor/curl) version of cURL 8.18.0 with the libNX vTLS backend. 
- Rather than going to the HID directly, use the built in rumble methods exposed in borealis. 
- Stream debug menu to show some stats (hold down - for 3 seconds). Dont recommend you show stats all the time because I hacked it in.
- Stream menu also allows you to do a clean disconnect without having to exit the entire app, and also disconnect by putting it to sleep and returning to the akira menu to play another console. Im not sure why you would want to do this, but you have a choice now
- The default behaviour when you exit the homebrew app now **will put your console immediately to sleep**
- Ability to swap A and B buttons because Sony has to be special.
- userland wireguard support
- default request for new I-frame on frame corruption




**DO NOT LEAVE THE STATS MENU OPEN AS IT WILL DEGRADE PERFORMANCE AND ITS ONLY MEANT TO BE USED IN DEVELOPMENT/DEBUG**