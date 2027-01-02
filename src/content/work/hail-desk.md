---
title: "Automation case study: a hail call list that grades itself every morning"
seoTitle: "Automation Case Study: Daily Hail Risk Pipeline"
client: The Hail Desk
sector: Insurance risk data
year: "2027"
link: https://haildesk.junhammer.com
image: /images/work/hail-desk.webp
summary: I built a daily pipeline that turns NOAA radar into a ranked list of
  buildings to check after a hailstorm, then scores its own odds against
  reports from the ground.
description: How AI engineer Joe Unhammer built an automated daily pipeline that
  turns NOAA hail radar into a ranked call list and grades its own predictions.
order: 4
draft: false
services:
  - ai-engineering
results:
  - value: "8,577"
    label: hail reports from 2026 used to test the odds
  - value: "67%"
    label: turned out large when the odds given were 60% to 70%
  - value: "8,000"
    label: buildings in six metros checked every morning
---
[![3D map of Denver in daylight. A dark storm cloud drops hail northeast of downtown, and the neighborhoods it has crossed have turned blue.](/images/work/hail-desk.webp)](https://haildesk.junhammer.com)

## The daily problem

The morning after a hailstorm, an insurer has to decide which customers to call and which roofs to inspect first. NOAA publishes a radar estimate of hail size for the whole country, but it arrives as a grid of numbers, not a list of buildings.

The Hail Desk turns that grid into a call list. I tested it on a book of 8,000 real buildings in Denver, Dallas-Fort Worth, Oklahoma City, San Antonio, Omaha and Minneapolis-St. Paul. Every policy is invented, and the project uses no owner names or addresses.

## What runs every morning

- **Read.** A scheduled GitHub job downloads [NOAA's 24-hour hail estimate](https://registry.opendata.aws/noaa-mrms-pds/) and the day's [reports from the ground](https://www.spc.noaa.gov/climo/reports/).
- **Match.** Each building gets the largest radar reading within 2 km. Anything at 1 inch or more makes the list.
- **Rank.** The list is sorted into call first, call next and watch, then by roof size. It downloads as a spreadsheet.
- **Grade.** The job compares the odds it gave with what people reported and updates a public scorecard, misses included.

It needs no API keys. If NOAA is late, a second run picks it up.

## How I tested the odds

I checked radar against 26,039 hail reports. The odds were learned from 2024 and 2025, then scored on 8,577 reports from 2026.

**Radar finds hail well.** 88% of the 2026 reports had radar hail of half an inch or more within 2 km. At random spots 15 to 60 km away, it was 25%.

**Radar sizes hail poorly.** When it reads more than 3 inches, the typical report is 1¾. So the tool gives the odds of large hail, meaning 1½ inches or more, and leaves the size as a radar reading.

**The odds held up.** When the tool said about 45%, 46% of reports were large. At 64% it was 67%, and at 77% it was 79%.

## Limits

About four in ten of the 2026 reports had a radar reading too weak to make the list. The tool shows likely hail, with no claims, roof ages or roof materials behind it. Its odds come only from places where someone reported hail, so they can't say how many listed buildings got none. Low odds also ran high when I checked them against NOAA's final reports for 2024 and 2025.

## Tools and code

The pipeline is Python, NumPy and GitHub Actions. The 3D replay of the [May 30, 2024 Denver storm](https://haildesk.junhammer.com) is JavaScript and three.js, using building footprints from [Overture Maps](https://overturemaps.org). You can [read the code on GitHub](https://github.com/gizmojojojowojo/hail-desk).

This project is part of my [AI engineering](/services/ai-engineering/) work. A related case study covers [machine learning tested on 20 wildfires](/work/day-before-the-fire/).
