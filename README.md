# HostingBot for Android

[**Download HostingBot.apk**](https://github.com/FriiZoLoGYy/hostingbot-android-app/releases/latest/download/HostingBot.apk) · [Release notes](https://github.com/FriiZoLoGYy/hostingbot-android-app/releases) · [HostingBot client area](https://clients.hostingbot.net/)

I built this for the times I’m away from my desk and need to check a server, grab an IP address, or get back to support. It connects directly to your [HostingBot](https://hostingbot.net/) account using a key you create for your phone.

**Android 8.0 or newer** · Signed preview · Phones and foldables

<p>
  <img src="images/home.png" width="29%" alt="Home on a phone, with a favorite server at the top of the list">
  <img src="images/foldable.png" width="65.4%" alt="On an unfolded phone, the dashboard editor sits beside a preview of the service overview and renewals">
</p>

*Both screens use an example account. On a foldable you can rearrange Home and see how it’ll look before you save.*

## Getting connected

1. Download **HostingBot.apk** above and open it on your phone. If Android asks, allow installs from the browser or file manager you used.
2. Open HostingBot and tap **Create an API key**. Sign in to the [client area](https://clients.hostingbot.net/account?tab=api) and give the key a name you’ll recognize later, like `Pixel 9`.
3. Pick the permissions you want. If you’re only checking servers, **`services:read` is enough**. Add `invoices:read` for billing and `tickets:read` for support.
4. Copy the key while it’s on screen. HostingBot only shows it once. Paste it into **Client API key** in the app and tap **Connect account**.

I recommend a separate key for each device. That way, if you lose your phone, you can revoke its key without breaking anything else that uses the API.

<details>
<summary><strong>Which other boxes should I check?</strong></summary>

Keep the read permissions for the sections you use, then add only the actions you want on your phone.

| If you want to… | Also select |
| --- | --- |
| Start, stop or restart a supported server | `services:power` |
| Set or remove reverse DNS records | `services:rdns` |
| Open, reply to or close a ticket | `tickets:write` |
| See your saved SSH public keys | `ssh-keys:read` |
| Add or remove saved public keys | `ssh-keys:read` and `ssh-keys:write` |

Leave **Reinstall** unchecked. The app doesn’t use it. If the app works on Wi-Fi but stops working on mobile data, check whether you limited the key to a particular IP address.

</details>

## A few things worth trying

- **Make Home yours.** Open **Home → Customize** to move renewals up, hide cards you don’t use, or show just your favorite servers. On an open foldable you can swap columns, too.
- **Give a server a name you’ll remember.** Pick a server in **Services**, tap **Organize**, and give it a nickname or folder. Then try searching for it. You can also search by IP, invoice or ticket number.
- **Pull down to refresh.** On a foldable, either side works. If you’re halfway through a support reply, your draft stays put.
- **Save an invoice.** Open it in **Billing** and tap **Save PDF**. Payments go through the HostingBot client area.

## Privacy and alerts

**Remember this device** encrypts the key on your phone and asks you to unlock the app when you return. Leave it off to connect for one session. Screenshots and screen recordings are blocked inside the app.

With a remembered key, **Settings → Notifications** can alert you to support replies, new or overdue invoices, and suspended services. The first check sets a starting point. After that the app checks roughly every 30 minutes, depending on Android’s battery settings.

Signing out removes the saved key and stops alerts. Your layout, favorites and private notes stay encrypted on the device. To revoke the key itself, use the [API keys page](https://clients.hostingbot.net/account?tab=api).

## Getting updates

Open **Settings → App updates → Check for updates**. You can also install the latest APK over your existing preview to keep your settings. Update checks are manual and don’t send your HostingBot key to GitHub.

This repository is for Android releases. Choose **HostingBot.apk** under **Assets**. GitHub’s automatic source archives contain the download guide and images.

## Found a bug?

[Open an issue](https://github.com/FriiZoLoGYy/hostingbot-android-app/issues/new) with your phone model, Android version, app version and the steps that caused it. If it happened while folding or unfolding your phone, mention which screen you started on.

Issues are public. Keep API keys, IP addresses and billing details out of them. For help with an invoice or a server on your account, open a private ticket in **Support**.
