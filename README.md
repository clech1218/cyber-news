# Cyber news briefing

The day's most important cybersecurity stories, condensed for US executives.

**Read it at https://clech1218.github.io/cyber-news/**

Each story says what happened, why it matters, how urgent it is, and links to the original report.

## Sources

BleepingComputer, The Record, The Hacker News, NCSC, Mandiant, Cisco Talos, The DFIR Report, Google Project Zero, Wiz, ISACA and Verizon DBIR.

Summaries and urgency labels are prepared with AI and are not the sources' own words. Check the linked report before acting.

## How it works

It is a static page with no build step.

- `news.json` holds all the content. An update replaces only this file.
- `index.html` holds the design.
- `assets/` holds the font (IBM Plex Sans, under the SIL Open Font License), the icon and the link preview image.

To preview it on your own computer, run `python3 -m http.server` in this folder and open http://localhost:8000.
