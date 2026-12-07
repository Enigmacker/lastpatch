# Changelog

## 1.15.0 - 2026-12-07

- ASUS: 240 older routers, mesh systems, modems, repeaters and powerline adapters from the ASUS Networking End-of-Life Product List (RT-N66U, RT-AC68U, RT-AC66U, DSL-AC68U...). ASUS states they are "no longer manufactured or updated with firmware" without a date, so the rows have no end date (dataset 0.9.0: 15,200 rows, 13,355 models).
  - Hardware versions written after the model on the list ("RT-N66U_C1") are recorded as hardware versions.
  - Left out: the entries marked "(only EU)", which concern one region and models that have a later date elsewhere; the six models already in the dataset with a date from another ASUS page (RT-AX56U, RT-AX86U, RT-AX86S, RT-AX89X, RT-AX92U, RT-AXE7800); network adapters, Bluetooth adapters and unmanaged switches.
- Matching: a short model name is no longer found in the middle of another model number ("CR1000A" was read as the Tenda "R10").

## 1.14.0 - 2026-11-30

- ChromeOS computers: 822 Chromebooks, Chromeboxes and Chromebases from 72 brands, from Google's Auto Update policy page (dataset 0.8.0: 14,960 rows, 13,156 models, 182 brands with the Extreme Networks rows below).
  - The page gives a month and a year ("Jun 2031"), read as the last day of that month. An asterisk on the page means the device must opt in to receive extended updates; the wording kept with each row says so.
  - New category `computer` (schema updated).
- Extreme Networks: 32 former Aerohive access points, branch routers and switches from the Legacy WLAN table of its end-of-life page; "Aerohive AP230" is read as Extreme Networks.
- Checked and left out: Apple Macs and Windows PCs (neither Apple nor Microsoft publishes an end date per computer model), Yealink (its robots.txt refuses automated agents), the main Extreme Networks list (offered only as a file behind a button), Netgate (its End of Life dates say nothing about software or security updates), TRENDnet (dates of end of production only), Peplink and HPE Networking Instant On (policy only, no per-model date), Motorola cable modems, GFiber routers, Ubiquiti Cloud Gateway Max and current Tenda mesh models (no published date).

## 1.13.0 - 2026-11-20

- 2,346 more rows from 14 more brands (14,106 rows, 12,302 models, 114 brands; dataset 0.7.0):
  - Network and security: Buffalo (1,396, Japan), Axis (175), Check Point (128), Cambium Networks (79), Sophos (19), Huawei solar (41, UK PSTI).
  - Consumer: Philips TVs (222), HP printers and scanners (139), Amazfit and Zepp (73), Polar (21), Garmin (20), Withings (18), Nothing and CMF (15).
- Matching: aliases for the new brands and product lines (AirStation, LinkStation, TeraStation, cnPilot, ePMP…); short groups in parentheses are kept as part of a name, so "Nothing Phone (3)" finds "Phone (3) (A024)".
- Checked and left out: Fortinet and Ruckus (login required), Juniper and LG security pages (need a browser), Aruba (page unavailable), MikroTik, Hikvision, Hanwha, Swann, TCL, Fitbit and Zepp policies (no per-model dates).

- Optional expert mode for the LAN scan: `lastpatch scan --nmap` (with `--nmap-path <file>` and `--nmap-timeout <s>`) also runs a locally installed Nmap, which is never bundled or downloaded. Without Nmap, the tool says how to install it and runs the normal scan.
  - Nmap only scans the local subnet(s) the normal scan covers: non-private ranges and ranges larger than a /22 are refused, public addresses in its report are dropped, and reverse DNS is off (`-n`).
  - Conservative options: `-sV --version-light -T3 --top-ports 100`, plus `-O --osscan-limit` with root rights; without them the tool says so and runs service detection only. Started without a shell, with a time limit and a size limit on its XML report.
  - Hardware CPEs and product strings of probed services identify a device when the maker is named and agrees with the MAC vendor. OS fingerprints and services matched from the port table are shown as "possible match, NOT confirmed" only.
  - Results are merged with the normal scan by IP, then MAC; the normal scan's identification is kept. `--json` adds `discovered_by` and `nmap` (open ports, OS guess, possible matches) to each device.
  - Tests on saved Nmap XML reports (`test/fixtures/nmap/`); Nmap is never run by the tests.
