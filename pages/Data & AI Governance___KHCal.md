title:: Data & AI Governance/KHCal
alias:: KHCal, Khorshidi-Hijri Calendar, multi-calendar alignment
asset-code:: KHCL
public:: true

- **KHCal** (Khorshidi-Hijri Calendar) is a composite calendar format that aligns three calendar systems — **Jalali (Solar Hijri / Shamsi)**, **Gregorian**, and **Hijri Qamari (Islamic Lunar)** — into a single daily view, with seasonal markers and organisational period (PeriodCode) annotation.
- KHCal is part of the [[Data & AI Governance/Three-Clock Model]]: the `time` package in the governance framework.
- Source file: `~/ws/today/KHCal.txt`
- ## Today — 2026-06-18
	- | Calendar | Date | Script | Season / Quarter |
	  | ---- | ---- | ---- | ---- |
	  | Gregorian | 2026-06-18 | Latin | Late Spring (3 days to Summer Solstice Jun 21) |
	  | Jalali (Solar Hijri) | 29 Khordad 1405 | فارسی | Bahar (بهار) — 2 days to Tabestan |
	  | Hijri Qamari (Lunar) | ~3 Muharram 1448 AH | عربي | Q1 — Awwal al-ʿĀm · Islamic New Year 1448 |
	- Julian Day Number: **2461210**
	- Organisational: [[C12]] — Subscriber Import (active, no end date)
- ## Gregorian 2026 — Four Seasons (Astronomical, Northern Hemisphere)
	- | Season | English | Persian | Arabic | Start | End |
	  | ---- | ---- | ---- | ---- | ---- | ---- |
	  | Spring | Spring | بهار | ربيع | 2026-03-20 | 2026-06-20 |
	  | Summer | Summer | تابستان | صيف | 2026-06-21 | 2026-09-22 |
	  | Autumn | Autumn | پاییز | خريف | 2026-09-23 | 2026-12-21 |
	  | Winter | Winter | زمستان | شتاء | 2026-12-22 | 2027-03-19 |
- ## Jalali 1405 — Four Seasons (perfectly solar-aligned)
	- The Jalali calendar is a solar calendar; its quarter boundaries correspond exactly to the astronomical equinoxes and solstices.
	- | Season | Persian | Months | Gregorian range |
	  | ---- | ---- | ---- | ---- |
	  | Bahar (Spring) | بهار | Farvardin · Ordibehesht · Khordad | 2026-03-20 – 2026-06-20 |
	  | Tabestan (Summer) | تابستان | Tir · Mordad · Shahrivar | 2026-06-22 – 2026-09-22 |
	  | Paeez (Autumn) | پاییز | Mehr · Aban · Azar | 2026-09-23 – 2026-12-21 |
	  | Zemestan (Winter) | زمستان | Dey · Bahman · Esfand | 2026-12-22 – 2027-03-19 |
	- Key dates:
		- **Nowruz** (نوروز): 1 Farvardin 1405 = 2026-03-20 — Persian New Year / Vernal Equinox
		- **Sizdah Bedar** (سیزده بدر): 13 Farvardin = 2026-04-02 — Nature Day
		- **Yalda Night** (شب یلدا): 30 Azar 1405 = 2026-12-21 — Winter Solstice Eve
- ## Hijri Qamari 1448 — Liturgical Quarters
	- The Islamic lunar calendar has no fixed astronomical seasons (it drifts ~11 days/year through the solar calendar). The year is structured by liturgical significance.
	- | Quarter | Arabic | Months | Gregorian (approx) | Sacred months |
	  | ---- | ---- | ---- | ---- | ---- |
	  | Q1 — Year-Opening | أول العام | Muharram · Safar · Rabi I | Jun–Sep 2026 | Muharram ★ |
	  | Q2 — Rabi' | ربيع | Rabi II · Jumada I · Jumada II | Sep–Dec 2026 | — |
	  | Q3 — Sacred/Blessed | أشهر الفضل | Rajab · Sha'ban · Ramadan | Dec 2026–Mar 2027 | Rajab ★, Ramadan ★ |
	  | Q4 — Pilgrimage | أشهر الحج | Shawwal · Dhu al-Qi'dah · Dhu al-Hijjah | Mar–Jun 2027 | Dhu al-Qi'dah ★, Dhu al-Hijjah ★ |
	- Key events 1448 AH (approximate — subject to moon sighting):
		- **Raʾs al-Sanah** (رأس السنة): 1 Muharram 1448 ~ 2026-06-16 — Islamic New Year
		- **ʿĀshūrāʾ** (عاشورا): 10 Muharram ~ 2026-06-25
		- **Eid al-Fitr**: 1 Shawwal 1448 ~ 2027-03-06
		- **Eid al-Adha**: 10 Dhu al-Hijjah ~ 2027-05-13
- ## Three-Clock Convergence (2026-06-18)
	- All three calendar systems are simultaneously at a transition boundary:
		- Gregorian: 3 days before Summer Solstice
		- Jalali: 2 days before Tabestan (Summer) begins
		- Hijri Qamari: Islamic New Year 1448 opened 3 days ago
	- This rare triple-boundary alignment makes 2026-06-18 / 29 Khordad 1405 / 3 Muharram 1448 a natural governance reset point.
- ## Next Transitions
	- | Date | Event |
	  | ---- | ---- |
	  | 2026-06-20 | Khordad 31 — last day of Jalali Spring |
	  | 2026-06-21 | Gregorian Summer Solstice |
	  | 2026-06-22 | 1 Tir 1405 — Jalali Tabestan (Summer) begins |
	  | ~2026-06-25 | ʿĀshūrāʾ (~10 Muharram 1448) |
	  | 2026-12-21 | Yalda Night (30 Azar 1405) — Winter Solstice |
- ## KHCal Format
	- **Primary reference**: Jalali (Khorshidi / Solar Hijri) — precise, deterministic
	- **Secondary**: Gregorian (for international coordination)
	- **Tertiary**: Hijri Qamari (for Islamic observances) — approximate, moon-sighting dependent
	- **Quaternary**: Organisational period (PeriodCode / C-series)
	- This file should be regenerated each day by `~/ws/td/day-roll.sh`.
- ## See Also
	- [[Data & AI Governance]] · [[Data & AI Governance/Three-Clock Model]] · [[Data & AI Governance/Jurisdictions]]
