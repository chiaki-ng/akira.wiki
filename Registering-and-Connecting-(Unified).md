**Since psn.flipscreen.games api is no longer working, and users kept asking and complaining that entering your account ID doesn't work, I have unified everything around the companion app instead.**

# 1. Set up your PS5/4 accordingly

https://streetpea.github.io/chiaki-ng/setup/configuration/#registering-your-playstation

Please read this carefully and set ensure that the base settings on the PS5/4 are set

# 2. Ensure that you're logged in to PSN

Please ensure that you're already logged in to PSN before doing anything on your web browser.

# 3. Setup the companion app.

For this bit, you will need the **companion app** that comes with the release of akira. This app will run on a computer **on the same network as your switch**. **If you encounter an issue with connecting to the companion app, it is likely an issue with network connectivity between the switch and the computer. Please make sure your companion server is reachable via curl**

To run the companion app in macOS/linux, download it, then `chmod +x` it, and then `./akira-companion-linux-amd64` (or whatever the companion app's name is).

If you're on macOS, please note that macOS blocks unknown publishers by default and you'll need to enable it in your System Settings.
![macOS](https://github.com/user-attachments/assets/7a9df9ff-580d-45f2-b72c-e51ab3e58863)


![companion](https://github.com/user-attachments/assets/5c629d22-067b-43fb-83f5-a4b44d66ad5c)

Run the companion app and generate a device id, then press n

# 4. Fetching the npsso tokens

![npsso](https://github.com/user-attachments/assets/ce55003d-9f46-4486-856f-ad58f3b8a778)

Go to the URL provided in the companion app **after you have logged in**.

![json](https://github.com/user-attachments/assets/6af3342b-43b0-4b1d-b945-058427940cf3)

Copy the value under npsso key (the value blocked out in red) without the `"` values.

![json2](https://github.com/user-attachments/assets/6344a057-1997-4c81-be0c-7c29e667d0e7)

Paste it in and press enter. it should authenticate
![auth](https://github.com/user-attachments/assets/2e50d522-b806-40dc-9c3f-10f06cf75547)

Press n to go to the next step.

# 5. Start the HTTP Server.

<img width="778" height="475" alt="Screenshot 2026-07-25 at 11 20 42" src="https://github.com/user-attachments/assets/c6d9b85d-cb52-405e-bfb8-a4a8a1d13dfc" />

You should be brought to the "server" screen. Press s to start. This will start a HTTP Server that our switch can query to fetch data from.

<img width="704" height="392" alt="Screenshot 2026-07-25 at 11 14 59" src="https://github.com/user-attachments/assets/b2143d69-0c2c-46ce-86e8-46d883c7d8f8" />

# 6. Fetch the token from akira
Now, go over to akira.
![settings](https://github.com/user-attachments/assets/f397d56e-7052-4b8f-940e-0b07c2b2f139)

Enter the IP address for your pc which is running the companion app. As I have a few network interfaces on my examples, I know the one that I need is 192.168.20.123. yours may vary depending on your local setup (wifi, lan card, docker etc).

Press the Fetch button. This will connect to the companion app and fetch from the http server we are running

![fetch](https://github.com/user-attachments/assets/9d558983-edfa-4882-ac38-6514fc552540)

You should now see this:

![tok](https://github.com/user-attachments/assets/b8f6d9d0-d519-4730-b15a-d5b9e07bc399)

# 7. Adding your first host (local)

Autodiscovery **only works on the same subnet**. As my PS5 is in a different subnet entirely, I just use manual here:

![manual](https://github.com/user-attachments/assets/a69b8e05-b85d-4463-ab52-fd57fef91899)

![register](https://github.com/user-attachments/assets/ff03c0e3-5c72-400b-97ae-1ecd961c373f)

Hit register, and then enter the 8 digit pin from Pair with remote play

![register](https://github.com/user-attachments/assets/a9fa0f8d-1c14-46d8-ad42-1a2d0370e6c8)

# 8. Adding a host (remote)

Caveat: I wrote this for fun but I dont really use this feature. **UDP holepunching is tricky and it may or may not work**. 

Since most people cant be bothered to read, I'm going to put this in red: 

<code style="color : name_color">Please read the below very carefully</code>
The same [prereqs](https://streetpea.github.io/chiaki-ng/setup/remoteconnection/) apply.

* Console must be updated to the latest firmware
* **Console must be registered locally prior to using remote connection via PSN**. This is required for the registration key
* Remote Connection via PSN for PS4 only works with the main registered console for your PSN account (Note: this is a limitation imposed by Sony not a limitation specific to chiaki-ng)

After that, its very simple:

Hit the Find Remote button

![register](https://github.com/user-attachments/assets/366ab74c-a646-439e-a308-4479dee0a76e)

Link it to a local console.

![register](https://github.com/user-attachments/assets/52c88649-b54e-4c88-9d46-e13daeeb7888)


# FAQ

## But why are you doing this? whats wrong with the lookup button?

There exists no native unauthenticated API for fetching an account ID. all APIs have a throwaway sony account using npsso under the hood to do the lookup.

The publicly avaliable ones went down and I have no interest in selfhosting my own API. The easiest mechanism is to streamline this, which is needed for remote play as well, and then fetch everything that is needed at one shot.

## Are you sending my tokens anywhere?

No, everything is kept local on your pc/switch.

## hello, i am having an issue where i cant get credentials to be fetched. I keep getting could not resolve host name errors. The server is running, my ps5 is on, and the ip and ports are correct.

The PS5 has nothing to do with this flow at this point.

The steps in this flow are:

- Step 1: Login to web and grab the tokens
- Step 2: Expose them in a http server on your local network so that the switch can connect to it
- Step 3: Connect to the http server with your switch and pull the tokens to be stored locally on the switch.

If you are unable to do Step 3, this means that the issue is connecting to your PC to fetch the credentials. Please ensure the bare minimum, such as:

- you have entered the right ip and port that is shown in the companion app
- you have the right date/time set on your switch.
- you are actually able to connect to the http server using curl from another device and pull the json at /tokens.

## This app sucks! I hate _bla bla_ and I think using _bla bla_ is better! _insert angry reddit user noises_

I used to maintain chiaki-ng's switch port in-tree, and kkwong used to maintain his own fork of chiaki with rumble/hwdec.

The reason why both ports stopped being updated was because it got very tiring to deal with users like this.

Use whatever the fuck you want, and if you don't enjoy the improvements that have been made to the video rendering loop, input latency, wireguard, and external network connectivity, then.... just don't use it.

## Do you take donations?

**We do not take donations. This is a project done to fufill our own needs.**

The following is a list of projects that I personally would donate to

- [Streetpea](https://github.com/streetpea/chiaki-ng) for his work on chiaki-ng (Buy him a coffee)
- [devkitPro](https://www.patreon.com/devkitPro) for their work on maintaining toolchains for homebrew platforms.
- [KDE](https://kde.org/donate/) for their work on a free DE that I use on a regular basis
- Any Linux distribution in need of donation, since working on linux infrastructure has put food on our tables and afforded us the time to do this.
- [Make-A-Wish](https://www.make-a-wish.org.uk/) to try and help put a smile on somebody else's face.
- [Soup Kitchen London](https://soupkitchenlondon.org/) to help to feed the homeless.