- Installed vs latest firmware for QNAP:
  - The latest QTS version of each model is read from QNAP's live update listing for QTS 5.2 (`update.qnap.com/QTS_FW_5.2.0.xml`), the file QNAP NAS read to offer updates; rows are added to `data/firmware.json` by the weekly refresh.
  - `lastpatch scan` reads the installed model and QTS or QuTS hero version of a QNAP NAS from its login service asked with no parameter (`/cgi-bin/authLogin.cgi`, port 8080 then 80). No user name or password is sent.
  - QNAP versions are compared with their build number ("5.2.11.3661 build 20261023"); a version without it ("5.2.11") gets no answer, since QNAP ships several builds under one version number.
- `data/firmware.json` rows may carry an optional `os` field (`QTS` or `QuTS hero`, schema updated). An installed QuTS hero version is not compared with the latest QTS version.
- Synology: the scan shows the installed DSM or SRM version, read from the `modelNumber` of the UPnP description. The latest version is not collected (see below).
- Checked and left out for the latest version: Synology, NETGEAR, ASUS and TP-Link (their website terms forbid robots, scripts or crawlers), Ubiquiti (the firmware feed names hardware platforms, not models).

## 1.12.0 - 2026-11-20

- 260 more rows, mostly for the U.S. market (11,760 rows, 9,964 models, 100 brands; dataset 0.6.1):
  - Ring: 126 rows from its U.S. and Australian software security updates pages; Blink: 19 U.S. rows.
  - Samsung: 31 connected appliances from Samsung Australia statements of compliance.
  - Yale: 19 UK PSTI statements; Wyze: 4 UK PSTI rows.
  - Verizon: 38 devices and legacy routers it no longer supports (Verizon, Actiontec, D-Link, Westell); Brightspeed: 14 retired modems (Actiontec, Comtrend, Zyxel). No date given by either.
  - AT&T: AirTies 4920 and 4921 extenders, updates stopped from 20 April 2025 on BGW320 gateways.
  - Roku: 7 devices that no longer receive firmware updates.
- Matching: "Kasa" names TP-Link; Verizon (Fios), Actiontec, Westell (VersaLink), AirTies and Comtrend are recognised.
- Checked and left out: Xfinity, Spectrum, Cox and T-Mobile (no per-model end-of-support list), ecobee (pages need a browser), Amazon Echo and Fire TV U.S. page (blocked to automated readers), TP-Link U.S. smart home list (end of sale, not end of updates).

## 1.11.0 - 2026-11-20

- History of published end dates: `data/history.json` (schema in `data/history-schema.json`) lists, for every row key (vendor, model, hardware version, region), each end date the dataset has published, with the source text, the source URL and the dataset dates on which it was first and last seen (dataset 0.6.0).
  - Seeded from the git history of `data/devices.json` (25 builds, 1 to 19 November 2026): 11,734 keys, 234 of them no longer in the dataset, 31 with a changed end date.
  - `scripts/build.js` now updates it on every build: a changed date is appended, an unchanged one extended; nothing is ever deleted, and rows that leave the dataset keep their history. The build lists the dates that changed.
  - A date earlier than one published before it for the same key is flagged `shortened` (under the UK PSTI regime a published defined support period may not be shortened: Product Security Regulations 2023, Schedule 1, paragraph 3(6)). A change that comes from how the dataset reads a source, not from the manufacturer, is marked `correction` after review and is not flagged.
  - The 31 changes found are all Linksys rows from 19 November 2026, when each row started giving the earliest date among all the model's SKUs in a market instead of one SKU's date. They are marked as corrections: no shortened support period has been recorded so far.
- CI: rebuilding the raw data must also reproduce `data/history.json`.

## 1.10.1 - 2026-11-20

- The scripts that collect and watch the official sources, their state files and the weekly workflow are no longer part of this repository. The dataset, its format, the build script and the command-line tool stay here, and the sources are still checked every week.

## 1.10.0 - 2026-11-19

