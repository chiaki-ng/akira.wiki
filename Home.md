Akira is a wrapper around [chiaki-ng](https://github.com/streetpea/chiaki-ng) to provide a GUI for using the chiaki-ng library to access the Playstation Remote Play protocol on the switch, enabling it to work as a Playstation client.

It uses a fork with some switch specific changes which I hope to upstream eventually, mainly around the cryptography section for PSN handshakes/connections. This fork is located [here](https://github.com/xlanor/chiaki-ng).

Other custom libraries include a [forked cURL](https://github.com/xlanor/curl) with websockets enabled and the libNX VTLS work done by [yellows8](https://github.com/devkitPro/curl/commits/libnx-backend/) to utilise libNX for cryptography purposes where possible.
