---
title: "SunWukong and the 72 Transformations"
description: "Eleven months of stealers delivered through the OffLoader pay-per-install network by a single offer: who SunWukong is, what it delivered and where it likely comes from."
summary: "Eleven months of stealers delivered through the OffLoader pay-per-install network by a single offer: who SunWukong is, what it delivered and where it likely comes from."
date: 2026-12-12
draft: false
dataCutoff: 2026-11-10
author: "Izan Pérez Perpén (aachum)"
reportType: "Threat Intelligence Report"
tlp: "clear"
images: ["images/sunwukong/card.png"]
tags: [sunwukong, offloader, ppi, infostealer, remus, warden, stealc, acrstealer, lumma, vorishka]
keyFindings:
  - "SunWukong is a small actor that buys OffLoader installs and uses them to push stealers for a rotating pool of traffer teams."
  - "303 payloads between 23 December 2025 and 10 November 2026: Remus (108), WARDEN (70), Stealc (56), ACRStealer (36), Lumma (19), Vorishka (16), SalatStealer (5) and a few miners."
  - "The stealer changes every few months, usually matching the current stealer trend with exceptions."
  - "The stealers often drop secondary payloads for further monetization."
  - "Some of the domain names are written in colloquial Hindi/Urdu, and payloads almost never rotate between 22:00 and 05:00 UTC. The actor is likely South Asian based on the evidence."
downloads:
  - {name: "Network IOCs", file: "/iocs/sunwukong/sunwukong_network_iocs.csv", fmt: "CSV"}
  - {name: "Payload hashes", file: "/iocs/sunwukong/sunwukong_payloads.csv", fmt: "CSV"}
  - {name: "Second stages", file: "/iocs/sunwukong/sunwukong_second_stages.csv", fmt: "CSV"}
  - {name: "Full bundle", file: "/iocs/sunwukong/sunwukong.stix2.json", fmt: "STIX 2.1"}
---

{{< callout title="Transparency note" >}}The research, findings and conclusions are my own. AI assisted with parsing and analysing the data and results of the earlier investigation, drafting and editing parts of the text under my direction, and making the diagrams, charts and other graphics. The article was written and published on 12 December 2026. The data stops on 10 November 2026, so the dates and figures reflect that cut-off.{{< /callout >}}

In *Journey to the West*, Sun Wukong, the Monkey King, knows 72 transformations. He turns himself into a tree, a bird, a temple or a fly, among other transformations, but he always gives himself away somehow (usually his tail). The actor this post talks about does the same: over eleven months it has delivered Lumma, ACRStealer, Remus, Vorishka, Stealc and WARDEN, and it never managed to hide its tail. I managed to easily track it because of the same delivery method being used every single time, the same kind of throwaway domains and the same filenames sticking out of every OffLoader install.

I have been tracking OffLoader since December 2025. Until July 2026 I uploaded samples by hand. In July and August an automatic tracker fetched the samples every hour, 24/7; from September on I could only run it now and then. The data in this post stops on 10 November 2026. Everything the tracker fetches goes to MalwareBazaar under the tag `dropped-by-OffLoader`. Most of what comes out is the usual suspects in a pay-per-install network: proxyware, "PC optimisers", PDF tools. But one offer was always a stealer.

