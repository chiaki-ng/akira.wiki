# This feature is experimental and still being tweaked before release, but I've started writing the docs for this first. I may not release this if I am unable to make it stable enough

Wireguard is a VPN solution. You can read about it [here](https://www.wireguard.com/).

Typically, Wireguard ships in-kernel and is fairly lightweight. This is the typical solution that will usually be shipped as the offering for built-in VPN servers on certain routers.

For Mikrotik, this particular offering is called ["back-to-home"](https://mikrotik.com/bth).

In Akira, as HorizonOS's Kernel does not include wireguard, we have to do this in userland. Thus, I have packaged a userland basic implementation of wireguard, with TCP and UDP relays done using [lwIP](https://www.nongnu.org/lwip/2_1_x/index.html) (no tap/tun network interfaces avaliable). Do note: you will have to stream at a significantly lower bitrate for a better experience.

With wireguard support and either a dynamic or static IP, you will not need to expose all the typical ports (9295-9297, 9302, 987) to the public internet, as long as your wireguard server is reachable, you should be able to connect to it.

To activate this feature, you will need to place your wireguard config file in `/switch/akira/wg0.conf`

Note that if you are behind Cgnat, it is highly unlikely that this solution will work.