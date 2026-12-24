# 🚌 Patras Bus (CLI)

This Python script uses the REST API provided by https://patra.citybus.gr/el/stops to estimate when buses will arrive at a particular stop in Patras, Greece. It was created for personal use between 2023 and 2025 to aid with my transportation as a student on Patras's 601 and 609 lines which go to the University and city center respectively. It acts as a replacement to the official bus stop site which was (and still is) extremely slow and hard to navigate, as it loads too many irrelevant lines at once. It's intended to be run on the go, on an Android phone, and specifically within the [Termux terminal emulator](https://termux.dev/en/).

> [!NOTE]
> This script was later upgraded into an [Android app](https://github.com/PKalozoumis/patras-bus-android) with some extra features and better user experience

# How it Works

Each request to the site's base URL returns the main webpage, with an embedded JS script that contains an authentication token:
```
const token = 'eyJhbGciO....';
```

This token acts as the value of the `Authorization` header that lets us access the endpoints we need. It remains valid for roughly 3 days before it needs to be renewed, so we cache it in `token.txt` until we realize the request throws an `invalid_token` error.

Once we obtain the token, we make a request to `https://rest.citybus.gr/api/v1/el/112/stops/live/{selected_stop}`, where `selected_stop` is the stop's ID, as it appears on the website. This returns the vehicles for all lines that will pass from this particular stop within the next 30 minutes. We keep only the ones from lines 601 and 609 and present them on the terminal, along with estimated arrival time:
```
ΠΑΝΕΠΙΣΤΗΜΙΟ
================================================================
> 601 - ΠΑΝΕΠΙΣΤΗΜΙΟ ΝΟΣΟΚΟΜΕΙΟ σε 04:00
> 601 - ΠΑΝΕΠΙΣΤΗΜΙΟ ΝΟΣΟΚΟΜΕΙΟ σε 09:42
> 601 - ΠΑΝΕΠΙΣΤΗΜΙΟ ΝΟΣΟΚΟΜΕΙΟ σε 17:46

ΚΕΝΤΡΟ
================================================================
> 609 - ΝΟΣΟΚΟΜΕΙΟ-ΠΑΝΕΠΙΣΤΗΜΙΟ-ΚΕΝΤΡΟ σε 02:40
> 609 - ΝΟΣΟΚΟΜΕΙΟ-ΠΑΝΕΠΙΣΤΗΜΙΟ-ΚΕΝΤΡΟ σε 08:56
```

# How to Use
First, find the stop ID from the website and put its value in `config.json`. For example the current value, `655`, points at this stop inside the campus:

<p align="center">
  <img src="README_ASSETS/Screenshot_1306.png" alt="Bus stop example" width="80%" />
</p>

Then, simply call the Python script with no arguments:
```shell
python bus.py
```

If you wish to use a different stop from the one in the config, provide the stop number as an argument:
```shell
python bus.py 678
```
