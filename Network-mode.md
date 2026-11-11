# Network mode

Normally only the computer running ComicK Tools can open it. **Network mode** lets your phone, tablet or another computer on the **same Wi-Fi or network** open it too.

![ComicK Tools on a phone](images/phone.jpg)

> [!CAUTION]
> **There's no login.** While network mode is on, anyone on the same network can open ComicK Tools, see your account and runs, change your settings and **run the tools with your cookie, including the Mass Deleter.** Only turn it on at home or on another network where you trust everyone. Never on public Wi-Fi.

## Turn it on

1. Open **Settings** and find **Network access**.
2. Switch on **Let other devices on this network open it**.
3. Click **Save**.
4. Click **Restart now** when it appears. The page reloads by itself when it's back.

The section then shows the address to use, like **192.168.1.20:4321**.

## Open it on your phone

1. Connect the phone to the **same Wi-Fi** as the computer.
2. In the phone's browser, type the address from Settings, like `http://192.168.1.20:4321`.

The computer has to stay on, with the ComicK Tools window open.

The window on the computer also prints the address when it starts:

```
comick-tools UI on http://localhost:4321
Network mode is on: anyone on your network can open it and run the tools with your ComicK cookie.
  - Network:       http://192.168.1.20:4321
```

## Turn it off

Switch it off in Settings and click **Save**. Other devices are refused straight away. Click **Restart now** to stop it listening on the network at all.

## It doesn't open on my phone

- **Same network?** Phones on mobile data, or on a guest Wi-Fi, can't reach it.
- **Restarted?** Turning it on needs the restart. Settings shows **Restart now** until it's done.
- **Firewall.** On Windows, the first time, a window may ask whether Node.js can use private networks. Allow it. If you said no earlier, allow "Node.js" in Windows Defender Firewall for private networks.
- **Address changed?** Your computer's address can change after a restart of the router. Check Settings for the current one.
- **Started with `npm run dev`?** That's the developer version. Use the normal starter.