- 587 rows from five more sources (11,500 rows, 9,794 models, 95 brands; dataset 0.5.7):
  - OnePlus: 44 UK PSTI statements (phones, tablets, watches and earbuds).
  - realme: 14 phones from its UK product security update period table.
  - Sony: 454 products from Sony UK's security update periods page, including Xperia phones, TVs, projectors, sound bars, headphones, speakers and cameras. Models Sony marks "No security update" are listed as not updated.
  - ASUS: 15 ROG Phone and Zenfone models from the ASUS phone support list (a year only, read as 31 December).
  - Microsoft Surface: 60 devices from the Surface driver and firmware lifecycle page.
- Matching: "Xperia", "Bravia", "Zenfone", "ROG Phone", "OnePlus", "realme" and "Surface Pro/Laptop/Go/Book/Studio" name their brand.
- Checked and left out: Amazon Fire tablets (the help page is closed to automated readers), Honor, Doro, Nothing, Huawei and TCL (no dated list; per-model search forms or policy only), more Samsung phones (one statement per product).

## 1.9.0 - 2026-11-19

- More phones and tablets (10,913 rows, 9,207 models, 92 brands; dataset 0.5.6):
  - Xiaomi, Redmi and POCO: 210 phones and tablets from the Xiaomi Security Center software support list (security update end date per model).
  - HMD and Nokia: 84 smartphones, tablets and feature phones from HMD's Security and Maintenance Updates page ("No guaranteed Security Patch updates after", month only, read as the last day of the month). The 15 current models whose row HMD marks "Estimated" are left out until the date is confirmed.
- Matching: "Redmi" and "POCO" name Xiaomi; "HMD" and "Nokia" name HMD.
- Checked and left out: Sony Xperia (no dated list found), further Samsung phones (statements are filed per product).

## 1.8.0 - 2026-11-19

- Smartphones and tablets: two new categories, `phone` and `tablet`, and 198 rows (10,619 rows, 8,913 models, 91 brands; dataset 0.5.5):
  - Apple: 34 iPhone and 30 iPad rows from Apple's UK PSTI statements (minimum 5 years from the first supply date stated in each one).
  - Google Pixel: 38 rows. Pixel 8 and later get 7 years and Pixel 6, 7 and Fold 5 years, counted from the month the phone first went on sale on the US Google Store; the end of that month is used. Pixel 5a and earlier are listed as no longer updated.
  - OPPO: 43 phones and tablets from its UK PSTI statements. Left out: files that hold another model's statement (Reno13 range, Reno12, Reno12 F and FS, A40, A60 5G, A80 5G, Pad 5 Pro, Pad 5 5G and Pad SE OPD2420).
  - Motorola: 39 phones from its UK PSTI statements (month only, read as the last day of the month). Statements whose period could not be read, and accessories, are left for later.
  - Samsung: 9 Galaxy phones from Samsung statements published by Three. Samsung's own statements are filed per product on its download pages.
  - Fairphone: Fairphone (Gen. 6), 4, 3, 3+ and 2.
- Matching: "iPhone", "iPad", "Pixel", "Galaxy", "moto" and "razr" name their brand.

## 1.7.0 - 2026-11-19

