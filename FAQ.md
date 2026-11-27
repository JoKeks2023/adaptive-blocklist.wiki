# FAQ

**Do I have to download anything?**
No. Paste the list address into Pi-hole or AdGuard Home; it fetches and updates the list itself. Only custom combinations from the configurator can be downloaded as a TXT file (they have no permanent address).

**Which device type should I choose?**
Pick the closest one (Smart TV, Smart Home, Mobile, Gaming, Desktop, Universal), then select **your brand(s)** (Samsung, LG, Apple, ...). The configurator shows the permanent addresses to add to your DNS filter, for example *Smart TV + LG* = the Smart TV list plus the LG list. Smart TV, Smart Home and Gaming contain only malware protection by default; you can add ad and tracker **modules** if you want them.

**What is the difference between a module and a vendor?**
A *module* blocks a kind of thing (ads, trackers, malware, telemetry). A *vendor* blocks the built-in telemetry of one manufacturer, so you only block what you own.

**What is "high risk"?**
Modules and vendors marked high risk may block things devices rely on (updates, voice assistants, smart-home control). Add them one at a time and test.

**How often are the lists updated?**
Every day around 03:17 UTC, and whenever the configuration changes.

**Will this break my streaming apps / online games?**
Normally not with the *Gaming*, *Universal* or *Smart TV* defaults. If something breaks, allow the domain in your DNS filter and [report it](https://github.com/JoKeks2023/adaptive-blocklist/issues/new?template=broken-service.yml).

**Does it block ads on YouTube?**
No. In-stream ads are served from the same domains as the video and cannot be blocked with DNS.

**Where do the lists come from?**
Public, maintained sources (for example StevenBlack/hosts, HaGeZi). Every source, its license and status is shown in the configurator under *Sources & risks*.

**Is my data collected?**
The configurator is a static page; it has no server, no cookies and no analytics.
