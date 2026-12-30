# 🌍 IPTV Public Feeds

**Multi-Country IPTV Playlist & XMLTV Electronic Program Guide**

A centralized IPTV playlist and EPG project providing publicly accessible television stream sources from multiple countries.

## 🌐 Supported Countries

| Country | Code | Channels |
|---|---|---:|
| Turkmenistan | TM | 9 |
| Türkiye | TR | 171 |
| Uzbekistan | UZ | 9 |
| Russia | RU | 427 |
| **Total** | | **616** |

*Channel counts reflect the initial playlist inventory and may change as sources are updated.*

## 📺 IPTV Playlist

**M3U Playlist:**

https://charykulyyew.github.io/IPTV-Public-Feeds/My_IPTV.m3u

Compatible with IPTV players supporting M3U playlists, including TiviMate.

## 📅 Electronic Program Guide (EPG)

**XMLTV Guide:**

https://charykulyyew.github.io/IPTV-Public-Feeds/guide.xml

Initial EPG statistics:

- 20 XMLTV channel definitions.
- 731 programme records.
- Turkish and Russian programme data.
- Channels without EPG data remain in the playlist.

EPG coverage is being expanded.

## 📱 TiviMate Setup

1. Open TiviMate.
2. Select **Add Playlist**.
3. Choose **M3U Playlist**.
4. Enter the M3U URL above.
5. Add the XMLTV URL under EPG Sources.
6. Update the EPG.

## 🔄 Update Policy

The project is designed for ongoing maintenance and future automation.

Planned capabilities:

- Periodic source playlist updates.
- Stream availability monitoring.
- EPG provider monitoring.
- XMLTV guide generation.
- Automated GitHub publication.
- Change logs and validation reports.

**Important:** Automatic updates are planned; they should not be considered active until the update workflow has been tested and enabled.

## 🛡️ Data Integrity

- Channels are not automatically deleted solely because a stream test fails.
- Missing EPG data does not remove channels.
- Existing channel identifiers are preserved whenever possible.
- Generated files should be validated before publication.
- Only publicly accessible or properly authorized stream sources are intended.

## 🌍 Future Expansion

The architecture is designed to support additional countries and regional channel sources without restructuring the project.

## ⚠️ Disclaimer

This repository provides links to publicly accessible stream sources and EPG metadata. It does not host or redistribute television broadcasts itself.

Users are responsible for ensuring that their use of each stream complies with applicable laws and the rights of the relevant broadcasters.

---

**Project:** IPTV Public Feeds  
**Playlist Format:** M3U  
**EPG Format:** XMLTV  
**Hosting:** GitHub Pages
