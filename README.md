# PlayStation DNS-Blocklisten

Blockiert Updates, Telemetrie und PSN-Dienste auf PS4 und PS5 per DNS. Eine Domain pro Zeile, für Router, Pi-hole, AdGuard Home und Ähnliches.

| Datei | Inhalt |
| --- | --- |
| `playstation-fritzbox.txt` | Kompakte Liste für PS4 und PS5, für Filter, die Unteradressen mitsperren (FRITZ!Box ab FRITZ!OS 8.50) |
| `ps4.txt` | Kopie von [paradoxx1-real/ps4-dns-block-list](https://github.com/paradoxx1-real/ps4-dns-block-list) (`dnsm.txt`), Stand 25.12.2026, ergänzt um 36 Adressen aus [djdarien/ps4updateblock](https://github.com/djdarien/ps4updateblock), [SpasilliumNexus/ps4-9.00-psn-pihole-blocklist](https://github.com/SpasilliumNexus/ps4-9.00-psn-pihole-blocklist) und [upal212/adguard-ps4-usersguide](https://github.com/upal212/adguard-ps4-usersguide), [bystritskiy/ps5-blocklist](https://github.com/bystritskiy/ps5-blocklist) und [b0bfranklin/Playstation_Blocklists](https://github.com/b0bfranklin/Playstation_Blocklists) |
| `ps5.txt` | Daraus abgeleitet und um PS5-Adressen ergänzt |

Die kompakte Liste sperrt alle Sony-Adressen aus `ps4.txt` und `ps5.txt`. Nicht enthalten sind `ribob01.net` und `a192.d.akamai.net`. `www.playstation.com` bleibt erreichbar.

## Woher die PS5-Einträge kommen

- Allgemeine Sony-Adressen: aus der PS4-Liste übernommen, ohne reine PS4-Adressen, `ribob01.net` und `a192.d.akamai.net`.
- Firmware-Server `*.ps5.update.playstation.net`: teils in [dieser Liste](https://gist.github.com/Goon3r/b8f0aed8a6a8ef00376f3cce70b1f70e) genannt, die übrigen Regionen nach dem Muster der PS4-Liste ergänzt.
- Spiel-Updates: `sgst.prod.dl.playstation.net` und `gs2.ww.prod.dl.playstation.net`, aus derselben Liste.
- Fünf weitere Adressen unter `dl.playstation.net`: aus [djdarien/ps4updateblock](https://github.com/djdarien/ps4updateblock). Die Listendatei ist mit PS4 überschrieben, laut README gilt sie für PS4 und PS5.
- 20 weitere allgemeine Sony-Adressen: aus den PS4-Listen von [SpasilliumNexus](https://github.com/SpasilliumNexus/ps4-9.00-psn-pihole-blocklist) und [upal212](https://github.com/upal212/adguard-ps4-usersguide) übernommen, für PS5 nicht eigens belegt.
- 102 PS5-Adressen für Funktions-Updates, Spielinhalte, Telemetrie und PSN: aus [Yelodress/understanding-ps5-domains](https://github.com/Yelodress/understanding-ps5-domains). Die Zwecke sind dort überwiegend aus den Namen abgeleitet.
- `telemetry-cii.api.playstation.com`: aus der [Game Console Adblock List](https://github.com/DandelionSprout/adfilt/blob/master/GameConsoleAdblockList.txt) von DandelionSprout.
- 45 weitere PSN-, Update- und Telemetrie-Adressen: aus [bystritskiy/ps5-blocklist](https://github.com/bystritskiy/ps5-blocklist), [b0bfranklin/Playstation_Blocklists](https://github.com/b0bfranklin/Playstation_Blocklists) und [kreesty/ps5-gameupdate-dnsblock](https://github.com/kreesty/ps5-gameupdate-dnsblock). Teils aus PS4-Listen übernommen und für PS5 nicht eigens belegt.

Keine offizielle Liste von Sony und keine Garantie auf Vollständigkeit. Automatische Updates zusätzlich in der Konsole abschalten.
