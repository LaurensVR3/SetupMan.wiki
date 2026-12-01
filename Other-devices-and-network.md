# Other devices and network

SetupMan runs on one PC, but you can open it on a phone, tablet or another PC on your home network. Typical use: the [Pit stop page on a tablet](Workflow-Pit-stop-advice-on-a-tablet).

## Network access

![Settings → Network](images/settings-network.jpg)

1. **Settings → Network → Network access**. SetupMan restarts.
2. The tab shows the address to open on the other device (for example `http://192.168.1.20:8765`) and a **6-digit PIN**.
3. Type the PIN once on each device; after that it has full use of SetupMan.
4. **Generate new PIN** locks out every device that used the old one.

**Require PIN** can be disabled on a network where you trust every device. Enabled is recommended. SetupMan uses plain HTTP: use network access at home, never on public Wi-Fi, and allow SetupMan through the Windows firewall for **private** networks only.

**Port number**: 8765 by default. Change it if another program uses the same number.

## setupman.lan instead of an IP address

With a reverse proxy such as **Nginx Proxy Manager** (NPM) on your network, every device can open SetupMan at `http://setupman.lan`. SetupMan does not need to run on the same computer as NPM.

1. **Give the PC a fixed address**: reserve its IP address in your router (DHCP reservation or static lease).
2. **Enable network access** in SetupMan. Note the address and port, for example 192.168.1.20 and 8765.
3. **Point the name at NPM**: `setupman.lan` must lead to the computer that runs NPM. Add a local DNS record in your router, Pi-hole (Local DNS → DNS Records) or AdGuard Home (Filters → DNS rewrites). Without a local DNS server, add `192.168.1.10 setupman.lan` (the NPM computer's address) to the hosts file of each device (`C:\Windows\System32\drivers\etc\hosts` on Windows). Avoid names ending in `.local`.
4. **Add a proxy host in NPM**: Hosts → Proxy Hosts → Add Proxy Host. Domain Names `setupman.lan`, Scheme `http`, Forward Hostname / IP the SetupMan PC's address (or `host.docker.internal` if NPM runs in Docker on the same PC), Forward Port SetupMan's port. Leave SSL at None.
5. **Enter the name in SetupMan**: Settings → Network → **Network name** `setupman.lan` → Save. SetupMan refuses names it does not know, which protects it against malicious web pages.
6. **Open `http://setupman.lan`** on any device and type the PIN once. Live pages such as Pit stop update through the proxy without further settings.

## If it does not work

| You see | Cause |
|---|---|
| "Use the IP address to open SetupMan from another computer" | The network name in SetupMan is empty or differs from the name in the address bar |
| "SetupMan only accepts connections from its own PC" | Network access is disabled |
| NPM shows *502 Bad Gateway* | NPM can't reach SetupMan: check the forward address and port, and allow SetupMan through Windows Firewall for private networks |
| Works on one device but not another (often a phone) | That device doesn't ask your DNS server. Let the router hand out your DNS server; on Android set Private DNS to Automatic; on iPhone turn off Limit IP Address Tracking and iCloud Private Relay. Then turn Wi-Fi off and on. |

## On the PC itself

The PC's own browser can be told apart from other devices: with a network name set, Settings → Network → **Recognise this browser on setupman.lan** marks it. Buttons that open a folder on the PC are then shown there, and hidden everywhere else.

On the PC that runs SetupMan, `http://setupman.localhost` always works, without a port number when port 80 is free.
