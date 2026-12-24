# Mint privacy

Last updated: 2026-12-24

Mint works without an account. An account is optional and only needed if you want your list and history to follow you between the Android and Windows apps.

## Without an account

Nothing leaves your device, except the requests Mint already makes to TMDB (for titles and posters) and to the streaming sources when you watch something.

## With an account: what is stored

Only if you create an account, Mint stores:

- your email
- your profile names and avatar ids
- My List
- watch history, resume points and watched ticks
- the synced settings: language for titles, play method, torrent quality, autoplay next episode, recommendations, subtitle style and My List sort
- your sub/dub choice for each show

## Where it is stored

At Google Firebase: Authentication (for your sign-in) and Cloud Firestore (for the rest). The Firestore data is in the `asia-south1` region (Mumbai).

Nothing is sold or shared. There are no ads and no analytics.

## Export your data

Settings → Your data → Export my data. This is the same in the Android app and the Windows app.

## Delete your account

Settings → Account → Delete account. This deletes your account, all your profiles and all your synced data. Your downloads and the settings that belong to your device stay on the device.

If a deletion is interrupted, Mint asks before finishing it the next time you open it. While an account is half-deleted it cannot be used.

## Questions

Open an issue on the [Issues page of this repository](https://github.com/Thulnith-0/mint-releases/issues).
