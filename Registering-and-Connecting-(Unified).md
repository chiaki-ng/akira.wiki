Since psn.flipscreen.games api is no longer working, and users kept asking and complaining that entering your account ID doesn't work

The PSN login page on switch's browser is very flaky. Hence, I have unified both flows into a singular interface. You will **need** to use the companion app. 

# Ensure that you're logged in to PSN

Please ensure that you're already logged in to PSN before doing anything on your web browser.

# Setup the companion app.

For this bit, you will need the **companion app** that comes with the release of akira. This app will run on a computer **on the same network as your switch**. **If you encounter an issue with connecting to the companion app, it is likely an issue with network connectivity between the switch and the computer. Please make sure your companion server is reachable via curl**

To run the companion app in macOS/linux, download it, then `chmod +x` it, and then `./akira-companion-linux-amd64` (or whatever the companion app's name is).

<img width="600" height="320" alt="step_1" src="https://github.com/user-attachments/assets/5c629d22-067b-43fb-83f5-a4b44d66ad5c" />

Run the companion app and generate a device id, then press n

# Fetching the npsso tokens

Go to the URL provided in the companion app.

<img width="500" height="150" alt="Screenshot 2026-07-25 at 10 49 20" src="https://github.com/user-attachments/assets/6af3342b-43b0-4b1d-b945-058427940cf3" />

Copy the value under npsso key (the value blocked out in red) without the `"` values.

# FAQ

## But why are you doing this? whats wrong with the lookup button?

There exists no native API for fetching an account ID. all APIs have a throwaway sony account using npsso under the hood to do the lookup.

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


