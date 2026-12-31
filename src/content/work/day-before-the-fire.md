---
title: A lidar study of home loss in 20 wildfires
seoTitle: "Lidar Wildfire Study: Geospatial Data Science Case Study"
client: Day Before the Fire
sector: Geospatial data science
year: "2026"
link: https://daybeforethefire.junhammer.com
image: /images/work/day-before-the-fire.webp
summary: Public lidar flown before 20 wildfires, matched to what happened to
  14,968 homes, with a 3D map that switches three neighborhoods from before to
  after.
description: How Joe Unhammer used public USGS lidar to study home loss in 20
  wildfires, with testing on unseen fires and a 3D point cloud map.
order: 4
draft: false
services:
  - ai-engineering
results:
  - value: "14,968"
    label: homes measured from lidar flown before the fire
  - value: "22"
    label: public USGS surveys run through one pipeline
  - value: "20"
    label: fires, each scored by a model that never saw it
---
[![Lidar view of Pacific Palisades split in two. The left half shows homes in yellow before the fire. The right half shows standing homes in white and destroyed homes in dark purple.](/images/work/day-before-the-fire.webp)](https://daybeforethefire.junhammer.com)

## The question

When a wildfire reaches a neighborhood, some homes burn and others survive. How much of that follows the house, and how much follows where it sits?

Answering that takes a record of each home from before the fire, and public lidar (light detection and ranging) has one. The [USGS 3D Elevation Program](https://www.usgs.gov/3d-elevation-program) collects it from aircraft and provides it free of charge.

## What I built

- **One pipeline for every fire.** It reads 22 public lidar surveys, drops any pulse recorded on or after the day the fire started, and measures each home's roof, trees, shrubs, slope and distance to the next building.
- **Outcomes matched to buildings.** [CAL FIRE damage inspections](https://data.ca.gov/dataset/cal-fire-damage-inspection-dins-data) and [Boulder County's Marshall Fire list](https://bouldercounty.gov/news/boulder-county-releases-updated-list-of-structures-damaged-and-destroyed-in-the-marshall-fire/) record what happened to each home.
- **Roofs measured from the lidar.** Many of today's building outlines were redrawn after the fire and describe the rebuilt home. I took every roof shape from the pre-fire lidar.
- **A 3D map.** [Explore Louisville, Altadena and Pacific Palisades](https://daybeforethefire.junhammer.com) with about 900,000 lidar points each. It runs in the browser on plain WebGL2, with no mapping library.

## What I found

**Nearby homes were the best clue.** The share of homes lost within 330 feet did 78% of the explaining in the full model. The house itself did 3%. On homes with complete inspection forms, where siding, vents, windows and decks count toward the house, the split was 47% to 25%. The neighbor count is known only after a fire, so it helps explain losses that already happened.

**Newer homes fared better on the same block.** Homes built in 2008 or later were lost 11.3 points less often than older homes nearby (95% interval 5.5 to 18.1). Newer homes differ from older ones in many ways, so the building code may explain only part of that gap.

## How I tested it

- **On fires the model never saw.** The best model ranked a lost home above a surviving one 62% of the time (95% interval 59% to 65%). A coin flip gets 50%.
- **Against a test that is too easy.** With homes from every fire shuffled together, a model given only latitude and longitude scored 70% and beat every model that measured the homes. On an unseen fire it dropped to 49%.
- **For leaks in the data.** A model told only which boxes an inspector left blank scored 85% on unseen fires, because burned homes leave less to record. The main models leave the inspectors’ answers out.

## Limits

The study covers homes in or near burned areas. Where a fire starts or spreads is outside its scope. Wind, embers and firefighting weren't measured, and homes hidden under trees are underrepresented.

[Explore the 3D map](https://daybeforethefire.junhammer.com), [read the code](https://github.com/gizmojojojowojo/before-fire), or see how [LandmAIn](/work/landmain/) and the [map agent](/work/map-agent/) put geospatial data to work on land questions.
