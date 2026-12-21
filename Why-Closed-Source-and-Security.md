# Anyone can copy an app. Not everyone answers for it.

> **In short:** These days an app can be copied, renamed and handed out in an afternoon. MagicChatbox 1.1 is closed source so the one with our name on it is really ours, and every release is signed so you can check. Also on the website: [magicchatbox.com/trust](https://magicchatbox.com/trust.html).

## Why we are closed source

These days anyone can copy an app, give it a new name and hand it out. Most of the time you cannot tell the copy from the real thing until something goes wrong.

In VRChat that hurts more than most places. A chatbox is seen by everyone in the room. A copy built to spam it, or a fork that drifts off in its own direction, lands in front of people who never chose it.

We are not the only ones thinking this way. Projects have closed their code for reasons like these: copies and forks that split a community, floods of automated contributions, and plain business reasons. Not everyone agrees it is the right call, and closed code is no magic shield. We chose it for the copies and the spam.

So the real question is not "can I read the code?" It is: are the people behind this really putting in the effort to build something you can trust? **We are accountable for what we roll out.** The rest of this page is how.

MagicChatbox 1.1 ships as a built program under the [Software License Agreement](https://github.com/BoiHanny/vrcosc-magicchatbox/blob/Pre-Master/License.md). The licence does not allow taking the program apart, except where the law gives you that right. What we do instead: the [Terms of Service](https://github.com/BoiHanny/vrcosc-magicchatbox/blob/Pre-Master/Security.md) say what the app reads, sends and keeps, and the setup shows a permission list you can change at any time.

## How we build

We write the code ourselves, even when it is harder. Every package we pull in is one more thing we have to trust, and one more place for problems to come from.

We do use some. They are listed in the [third-party notices](https://github.com/BoiHanny/vrcosc-magicchatbox/blob/Pre-Master/THIRD-PARTY-NOTICES.md) that ship with every release, each with its own licence. We do not claim zero.

We stay on the latest .NET. Security updates for Avalonia and for every package we use are kept current, so you stay current too. The .NET runtime is inside the single EXE, so there is nothing extra to install.

## Accountable: signed by MagicChatbox

Every new release is signed with our own code signing certificate. Windows shows **MagicChatbox** as the publisher instead of "Unknown publisher". We had to prove who we are to get it. (The old classic 0.9.x ZIP is not signed.)

The certificate comes from a certificate authority, a company whose job is to vouch for publishers. They set rules, and we have to cooperate with them and follow them. If we break those rules, or ship something malicious or something that does not belong in the app, they can revoke the certificate. Windows can then stop trusting those versions. That is a real consequence, and we want you to be able to hold us to it.

- **Tamper-evident.** If anyone changes a signed file, the signature breaks. A tampered copy does not pass the check.
- **Key on hardware.** The signing key lives on a hardware key, not on a file on a server. Certificate authorities require this, and it means the key cannot just be copied away.

### Signed through SSL.com

Our code signing certificate is issued by [SSL.com](https://www.ssl.com/products/software-integrity/code-signing/), a certificate authority ("Code signing by SSL.com"). They do not review or endorse MagicChatbox; they vouch only that the publisher name was checked. We agreed to: prove who we are (identity verified), keep the signing key on hardware (as the [Code Signing Baseline Requirements](https://cabforum.org/working-groups/code-signing/requirements/) demand), sign no malware and nothing that is misused, report a key compromise, cooperate with SSL.com, and accept revocation if we break the rules. Read the rules: [Certificate Policy and Certification Practice Statement](https://legal.ssl.com/documents/SSLcom-CP-CPS.pdf) (code signing and revocation sections), the [subscriber agreement](https://legal.ssl.com/documents/SSLcom-Subscriber-Agreement.pdf), the [SSL.com repository](https://www.ssl.com/repository/) and how to [report a problem certificate](https://www.ssl.com/revoke/).

### Check it yourself

1. Right-click the EXE and open **Properties**.
2. Open the **Digital Signatures** tab.
3. Check that the signature is valid and the signer is **MagicChatbox**.
4. Compare the SHA-256 checksum with the one on the release page or in the `.exe.sha256` asset.

Not signed by MagicChatbox? It is not from us. Do not run it, and tell us on [Discord](https://discord.gg/magicchatbox).

Windows may still show **Windows protected your PC** for a new release. Trust builds over time as more people install it. Use **More info → Run anyway** only after you confirm the signature and the checksum.

## The old code is still there

If you would like to build on the base we started from, the old 0.9.x app is still there. Its code is frozen at 0.9.226, kept in the [archive folder](https://github.com/BoiHanny/vrcosc-magicchatbox/tree/Pre-Master/archive/0.9.x) of our repository, and no longer maintained.

It is not the 1.1 preview. It is the older app, published under its own [licence of 22 March 2025](https://github.com/BoiHanny/vrcosc-magicchatbox/blob/Pre-Master/archive/0.9.x/License.md). That licence lets you read it, run it, change it and build on it, for example for your own experiments. It is a good base if you want to try your own ideas, vibe coding included.

It comes with conditions: keep the old licence and its Terms with it (both are in the archive folder), say clearly that it is based on MagicChatbox and link back, keep the notices, and leave the protected parts the licence names as they are. Read the licence before you start. It gives you nothing in the 1.1 program itself.

## What's next

These are plans, not promises. Dates and scope can change.

- **Plugin SDK.** We want to build an SDK so people can write their own MagicChatbox plugins that hook into the core: reactions, live links, automations, and fast, efficient OSC output to VRChat avatars.
- **Public integrations.** We might make the implementations of our integrations public.
- **More products.** We are building more products for the VRChat space.

Nothing here is available today. When something is ready, it will be announced with the release.

## Related
[FAQ](Frequently-Asked-Questions) · [Getting Started](Getting-Started-Guide) · [Privacy and Permissions](Privacy-and-Permissions) · [Home](Home)
