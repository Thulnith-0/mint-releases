# Mint privacy

Last updated: 2026-12-27

Mint works without an account. An account is optional and only needed if you want your list and history to follow you between the Android and Windows apps.

## Without an account

Nothing leaves your device, except the requests Mint already makes to TMDB (for titles and posters) and to the streaming sources when you watch something.

## With an account: what is stored

Only if you create an account, Mint stores:

- your email
- your name and date of birth, and your gender if you choose to give it
- for each profile, if you choose to give them: an age group (under 7, 7 to 12, 13 to 17, or 18 and over) and a gender
- your profile names and avatar ids
- My List
- watch history, resume points and watched ticks
- the synced settings: language for titles, play method, torrent quality, autoplay next episode, recommendations, subtitle style and My List sort
- your sub/dub choice for each show

## Why Mint asks for your details

Mint accounts are for people 13 and over, and your date of birth is how Mint checks that. Your exact age is worked out on your device and is not stored. Your first profile starts with your name, age group and gender. Mint does not use these details for suggestions.

## The password check

When you create an account with an email and a password, Mint checks whether that password has appeared in a known data breach. It sends the first 5 characters of a SHA-1 hash of the new password to Have I Been Pwned (api.pwnedpasswords.com), never the password or your email address. As with any request, that service sees the IP address it comes from.

## Where it is stored

At Google Firebase: Authentication (for your sign-in) and Cloud Firestore (for the rest). The Firestore data is in the `asia-south1` region (Mumbai).

In the app, only devices signed in to your account can see your data, and no other Mint user can. The owner of the Mint project can technically read the stored data in the Firebase console.

Nothing is sold or shared. There are no ads and no analytics.

## Export your data

Settings → Your data → Export my data. This is the same in the Android app and the Windows app.

While you are signed in, the exported file also has your name, date of birth and gender, and each profile's age group and gender. It is a plain text file, so keep it somewhere private.

## Delete your account

Settings → Account → Delete account. This deletes your account, your details, all your profiles and all your synced data. Your downloads and the settings that belong to your device stay on the device.

If a deletion is interrupted, Mint asks before finishing it the next time you open it. While an account is half-deleted it cannot be used.

## Questions

Open an issue on the [Issues page of this repository](https://github.com/Thulnith-0/mint-releases/issues).
