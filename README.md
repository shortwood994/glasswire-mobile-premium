<h1 align="center">Glasswire Mobile Premium - Network Monitor and Firewall on Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-f59e0b?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Glasswire Mobile Premium - bandwidth monitor, per-app data alerts, firewall rules</i></p>

<p align="center"><img src="./assets/cover.png" alt="Glasswire Mobile Premium on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Install Guide for Windows 10/11</h2>

<p align="center">
  <a href="https://shortwood994.github.io/glasswire-mobile-premium/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A sysadmin who also runs a small home lab has used Glasswire Mobile Premium for about two years, mostly to watch which apps eat data on a shared Android hotspot and to lock down background traffic on Windows machines at the office.

## Opening question
​
> Q: What does Glasswire Mobile Premium actually look like in your day to day?

The traffic graph is the first thing I open in the morning. It shows me which app burned through data overnight, and the per-app usage list tells me if a sync job ran when it shouldn't have. Most days that's enough. When something spikes, I go straight into the firewall rules.

## On the workflow

> Q: How do you start a new monitoring setup in Glasswire Mobile Premium?
​
I start on the mobile side, letting the real-time graph run for a few hours before I touch anything. That baseline is the whole point. Once I know what normal traffic looks like, I enable per-app data alerts with a threshold I set myself. Setting alerts too early just gives you noise.

> Q: What does the middle of a working session look like?

Mid-session it's mostly the usage screen and the firewall rules tab. If an app I don't recognise starts talking, I block it right there and watch the graph flatten. The alert history is the other thing I check constantly, because a rule can look fine and still fire at the wrong time.

> Q: How do you wrap up and hand off what you found?

I export the usage numbers and screenshot the graph over the period I care about. That goes into a short note for whoever is paying the data bill. Firewall rules I keep in place rather than resetting, since they're the actual result of the session. Nothing fancy, but it reads cleanly.

## Hot takes

| Topic | Hot take |
|---|---|
| Real-time graph | worth watching for a week before ruling anything |
| Firewall rules | best kept few and documented |
| Data alerts | set them too low and you'll ignore them |
| Per-app usage | the screen you'll actually live in |
| Blocking apps | overrated as a first move |

## Closing question

> Q: What would you tell someone starting with Glasswire Mobile Premium today?

Run the graph untouched for a full week first. Turn on per-app data alerts only after that, and set the threshold from your own numbers rather than the default. Then block one thing at a time. Every blocked app shows up in the graph, so you can see what your rule actually did.

## Notes

Glasswire Mobile Premium is a product of GlassWire. Android and Windows are trademarks of their respective owners. Traffic figures and alert behaviour depend on the device, network and version in use.

<!-- m:fa75e92a67 -->

