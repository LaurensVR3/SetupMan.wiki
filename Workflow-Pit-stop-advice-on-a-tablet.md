# Workflow: pit stop advice on a tablet

Keep the Pit stop page on a phone or tablet next to your wheel, so you never leave the sim to check fuel.

## 1. Enable network access

On the PC that runs SetupMan: **Settings → Network → Network access**. SetupMan restarts and the tab shows the address to open on the other device (for example `http://192.168.1.20:8765`) and a 6-digit **PIN**. If Windows asks whether SetupMan may use the network, allow it for private networks.

![Settings → Network](images/settings-network.jpg)

## 2. Open it on the tablet

Type the address in the tablet's browser and enter the PIN once. After that the tablet has full use of SetupMan. Tip: add it to the home screen.

## 3. During the race

Open **Pit stop** in the top bar. The page updates by itself and fits one screen: fuel to add and pressures per tyre, green when the pit menu matches.

## Without typing an IP address

With a reverse proxy such as Nginx Proxy Manager on your network, every device can use `http://setupman.lan`. See [Other devices and network](Other-devices-and-network).

## Not working?

See [Other devices and network: if it does not work](Other-devices-and-network#if-it-does-not-work).
