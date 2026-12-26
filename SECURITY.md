# Reporting a security problem in Rampart

Please report it in private, not in a public issue:

**https://github.com/MrPuffyNZ/rampart-updates/security/advisories/new**

You need a free GitHub account. Only the maintainer can read the report. If the page does not offer a report form, open an ordinary issue that says only "I want to report a security problem", without any details, and wait for an answer.

## What helps

- The version (**System → Updates**) and what kind of computer it runs on
- What you did, what happened, and what somebody could do with it
- Whether they need to be signed in, on the local network, or can do it from the internet

Do **not** send passwords, VPN keys, backups, or your public address. Replace addresses with examples such as 203.0.113.5.

## What you can expect

These are targets of a very small project, not a guarantee.

| Step | Target |
|---|---|
| Answer that the report was read | 3 days |
| Decision whether it is a weakness, and how serious | 7 days |
| Fix: can be used from the internet without signing in | 7 days |
| Fix: can be used from the local network, or by a view-only user | 30 days |
| Fix: anything else | 90 days |

If a fix takes longer, the report says why and what to do until then. Fixes come as an ordinary signed update. Its "What is new" text says that a weakness was fixed, how serious it is and which versions have it. Details follow once routers have had time to update, normally after 14 days, and at the latest 90 days after the report unless we agree otherwise. You are named if you want to be.

## Testing

Test only on a router and network that belong to you, or with the owner's written permission. We will not take action against people who do that in good faith, do not read or change other people's data, do not disturb a network in use, and give us the time above. There is no reward money.

## Supported versions

Only the newest version gets fixes. Weaknesses in Debian, the Linux kernel, Suricata or WireGuard themselves belong to those projects; tell us too if Rampart uses them in a way that makes it worse.
