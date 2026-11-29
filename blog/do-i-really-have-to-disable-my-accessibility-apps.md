---
title: "Do I Really Have to Disable My Accessibility Apps to Use Mobile Banking in the Philippines?"
description: 'Apparently, letting my launcher turn off my screen with a double-tap makes my device "compromised."'
date: "2026-11-29"
tags:
  - philippines
  - mobile-banking
  - android
  - security
  - open-source
  - foss
  - gcash
  - gotyme
  - maribank
  - land-bank
  - bpi
  - developer-options
  - kvaesitso
  - sd-maid
ogImage: /blog-assets/do-i-really-have-to-disable-my-accessibility-apps/preview.jpg
heroImage: /blog-assets/do-i-really-have-to-disable-my-accessibility-apps/preview.jpg
heroHeight: 300px
heroAlt: Person making an online payment using a smartphone and credit card indoors.
discuss:
  mastodon: https://fosstodon.org/@fajardo/117699673669057807
---

<script>
  const yes = '<span style="color: #e53935; font-weight: 600;">Yes</span>';
  const no = '<span style="color: #2e7d32; font-weight: 600;">No</span>';
</script>

A lot of banking and finance apps in the Philippines are locking users out in the name of "security" simply because Developer Options or USB Debugging is turned on. As a developer, I actually use these tools for work. Assuming a phone is automatically compromised just because developer options are enabled is arguably a heavy-handed way to handle security. What bothers me even more is how these apps treat accessibility services, especially free and open-source (FOSS) apps installed outside the Google Play Store. Here are a few prominent examples:

- **MariBank (formerly SeaBank):** Blocks access the moment it sees my launcher, [Kvaesitso](https://github.com/MM2-0/Kvaesitso), enabled under accessibility services. I literally only use that permission to double-tap my home screen to turn off the display.
- **GoTyme Bank:** Does the exact same thing if [SD Maid SE](https://github.com/d4rken-org/sdmaid-se), an open-source cleaning tool for freeing up space and unwanted files, has accessibility access.
- **Land Bank:** Refuses to run if any sideloaded app is using accessibility features.

I understand that scammers often trick users into installing shady apps that misuse accessibility permissions. Still, blanket-banning FOSS apps that use these permissions for legitimate purposes is frustrating. Users should at least have a way to challenge a decision to block access simply because they have one of these apps installed with accessibility permissions enabled.

## Of course, there are _workarounds_

The irony is that these restrictions are trivial to bypass, which shows how superficial the checks really are:

1. **Put banking apps in a Work Profile:** I moved MariBank, GoTyme Bank, and Land Bank into a separate Work Profile using [Insular](https://f-droid.org/packages/com.oasisfeng.island.fdroid/). Samsung's Secure Folder also does the same thing. Since the profile is isolated, those apps can no longer see what has accessibility permissions on my main profile. Likewise, they would no longer have the ability to potentially access my phonebook\* (i.e., by me accidentally granting them the permission to do so) or access any of the files from my main profile.
2. **Use a Quick Settings toggle for debugging:** For apps that complain about Developer Options, I use [DevSwitch](https://f-droid.org/packages/app.devswitch/). It puts tiles in my Quick Settings shade so I can flip Developer Options, USB Debugging, and Wireless Debugging off right before opening a banking app, then turn them right back on afterward.

<sub>* Does anyone still actually use the term "phonebook," or is that just my age showing? Should I be calling it the "Contacts list" instead? Lol.</sub>

### Android 17 Finally Fixes Half the Problem

Thankfully, Google stepped in to put a stop to the developer-mode checks. Starting with the September 2026 Android 17 QPR1 patch, a [platform commit](https://cs.android.com/android/_/android/platform/frameworks/base/+/5d466bf8025ed8a68d9d49b47289f4f5cefbc139) hides Developer Options and debugging states from third-party apps. Once that update hits more phones, those checks become useless.

To quote the developer who made the commit (emphasis mine):

> We update ADB_ENABLED and DEVELOPEMENT_SETTINGS_ENABLED to have a redactedValue of 0, since **this information is not important for the third-party apps**.

## Which Apps Do What

Until Android 17 with this patch becomes the norm, here is where several Philippine banking and finance apps stand on developer settings and sideloaded accessibility tools. This list is not exhaustive and covers only those that I do have an account with.

### Banking

| App                       | Blocks Developer Options | Blocks Sideloaded Accessibility Apps |
| :------------------------ | :----------------------: | :----------------------------------: |
| **BPI**                   |       {@html yes}        |              {@html no}              |
| **PNB**                   |       {@html yes}        |              {@html no}              |
| **GoTyme Bank**           |        {@html no}        |             {@html yes}              |
| **Land Bank**             |       {@html yes}        |             {@html yes}              |
| **MariBank**              |        {@html no}        |             {@html yes}              |
| **UnionBank<sup>1</sup>** |        {@html no}        |              {@html no}              |

### Digital Wallets

| App                         | Blocks Developer Options | Blocks Sideloaded Accessibility Apps |
| :-------------------------- | :----------------------: | :----------------------------------: |
| **GCash**                   |       {@html yes}        |             {@html yes}              |
| **Maya<sup>1</sup>**        |        {@html no}        |              {@html no}              |
| **Vybe by BPI<sup>2</sup>** |        {@html no}        |              {@html no}              |

<sup>1</sup> Credit goes to UnionBank and Maya for getting this right. International finance apps like PayPal do not have any of these restrictions.
<br/>
<sup>2</sup> Funnily enough, BPI's e-wallet app, Vybe, does not impose the same set of restrictions that the mainline BPI app does.