On 3 November, Microsoft published [a post on this same campaign](https://www.microsoft.com/en-us/security/blog/2026/11/03/fake-download-campaign-uses-trojanized-installers-deliver-monetization-payloads/). It covers the trojanized installers and the "monetization payloads" (proxyware, BOINC, adware), but it never mentions stealers. Funnily enough, several of the hashes they list are SunWukong's stealers, so this is the other half of the story.


## OffLoader in 60 seconds

OffLoader is a pay-per-install (PPI) service that lives on cracked software sites and torrents. You download "FabFilter Total Bundle (cracked)", you get an NSIS or Inno Setup installer, and that installer asks OffLoader's servers (always behind Cloudflare) what it should install today. The answer is a list of "offers", and every advertiser pays per unique install. It's pretty similar to a regular bundleware installer except there are no optional offers, you're forced to install everything without receiving the desired software. The name comes from Kaspersky and fits well: it pretends to be an offer-based bundleware installer, but it loads malware behind the scenes.

The callbacks carry the IDs that pick those offers: `o=` is the offer, `a=` the affiliate and `on=`/`dn=` the download network.

Some offers are "honest" about what they are. Proxyware, browser hijackers and resource sharing software such as BOINC or CharityEngine disclose their presence and activities in the license agreement. GCleaner, a PPI botnet which OffLoader only installs on European victims, even appears in it as "Y-Cleaner", a totally legit cleaning tool. One of the offers is SunWukong, which is never mentioned in the license agreement.

{{< chart src="/images/sunwukong/offloader-drops.png" alt="OffLoader drops: SunWukong vs other offers" caption="My own MalwareBazaar uploads tagged `dropped-by-OffLoader`, 23 Dec 2025 – 9 Nov 2026 (243 SunWukong payloads, before adding the URLhaus, VirusTotal and Microsoft ones). Adware offers are missing: MalwareBazaar does not accept adware." >}}

## Meet SunWukong

Out of all the OffLoader offers, one stands out because it is lazy in a very consistent way. The installer downloads one executable from a small website (two in most slots since July), and the names barely change: `dondino.exe`, `sunwukong.exe`, `sunwukongs.exe`, `QuickFetch.exe` + `bhatta.exe`, `secondfast.exe`, `Firstrunner.exe` + `SecondRunner.exe`, `newisbest.exe` + `OurNew.exe`. The file behind the name changes every few hours.

The name SunWukong comes from the actor's own use of it: the first payloads were served from `sunwukongs[.]com/sunwukong.exe`, and for the next five months from `plasteredplayn[.]com/sunwukongs.exe`.

Almost all of the delivery domains are Namecheap domains on shared cPanel hosting (the only exception, bought from BigRock, is tattinamecheap[.]com, a name that ironically insults Namecheap). Early on, a domain could stay in service for months. Since July, each one lasts two to four weeks before it gets burned and replaced.

{{< chart src="/images/sunwukong/delivery-domains.png" alt="SunWukong delivery domain timeline" caption="SunWukong delivery domains: first and last time each one served a payload, and its registration date." >}}

Across the whole period I have counted 303 payloads which were delivered through this stream. Any payloads that carry two families (droppers, or loaders with two stealers inside) count once for each family.

## The 72 transformations

Sun Wukong (the Monkey King) has 72 transformations. SunWukong (the actor) falls short by 66: it has six main stealers.

{{< chart src="/images/sunwukong/families-by-month.png" alt="SunWukong payloads per month by family" caption="SunWukong payloads per month, by family." >}}

Remus is the main stealer until August, WARDEN is the main one from September, and Stealc, ACRStealer, Lumma and Vorishka show up in between.

**Remus (108).** A stealer that showed up after the Lumma takedown and shares code and obfuscation with it. It gets its C2 from an Ethereum smart contract, and those C2 domains are shared by all its customers. In this stream it ran from April to November, with most builds in July and August.

**WARDEN (70).** A Rust stealer (also seen as YapStealer), in the stream from late August to November. It uses a random one-word lowercase User-Agent, and the same generator names the files it drops.

**Stealc (56).** A stealer-as-a-service that has been around for years. Operation Endgame went after its infrastructure in June 2026, but that didn't stop it here: it ran from March to November, mostly in July, August and October. I counted around 22 C2 IPs, with build tags like `ja1`, `james1`, `james2` and `Zames`. The panels keep coming back to the same few /24s (`193.148.56.0/24`, `87.120.104.0/24`, `160.20.109.0/24`).

**ACRStealer (36).** A stealer sold as a service since 2024 and very common in cracked-software campaigns. Older builds hid their C2 behind dead drop resolvers on Steam or Google Docs. It's the most constant family in the stream: it shows up every month from January to September, with peaks in February and June.

**Lumma (19).** Probably the best-known stealer-as-a-service of the last few years. It was the first family I saw in the stream (December 2025) and kept showing up in small numbers until August. Its C2s belong to the service and are shared by every customer, so, like Remus, they don't point to anyone.

**Vorishka (16).** There isn't much public reporting on it: CYFIRMA describes it as a Windows stealer that watches the clipboard, reads local files and checks for sandboxes. In the stream it ran from April to July, with C2s on ports `3011` or `12345` and the User-Agents `Public IP Getter/1.0` and `HttpDownloader/1.0`.

Five payloads were a loader with no public name that I know of: it downloads its payloads from 87.120.104.147 and always dropped SalatStealer together with Stealc (once, in July) or WARDEN (four times, in September). A few XMRig miners complete the list.

### The crypters

There are three packer/crypters that stand out in the stream:

| Crypter | What it is | How to spot it | Seen with |
| --- | --- | --- | --- |
| AsgardProtector | AutoIt script inside a WEXTRACT cabinet | AutoIt interpreter plus a compiled script in a self-extracting CAB | At least 55 of the 243 payloads my tracker caught, across every stealer family in the stream |
| Factory-v3 | Go crypter | imphash `d42595b695fc008ef2c56aabd8efd68e`, certificates with domain-looking CNs | Stealers in the stream, and widely outside it |
| Faker crypter | Go crypter | Certificates with subjects like `Miller - Denesik` and issuers like `<Company> Intermediate CA N` | Stealers in the stream and the ZigClipper they drop |

## Who does what

This is how I think the pieces fit, based on everything above.

{{< chart src="/images/sunwukong/who-does-what.png" alt="From the cracked installer to the traffer teams panels" caption="How the pieces fit: from the cracked installer to the traffer teams' panels." >}}

SunWukong appears to be, based on my observations, a worker that brings OffLoader installs to a small pool of traffer teams. It doesn't manage any stealer panels and it's probably not a big player on its own.

## Second stages

Some stealers in the stream download a second payload once they are in. To see what, I pulled every download URL the 303 stream payloads contacted in Triage and VirusTotal, and identified what was behind each one from my own uploads of the dropped files, URLhaus and MalwareBazaar. For CountLoader, which uses no URL paths, any contact with its domain counts. 105 payloads fetched something.

{{< chart src="/images/sunwukong/second-stages.png" alt="Second stages fetched by stream payloads" caption="Second stages fetched by stream payloads, matched by download URL in Triage and VirusTotal traffic." >}}

**ZigClipper/AnimateClipper (40 payloads).** A clipper written in Zig. It was downloaded from 24 different URLs on compromised WordPress sites, throwaway domains, bare IPs and MediaFire, often with filenames taken from crypto projects (`Decred.exe`, `Verge.exe`, `Veritaseum.exe`). Remus downloaded it 19 times, Vorishka 8 times and ACRStealer 7 times, and WARDEN and Stealc a few more, between January and September.

**Miners (20 payloads).** At least half are CorvusMiner, which gets its config from Pastebin or GitHub and reports to a panel through the endpoint `/api/miners/submit`. Most of their delivery domains are registered through NiceNIC, sit behind Cloudflare and impersonate brands: `filezilla[.]cc`, `cloudflare[.]gd`, `cartkee[.]cc` (registered on 9 November 2026, resolving to `191.217.210.94`). Almost all of them were downloaded by WARDEN builds between September and November.

**Other stealers (11 payloads).** The droppers and some Remus, ACRStealer and Stealc builds downloaded other stealers: Remus (`hilton.exe` from `muaklekcoop[.]com`, `Jcropgif.exe` from `rosebaie[.]ma`), ACRStealer (from `muaklekcoop[.]com`, `cehamilton[.]com`, `fiinterchillers[.]com`, `185.242.3.239` and two Cloudflare R2 buckets, one of them downloaded by a Stealc build as `ALE123.exe`) and Stealc packed with AsgardProtector (`GatewayUncertainty.exe` and `ClarkDemonstrated.exe` from Dropbox, C2 `31.77.228.40`).

**CountLoader (10 payloads).** An initial access loader with PowerShell, .NET and JScript versions that [Silent Push](https://www.silentpush.com/blog/countloader/) linked to ransomware intrusions. Nine Remus builds downloaded it in August, with C2 `titanwall[.]vg`. In May, a Remus build downloaded an ACRStealer (`MGwjM.exe` from `fiinterchillers[.]com`) that then downloaded CountLoader with C2 `snconor[.]vg`.

**PavinLoader (7 payloads).** A .NET loader with several stages that Malwarebytes has seen in ClickFix pages, fake software downloads and malicious Ren'Py games. It usually comes as an MSI or Inno Setup installer, or as a batch script, that runs a renamed copy of MSBuild on a trojanized DLL. It gets its C2 domain from a smart contract on BNB Smart Chain (EtherHiding) and loads the final payload in memory. In the stream, six Remus builds downloaded it as an MSI: five between 17 and 21 August (`Installer_c2cea6.msi` from `funneldiy[.]com`) and one on 24 August (`Installer_91473f.msi` from `practisingcertificateprotection[.]com`). A Lumma build in May downloaded it as a CMD script (`small.cmd` from `moneysuka[.]pw`).

**GhostSocks (2 payloads).** Malware that turns infected machines into SOCKS5 proxies that are then rented out. It often came after Lumma because Lumma panels added it as an optional paid module ([announced in February 2024](https://x.com/g0njxa/status/1754630820650696875)), so when a panel drops GhostSocks, it's the panel's own. In this stream it only shows up in January: two Lumma builds served as `dondino.exe` downloaded `Agrello.exe` from `radiosanducito[.]uy`, the same compromised site that served ZigClipper months later.

**Other (20 payloads).** Generic droppers and downloads I couldn't tie to a family. Thirteen, from twelve Stealc builds and one Remus between August and November, downloaded executables from Dropbox, named after Visual C++ runtime files (`vcruntime140.exe`, `msvcp140.exe`, `ucrtbase.exe`) or plainly (`main1.exe`, `main2_crypted.exe`, `dropper.exe`). The rest are one-off downloads from compromised sites and bare IPs.

## Microsoft was this close

On 3 November Microsoft published a post about this OffLoader activity, with seven hashes. The post talks about the delivery but not about the stealers. Here is what those hashes are:

| Hash (prefix) | Family | Tied to SunWukong by |
| --- | --- | --- |
| `55cd3d36` | ACRStealer + WARDEN | My own stream (`secondfast.exe`) |
| `21306fc5` | WARDEN | VirusTotal name `Firstrunner (1).exe`, a SunWukong slot |
| `ab2c2dd3` | WARDEN | Downloads `Taskforce.exe` from `kupunasvolpiano[.]com`, the same panel task that stream payloads run |
| `452a210b` | WARDEN | Same build as the stream payloads |
| `523fb81f` | WARDEN | Same build as the stream payloads |
| `006510ce` | WARDEN | Same build as the stream payloads |
| `72750d32` | WARDEN | Same build as the stream payloads |

All seven are WARDEN (one also carries ACRStealer), confirmed from their network traffic. Three are tied to SunWukong by something only SunWukong uses: a slot name, a WARDEN panel task shared with the stream or my own tracker. The other four have the same build as the stream payloads: unsigned MSVC executables of 530 to 770 KB with generated names, not OffLoader installers. Microsoft ignored OffLoader dropping infostealer malware, focusing instead on adware and proxyware offers, and labeled at least three, and likely seven, SunWukong stealers as OffLoader stages.

## Where is the Monkey King from?

Confidence here is low to moderate. Three things to look at.

**The hours:** In July and August the tracker polled OffLoader every hour, 24/7, and uploaded whatever was new, so the first-seen time tells roughly when each payload appeared. Before July my uploads were manual and from September the tracker no longer ran 24/7; since those times follow my schedule, not theirs, I left them out. Inside July and August I also dropped the first sample of every new URL (uploaded when I added the URL, not when it appeared) and anything not uploaded by the hourly run. That leaves 96 rotations, and only 6 of them happened between 22:00 and 05:00 UTC.

{{< chart src="/images/sunwukong/rotations-by-hour.png" alt="Payload rotations per hour of the day (UTC)" caption="Payload rotations per hour of the day (UTC), July–August 2026, automatic hourly uploads only, 96 rotations." >}}

In Pakistan (UTC+5) that window is 03:00 to 10:00, in India (UTC+5:30) 03:30 to 10:30. A night owl's schedule, but a normal one.

**The words:** Some names come from colloquial Hindi/Urdu: `bhatta.exe`, `saudakaccha` and `tattinamecheap` ("tatti" is a crude word for poop, so that domain roughly reads as "Namecheap is crap"). That same domain was bought through BigRock, an Indian registrar.

**The precedent:** South Asian distributors pushing stealers through warez and PPI is nothing new. In a very similar case from 2023 Google sued CryptBot's main distributors, three people in Pakistan plus 15 unnamed defendants. They ran more than 150 cracked-software sites that served CryptBot inside fake Google Chrome and Google Earth Pro installers, fake KMSPico and cracked games, and monetised the traffic through a PPI network called 360installer. Google estimated around 670,000 infected computers.

My reading: SunWukong is most likely a South Asian actor, from India or Pakistan, based on the language, the registrar and the hours. Individually they aren't strong clues, but together they make a somewhat solid hypothesis. This only covers the delivery side: the traffer teams behind the stealer panels are probably different people from somewhere else.

## IOCs

Highlights below. The full lists are in three CSV files and a STIX 2.1 bundle in the Downloads box at the top of the report.

**SunWukong own infrastructure**

- `selectiveupload[.]com/dondino.exe` (Dec 2025 – Jan 2026)
- `sunwukongs[.]com/sunwukong.exe` (Jan – Feb 2026)
- `plasteredplayn[.]com/sunwukongs.exe` (Feb – Jul 2026)
- `saudakaccha[.]com/QuickFetch.exe` (Jul 2026)
- `trueinggrik[.]com/QuickFetch.exe` (Jul – Aug 2026)
- `uploadloop[.]com/bhatta.exe` (Jul – Aug 2026)
- `tattinamecheap[.]com/QuickFetch.exe`, `tattinamecheap[.]com/bhatta.exe` (Aug 2026)
- `startvsgame[.]com/secondfast.exe` (Sep 2026)
- `fastsrunners[.]com/Firstrunner.exe`, `fastsrunners[.]com/SecondRunner.exe` (Sep 2026)
- `oldisgoldgameis[.]com/newisbest.exe`, `oldisgoldgameis[.]com/OurNew.exe` (Oct 2026)
- `firstalwayshere[.]com/newisbest.exe`, `firstalwayshere[.]com/OurNew.exe` (Oct – Nov 2026)
- `coinworknew[.]com/newisbest.exe`, `coinworknew[.]com/OurNew.exe` (Nov 2026)

**ZigClipper seen in the stream (not attributed)**

- C2s: `celebration-internet[.]cc`, `lb.propertyfind[.]cc`, `kkc.vogueatelier[.]cc`, `kffd3.vexlatech[.]cc`

**Stealc /24s seen repeatedly**

- `193.148.56.0/24`, `87.120.104.0/24`, `160.20.109.0/24`

**Loosely related, not SunWukong (miners, CountLoader)**

- `filezilla[.]cc`, `cloudflare[.]gd`, `twit-follow[.]vg`, `cartkee[.]cc`, `191.217.210.94`, `217.156.122.82`
- CountLoader: `titanwall[.]vg`, `snconor[.]vg`

**OffLoader endpoints**

- `tripbike[.]info/gryt.php`, `riddlecare[.]xyz/gryts.php`, `producesound[.]xyz/yuts.php`, `accountwhistle[.]info/moi`, `quarteranimal[.]xyz/mois`, `airplanemove[.]info`

**Crypters**

- Factory-v3 imphash `d42595b695fc008ef2c56aabd8efd68e`

**Full lists:** {{< file "iocs/sunwukong/sunwukong_network_iocs.csv" >}} (272 network IOCs with type, family, first and last seen, and confidence) and {{< file "iocs/sunwukong/sunwukong_payloads.csv" >}} (303 payload hashes with first seen, family and source), plus {{< file "iocs/sunwukong/sunwukong_second_stages.csv" >}} (each second-stage download URL with the stream payload that fetched it). The same data is in {{< file "iocs/sunwukong/sunwukong.stix2.json" >}}, a STIX 2.1 bundle ready to import into MISP, OpenCTI or any TIP, with SunWukong as an intrusion set, each family as malware and every indicator linked to them with its confidence. All Remus C2s in them are shared Remus infrastructure: their confidence only says they were seen in the stream, not that they belong to SunWukong or to one team.

## References

- Microsoft Threat Intelligence, [Fake download campaign uses trojanized installers to deliver monetization payloads](https://www.microsoft.com/en-us/security/blog/2026/11/03/fake-download-campaign-uses-trojanized-installers-deliver-monetization-payloads/), 3 November 2026
- Unit 42, [Remus Info Stealer Uses Blockchain-Anchored C2](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-07-30-Remus-Info-Stealer-Uses-Blockchain-Anchored-C2.txt), 30 July 2026
- SpyCloud, [Remus: A New Infostealer Hunting Wallets, Passwords, and AI Credentials](https://spycloud.com/blog/remus-a-new-infostealer/)
- Google, [Continuing our work to hold cybercriminal ecosystems accountable](https://blog.google/technology/safety-security/continuing-our-work-to-hold-cybercriminal-ecosystems-accountable/), April 2023 (CryptBot lawsuit)
- BleepingComputer, [Google disrupts the CryptBot info-stealing malware operation](https://www.bleepingcomputer.com/news/security/google-disrupts-the-cryptbot-info-stealing-malware-operation/), 26 April 2023
- AhnLab ASEC, [ACRStealer Infostealer Exploiting Google Docs as C2](https://asec.ahnlab.com/en/86390/)
- SpyCloud, [Asgard Protector crypter analysis](https://spycloud.com/blog/asgard-protector-crypter-analysis/)
- CYFIRMA, [Weekly Intelligence Report, 9 October 2026](https://www.cyfirma.com/news/weekly-intelligence-report-9-oct-2026/) (VorishkaStealer)
- Malwarebytes, [Tracking PavinLoader across ClickFix and fake download campaigns](https://www.malwarebytes.com/blog/threat-intel/2026/08/tracking-pavinloader-across-clickfix-and-fake-download-campaigns), 24 August 2026
- g0njxa on X, [LummaC2 update adding GhostSocks SOCKS5 proxies](https://x.com/g0njxa/status/1754630820650696875), 5 February 2024
- Proofpoint and IBM X-Force, [StealC You Later: Proofpoint and IBM X-Force Support Operation Endgame Disruptions](https://www.proofpoint.com/us/blog/threat-insight/stealc-you-later-proofpoint-and-ibm-x-force-support-operation-endgame), June 2026

## Thanks

To abuse.ch for MalwareBazaar, URLhaus and ThreatFox, to Modat for the Magnify access, to the sandboxes (Triage, VMRay, Joe Sandbox, ANY.RUN) that did the detonating so I didn't have to, and to everyone who uploads samples to MalwareBazaar, which filled the gaps my tracker missed. Any errors are mine.