- 16 new brands and 1,179 rows (10,421 rows, 8,715 models, 87 brands; dataset 0.5.4):
  - Printers: Lexmark (UK PSTI firmware support statement; only the rows whose date column could be read from the rendered table), Xerox (security bulletin XRX24-009), Kyocera ECOSYS (UK PSTI page), Konica Minolta bizhub (UK statement PSTI-2025-10008), Ricoh MFPs and printers (Cyber Resilience Act support periods, month only, read as the last day of the month), Ricoh projectors and portable monitor (PSTI pages).
  - TV and streaming: Roku players (security update periods), Panasonic TVs (UK statements per range; ranges with a period counted from an unstated start left out), Sharp TV series (UK statements; two files that hold another series' statement left out).
  - UK broadband: BT hubs, discs, TV boxes and extenders (BT Product Support, issue 7: end of the sales-start month plus the stated years, as for EE), Virgin Media Hub 5, Hub 5x and WiFi Pod, and the YouFibre YouMesh Pro (Sagemcom statements).
  - Cameras: Vivotek end-of-life list (cameras, recorders and switches; no date, marked as no longer updated), and the full set of Reolink UK statements (NVRs, hubs, kits, 4G, battery and Wi-Fi cameras, doorbells and PoE switches).
  - Palo Alto Networks firewalls and appliances (hardware end-of-life dates).
  - Dyson (Australian statements) and SharkNinja (Ninja and Shark, UK security update support list).
- Matching: aliases for the new brands; "Sharp Roku TV" is read as Sharp.
- Checked and left out: HP and Apple (no list with dates), LG, Hisense and TCL TVs (periods counted from launch, or no list), Hanwha and Axis (policy only, or one notice per product), HPE Aruba and Peplink (no per-product dates), Vantiva Hub 3 (no date).

## 1.6.0 - 2026-11-19

- First run of the extended weekly mirror: the dataset now uses the full mirrored lists (9,242 rows, 7,536 models, 71 brands; dataset 0.5.3).
  - Linksys: 1,244 rows, one per model, hardware version and market, from the full end-of-life table (287 hand-copied rows before).
  - Brother: 654 rows, now including the Australian label and mobile printer list.
  - WatchGuard: 118 rows (five older Firebox X Peak and XTM models added).
  - QNAP: 239 rows (table refreshed).
  - Meraki, SonicWall and Epson: unchanged apart from regional Meraki variants now merged under one name (earlier date kept where they differ).
- Meraki parser: accessories that name the access points they fit, power supplies and market lists in parentheses are no longer read as models.
- The weekly Action could not open its pull request: GitHub must allow Actions to create pull requests (repository Settings, Actions, General). Until then the changes are pushed to a `vendor-lists/<date>` branch.

## 1.5.1 - 2026-11-19

- Weekly mirroring extended from QNAP and Linksys to WatchGuard, Meraki, SonicWall, Brother and Epson: `scripts/update-vendor-lists.js` reads each official list (HTML tables, or PDFs through `pdftotext`) and the weekly Action proposes a pull request when one changes. A list that comes back much shorter than expected is refused rather than written.
- New index pages watched for new documents: Brother, Canon, Samsung Australia, Genexis and Three.
- Tests for the five new parsers (fixtures in `test/fixtures/vendor-lists/`).

## 1.5.0 - 2026-11-19

- Cisco small business bulletins (62 rows): 350X and SG350XG stackable switches, Cisco Business 350 switches (worldwide part numbers; bulletins limited to Brazil or India left out), RV110W, RV130, RV130W and RV215W routers, WAP125, WAP150, WAP361, WAP571, WAP571E and WAP581 access points.
- Integra: 9 AV receivers and amplifiers (31 December 2026), from its UK PSTI page.
- Zyxel: the Three UK versions of the NR7123, NR5103E and NR5103EV2, whose dates differ from Zyxel's own UK list.
- 8,230 rows, 7,138 models, 71 brands; dataset 0.5.2.
- Checked and left out: RV320 and RV325 (two bulletins with different dates for the same models), ZTE, Huawei, TCL and Greenpacket statements published by Three (no date), Polk and Cambridge Audio (periods counted from an unstated start), Doro and HONOR (no dates), Motorola and Onkyo (pages refuse automated access).

## 1.4.0 - 2026-11-19

- Two new brands and more SonicWall and Cisco (345 rows; 8,156 rows, 7,064 models, 70 brands; dataset 0.5.1):
  - Canon: 171 rows from its UK PSTI statements (one per product or group): PIXMA, MAXIFY and imagePROGRAF inkjet printers, i-SENSYS laser printers, SELPHY photo printers, EOS and PowerShot cameras, Cinema EOS, camcorders, CR remote PTZ cameras and accessories.
  - Samsung: 137 rows from its Australian statements of compliance: 2023 to 2025 TVs and projectors, monitors, soundbars and Sound Towers, Galaxy Buds, Watch, Ring and Fit. The 2026 TVs are published as images only and are left out.
  - SonicWall: SMA and SRA remote access, SonicWave access points and NSsp firewalls (19 rows).
  - Cisco: 250 and 350 Series switches from their end-of-life bulletins (18 rows; end of software maintenance releases).
- Checked and left out: Fortinet (life cycle list behind a login), Sylvania and Yealink (no per-model date), Polk (statements per product, small).

## 1.3.0 - 2026-11-19

- Ten new brands and the full Meraki list (1,242 rows; 7,811 rows, 6,719 models, 68 brands; dataset 0.5.0):
  - Brother: 616 rows (443 models) from its Software Security Updates Guarantee, Europe and Australia (printers, scanners, label and mobile printers). Models whose support ended between 2008 and 2025 are listed in one block by Brother; they are dated 31 December 2025, the latest possible end.
  - Epson: 248 printers, scanners, label and receipt printers and projectors from Epson Australia's security support periods (minimum dates).
  - WatchGuard: 113 Firebox, XTM and access points from its end-of-life policy.
  - Cisco Meraki: 101 more rows (MR, MS, MX, Z, MG, MV, MT) from the Meraki end-of-life products and dates page.
  - SonicWall: 57 TZ and NSA firewalls from its product life cycle tables (End Of Support date).
  - Bose: 37 speakers, soundbars, headphones and PA systems from its UK security table (minimum support dates).
  - Genexis: 31 fibre boxes and Wi-Fi units from its UK product support list.
  - Sony PlayStation: 18 consoles and accessories (PS5, PS4, DualSense, Portal, Pulse), at least until April 2027.
  - Marstek: 13 home batteries and inverters.
  - Nintendo: Switch, Switch OLED, Switch Lite, Switch 2, docks and Alarmo, at least until 23 September 2028.
  - NVIDIA: SHIELD TV, until 31 December 2026.
- Checked and left out, for lack of a dated official source per model: Panasonic TVs and Google (periods relative to launch), Yealink and Logitech (general rule only), Hanwha Vision (policy without dates), Xiaomi (no dates), Ruckus (software only), Govee and Ecovacs (empty tables), Canon and Samsung (one statement per product; to do).

## 1.2.0 - 2026-11-19

- Five new brands (86 rows; 6,569 rows, 5,650 models, 58 brands; dataset 0.4.5):
  - Sonos: 29 speakers, soundbars, subwoofers, amplifiers and headphones from its UK PSTI statement. Sonos promises security updates for at least two years from launch; most of these minimum periods ended on 1 May 2026, the Ace Ultra and Amp Multi run to 3 June 2028. Dates are minimums ("or later").
  - EE: 26 hubs, 4G/5G routers, Wi-Fi discs and extenders, TV boxes and phone adapters from its product support document (October 2026, Issue 11). EE gives a sales start month and a minimum period in years; the end date is that month plus the period (last day of the month), marked as a minimum.
  - iRobot: 20 Roomba models from its UK PSTI statements (one per regulatory model), "through at least" 31 December 2027 or 2028, or the end of the warranty if later.
  - TalkTalk: 6 routers, Wi-Fi hub and TV boxes from its product cyber security page (month given; last day of the month used).
  - Levoit: 5 smart air purifiers from its UK PSTI page (24 June 2026).
- A raw file may now record when its rows were collected (`retrieved`); older rows keep their own date.
- Checked and left out, for lack of a dated official source: BT (periods without a sales start), Virgin Media and Vodafone (no dates on their pages), Cudy (support ends two years after an end-of-life date it does not publish), Ecovacs (empty table), Vantiva TG2492LG (Virgin Media Hub 3: "product is unsupported", no date).

## 1.1.0 - 2026-11-11

- Three new brands (133 rows; 6,483 rows, 5,564 models, 53 brands):
  - Grandstream: 109 routers, access points, switches, ATAs, VoIP gateways, IP PBXs and door access systems from its UK PSTI statement (April 2026). Dates are minimums ("or later"). IP phones and conferencing devices are left out; three video phones whose date reads "2027-11-31" would have been, too.
  - Worcester Bosch: 21 heating controls, gateways and a VPN router from its defined support periods page (UK PSTI, minimum dates).
  - geo (Green Energy Options): 3 smart energy displays, until 31 October 2027.
- Checked and left out, for lack of a dated official source: Peplink (states it does not end-of-life products), ASUS end-of-life list (no dates), Danfoss (relative period), Honeywell Home (cloud cut-off, not a security support date), EnGenius, MikroTik, TRENDnet.
- README: run the tool with `npx github:Enigmacker/lastpatch` without installing; how to use and credit the data; vendor table sorted by size; how to report a wrong date.

## 1.0.0 - 2026-11-11

- This repository now holds the dataset and the command-line tool only. The website (getlastpatch.com) moved to a separate repository and reads `data/` and `src/` from this one at build time; its source was removed from this repository's history.
- Repository description, website and topics set on GitHub.

## 0.9.5 - 2026-11-11

- Dahua: 1,120 products from its end-of-life policy milestone list ("End of Service & Support", the last date of firmware and security updates): IP and PTZ cameras, network and digital video recorders, door entry (outdoor stations as doorbells), switches and alarms. Displays, analogue HDCVI cameras, decoders and security inspection equipment are left out. Where the list gives a model twice with two dates, the earlier one is kept. Dahua is now its own brand, no longer an alias of Imou (same maker).
- Hikvision: 45 iDS-2CD7x network cameras, security updates guaranteed until 30 June 2031 (announcement of 2 April 2026). Two China-only variants are left out. Hikvision publishes no other dated list.
- French operator boxes (Livebox, Freebox, SFR Box, Bbox): no official end-of-support date is published; operators update and replace their boxes themselves. Not included.
- 6,350 rows, 5,440 models, 50 brands.

## 0.9.4 - 2026-11-11

- Website: legal notice page in English (`/legal/`) and French (`/fr/mentions-legales/`), linked from the footer. LastPatch is a service offered by Securissima, Ireland; the publisher also appears in the site's structured data.

## 0.9.3 - 2026-11-11

- Three new brands (104 rows, 5,193 in total, 48 brands):
  - Roborock: 49 models from its software security support policy (robot vacuums, wet and dry vacuums, lawn mowers). The page lists model codes (e.g. S80ULT), so look up the code on the label.
  - Drayton (Wiser, Digistat): 28 products from its security support policy, which links each to its UK PSTI statement. Where a newer statement extends the period (2nd generation hubs: 30 April 2028), the newer date is used.
  - Belkin Wemo: 27 products whose cloud service, app and technical support ended on 31 January 2026, per Belkin's page. Thread products, which keep working through Apple Home, are not on that list and are not included.
- Matching: a product name without digits ("Wiser Plug") is matched when the query also names the maker.
- Checked and left out, for lack of a dated official source: Philips Hue (the UK PSTI statement gives a period in years with no start date), Airthings, Somfy (the attestation gives no support period), Buffalo, TOTOLINK, Meross.

## 0.9.2 - 2026-11-11

From the first scan of a real network:

- The IEEE name of GL.iNet ("GL Technologies (Hong Kong) Limited") is matched to the brand.
- GL.iNet routers on firmware 4.x publish their model only after login. The scan now recognises them from the first login step (the "challenge", no password sent) and says so, instead of "model not announced".
- Matching: a full product name now beats a shorter one from another maker ("Floodlight Cam E340" was matched to Ring Floodlight Cam). A model code shared by several products of one maker ("eufy E340": a camera and two doorbells) lists them to choose from instead of "not in the dataset" (`suggestions` in JSON output).
- Devices with a private (randomised) MAC address, usually phones, tablets and computers, are reported as such instead of "unknown device". JSON output has `random_mac` and `note`.

## 0.9.1 - 2026-11-11

- QNAP: 219 models from the full QNAP product support status table (NAS, routers, switches), read from the page's data feed, replace the hand-copied rows. Month-only dates ("2027-12") are read as the last day of that month; models marked "EOL" have no date.
- New `scripts/update-vendor-lists.js` (`npm run update:vendors`) mirrors the QNAP table and the full Linksys end-of-life table (`productTable.js`). The weekly Action runs it and opens a pull request when a list changed. When a mirrored list exists, hand-copied rows from the same page are dropped at build time.
- New `data/manual-checks.json`: sources the watch cannot read, checked by hand on 2026-11-11 (1,078 rows compared; no wrong date found, one disagreement between two D-Link documents noted). Netatmo (site in maintenance) and TerraMaster (bot check) are still to be checked.
- Matching: a row whose raw text says the device is already end-of-life is matched as such.
- 5,089 rows from 45 brands.
- Website address: https://getlastpatch.com (default `SITE_URL`).

## 0.9.0 - 2026-11-11

- Installed vs latest firmware. `lastpatch check "<model>" --firmware <version>` compares the version installed on a device with the latest one the manufacturer publishes; `lastpatch scan` reads the installed version where the device publishes it and says whether an update is available. JSON output has a `firmware` block (`installed`, `latest`, `latest_release_date`, `upToDate`, `behind`, `note`). When the latest version is not known, or depends on a hardware version that was not given, `upToDate` is `null`: a device is never reported as up to date without it.
- Version strings are compared as numbers, including AVM formats ("154.07.57", "07.57", "FRITZ!OS 8.51") and generic ones ("V1.1.0 Build 20230512 rel.123", "1.0.4.126_10.1.12").
- The scan reads the installed version, read-only and without credentials, from `jason_boxinfo.xml` or the TR-064 description on FRITZ!Box routers, `currentsetting.htm` on NETGEAR routers, and the `firmwareVersion` / `softwareVersion` elements of UPnP descriptions. Lab versions and provider-branded FRITZ!Box firmware are flagged. The serial number in these files is not kept.
- New data file `data/firmware.json` (schema in `data/firmware-schema.json`): 9 FRITZ!Box models read from AVM's download server on 2026-11-11. `scripts/update-firmware.js` refreshes it from the same server for every FRITZ!Box in the dataset; it runs in the weekly GitHub Action.

## 0.8.5 - 2026-11-11

- Source watch: web pages are compared on the lines that name a model or repeat an end date from the dataset, not on the whole page text. In its second weekly run the old method flagged 33 pages, mostly for menus, banners and related articles. Changes now list the lines added and removed.
- Source watch: a source that keeps failing is reported once, then summarised; pages filled in by a script are listed as needing a browser check instead of passing silently.

## 0.8.4 - 2026-11-02

- Dataset 0.4.4: 4,871 rows from 45 brands. Netgear consumer End of Service dates (Nighthawk, Orbi kits, extenders, cable modems) and the Australian list as minimum dates (375 Netgear rows); the full eufy UK table (113 rows instead of 5).
- Left out on review: standalone Orbi routers dated from their kits (an inference), and QNAP dates read only once.

## 0.8.3 - 2026-11-02

- Dataset 0.4.3: 4,645 rows from 45 brands. Smart home: Hive (48), Aqara (18), Bosch Smart Home (17), Shelly (17), Nuki (15), Netatmo (13), tado° (6), Samsung SmartThings (2). Nuki dates are minimum guarantees.

## 0.8.2 - 2026-11-02

- Dataset 0.4.2: 4,517 rows from 39 brands. Routers for homes and small offices: GL.iNet (53), Teltonika (52), Keenetic (34), Cisco RV and Meraki Go (21), Edimax (8).

## 0.8.1 - 2026-11-02

- Dataset 0.4.1: 4,349 rows from 34 brands. Cameras: Arlo complete (UK and Australian statements, 102 rows instead of 10), Lorex (76), the full EZVIZ European list (311 instead of 23), Hive and Nooie.
- Matching recognises the next brands being researched (GL.iNet, Cudy, Teltonika, Keenetic, Cisco, Aruba Instant On, tado, Bosch, Nuki, Shelly, IKEA, Hive, Somfy, Sonoff, Aqara, SwitchBot, SmartThings and camera brands).

## 0.8.0 - 2026-11-01

- Dataset 0.4.0: 3,882 rows from 31 brands (was 1,649 rows, 13 brands). New: Asustor, WD My Cloud, TerraMaster, eero, Blink, Amazon Echo and Fire TV, Google Nest and Google Wifi, Mercusys, Tenda, Zyxel, DrayTek, devolo, Xiaomi, Ubiquiti, eufy, Yale, Philips Hue, Wyze. Expanded: D-Link (US legacy list, security announcements), Linksys (per-market end-of-life page), Netgear (business EOL list), Ring (UK and US update pages), Synology (software life cycle policy: 152 rows instead of 20).
- Exploited vulnerabilities: the CISA subset now covers the new brands (164 entries); 24 devices match.
- Schema: region accepts vendor sales regions (EMEA, APAC, LATAM).
- New `scripts/import-research.js` to import research batches with the cleanup rules decided on review.

## 0.7.0 - 2026-11-01

- Website in French: every page exists under /fr/ with French addresses, titles and descriptions written for French searches ("fin de support", "mises à jour de sécurité"), French dates and typography, a French search index and social image.
- Both languages share the same views; all wording lives in one dictionary per language. Pages declare their counterpart (hreflang, og:locale:alternate) and offer a language switch.
- When every date of a device is a minimum guarantee that has passed, its page says the guarantee period is over instead of saying updates stopped.
- Matching recognises about twenty more brands, and discovery accepts sibling brands of the same company (Ring with an Amazon network card, Mercusys with a TP-Link one).

## 0.6.1 - 2026-11-01

- Website design: ink header and footer, a home page hero showing where the model and hardware version are printed on the device label, status bars for the whole dataset, each brand and each device type, a support timeline per hardware version on device pages, dark mode.
- Website SEO: titles phrased as people search ("<model> end of life: security updates until <date>"), one page per device type (/routers/, /security-cameras/, ...), structured data for device pages (WebPage about a Product) and lists (ItemList), sitemap with last-modified dates and priorities, a richer footer with links to every type and the main brands.

## 0.6.0 - 2026-11-01

- Website (`site/`): Astro static site with one page per model giving the support end date, the source document, the dates per hardware version, the exploited vulnerabilities and what to do; pages per brand, devices ending within a year, devices no longer supported, methodology and privacy. Search in the browser, no cookies, strict Content Security Policy, structured data (FAQ, breadcrumbs, dataset).
- Deployment: Dockerfile for Dokploy and a dependency-free static server with security headers.
- CI: the site is built and checked (titles, descriptions, canonicals, one h1 per page, no inline scripts, internal links).

## 0.5.0 - 2026-11-01

- Actively exploited vulnerabilities: results list the CISA KEV entries that apply to the model (62 entries for the covered vendors, catalogue 2026.10.30), respecting the hardware versions CISA names; models missing from the dataset are checked too. Weekly refresh in the source watch workflow.
- Internet exposure: the scan reads the router's UPnP port forwards (read-only) and shows which devices are reachable from the Internet.
- Confidence: every result states its basis (official end date, minimum guarantee, vendor statement without date, no date).

## 0.4.1 - 2026-11-01

- Scan: a copy of the IEEE MAC registries (MA-L, MA-M, MA-S) now ships with the tool, so manufacturers are recognised without any setup; longest prefix wins. `lastpatch update-oui` is optional.
- Scan: the admin page probe also reads the HTTP login prompt (realm), which often names the exact model, and falls back to HTTPS; the sweep also checks port 443.

## 0.4.0 - 2026-11-01

- Scan: new discovery combining a light subnet sweep and the neighbour table, MAC vendor lookup (IEEE registry, `lastpatch update-oui`), UPnP, mDNS/DNS-SD and the web admin page title. Lists every device, including those that announce nothing. No admin rights, no dependency.
- Matching: vendor names now match whole words only ("Engineering" is no longer read as "Ring").
- Source watch: weekly GitHub Action that fingerprints every official source and index page, opens an issue when one changes, and keeps a fingerprint history.
- Roadmap: every planned improvement listed.

## 0.3.0 - 2026-11-01

- Dataset: 1,649 devices. The whole TP-Link UK PSTI document is now included (1,354 rows: routers, mesh, Tapo cameras and smart home, switches, access points), instead of a selection of 43.
- Build: hardware version typos are normalised ("5" -> "V5"); when a source gives two dates for the same model and hardware version, the earlier date is kept and the conflict is reported.
- Roadmap: native LAN discovery (neighbour table, MAC vendor, admin page title, mDNS).

## 0.2.0 - 2026-11-01

- Dataset: 338 devices from 13 vendors. Added NAS (Synology, QNAP) and cameras / smart home (Reolink, EZVIZ, Arlo, Ring, Netatmo).
- Matching: model names with a SKU in parentheses now match on the name or the SKU.
- ASUS UK dates are recorded as minimum guarantees, as stated on the vendor's current support page.
- CI: unit tests, dataset integrity check, and reproducible dataset build.

## 0.1.0 - 2026-11-01

- First prototype: 228 routers, mesh systems and Tapo cameras (TP-Link, AVM, ASUS, Linksys, Netgear, D-Link), each with its official source.
- `lastpatch check`, `scan` (SSDP/UPnP) and `list` commands, JSON output, exit code 2 when a device is past end of support.
