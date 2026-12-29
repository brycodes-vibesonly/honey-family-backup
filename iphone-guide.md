# Save a document to Honey from your iPhone

Honey is the family file server. After the one-time setup, you can save a document over Wi-Fi or cellular from the app where you received it.

## One-time setup

1. Open the personal invitation your sister sent you. Accept it with your own Tailscale account. Each invitation is intended for one person.
2. Install Tailscale from the App Store, sign in with that same account, and approve the iPhone VPN configuration. Connect and look for **Honey** in the device list.
3. For automatic connections, tap your profile picture in Tailscale, open **VPN On Demand**, choose **Always** for Wi-Fi and cellular, and enable On Demand. If your phone already uses another automatic VPN, ask before switching its settings.
4. In Tailscale, open Honey’s details and copy its Tailscale IPv4 address. In **Files → Browse → … → Connect to Server**, type `smb://`, paste the address directly after the slashes, and tap **Connect**.
5. Select **Registered User**. Enter your own **Honey file-share username and password**, supplied privately by the family administrator. Open your personal share or **Shared-Documents**. Your personal share is writable by you and readable by the other family accounts.

## Save and check

Open a PDF or attachment, tap **Share → Save to Files**, choose your folder on Honey, and tap **Save**. For a first test, turn Wi-Fi off briefly and use a harmless file. Reopen the copy from **Files → Browse → Honey**, then turn Wi-Fi back on. If the phone is offline, save a local copy under **On My iPhone** and copy it to Honey once you reconnect.

## If you get stuck

- **Honey is missing in Tailscale:** check that the app uses the account that accepted your invitation.
- **Files asks for a password:** use your family file-share login. Ask the family administrator privately if you need it reset.
- **You can read a folder but cannot save:** select your own folder or **Shared-Documents**.
- **The invitation was already used or expired:** ask for a fresh personal invitation.

[Tailscale machine sharing](https://tailscale.com/docs/features/sharing) · [Automatic VPN on iPhone](https://tailscale.com/docs/features/client/ios-vpn-on-demand)
