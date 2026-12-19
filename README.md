# mmi3gp-carplay

Native **wired CarPlay** transport and AirPlay components for the **Audi MMI 3G+**
(HN+R, Harman, QNX 6.3.2 on Renesas SH7785 / SH-4). **Work in progress — scaffold.**

## What this is
CarPlay on this head unit is AirPlay-over-IP carried on a USB **CDC-NCM** link the
iPhone exposes once it is switched into its CarPlay configuration. This repository
holds the parts of that path that are **derived from GPL-3.0 upstream projects** and
are therefore distributed here under the **GNU GPL v3.0** (see `LICENSE`):

- `src/usbmux/`  — usbmux + lockdown (pairing / "Trust") + TLS over the iPhone's usbmux interface
- `src/iap2/`    — iAP2 link layer and sessions (carried on `com.apple.carkit.service`)
- `src/airplay/` — the AirPlay receiver: pairing, session crypto, timing, audio
- `src/net/`     — userspace **lwIP** glue binding the NCM link to an Ethernet netif
                   (QNX 6.3 on SH has no NCM driver and no IPv6, so IP runs in userspace)

## Upstream / attribution (GPL-3.0)
Ported from **DiPlay** (AirPlay stack, GPL-3.0) and **`wdijahah/bmw-cic-mmi`**
(`cpl/` tree, GPL-3.0; itself a fork of `josemalm32/bmw-cic-androidauto`). Their
authors are credited under the GPL; this repository is a port to the MMI 3G+ platform.

## What is deliberately NOT here
- **No firmware, no reverse-engineering, no carved binaries.** The platform RE and the
  integrator's private build live in a separate private repository and are not redistributed.
- **No Apple MFi identity.** CarPlay local auth needs an MFi `certificate.p7b` +
  `identity.pk8` that the integrator supplies and is licensed to use. Those are secret
  credentials and must never be committed here or in any public repository — `.gitignore`
  blocks them.
- The **CDC-NCM 1.0 framing codec** is implemented separately, clean-room from the public
  USB-IF spec, and is not part of this GPL tree.

## Status
Scaffold only. Components land here as they are ported from upstream; build and
integration notes follow once the first one is in.
