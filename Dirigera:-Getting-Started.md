# Install the package:
`pip install dirigera`

# Connecting to your hub:
## Find the hub's IP address
Log in to your router using http://192.168.178.1/, then search for devices in your network. Once you find the Dirigera hub, copy it's IP address.

Alternatively, if you have [NMap](https://nmap.org/) installed, do a quick scan using
`nmap -sN 192.168.178.0-200` and find the Device with MAC Address: `MAC Address: XX:XX:XX:XX:XX:XX (Ikea of Sweden AB)`.

[Fing](https://play.google.com/store/apps/details?id=com.overlook.android.fing) is a great network scanner for your phone.

## Generating a token:
Type `generate-token <HUB_IP_ADDRESS>` in your console.
Next, press the action button on your Dirigera, then hit enter. Copy the token from the console.

Finally, type in
```py
dirigera_hub = dirigera.Hub(
    token="<YOUR_TOKEN>", 
    ip_address="<HUB_IP_ADDRESS>"
)
```

You are now connected!

# Controlling your lights:
