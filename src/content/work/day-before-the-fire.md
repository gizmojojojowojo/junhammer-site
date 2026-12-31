---
title: "AI engineering case study: machine learning tested on 20 wildfires"
seoTitle: "AI Engineering Case Study: Machine Learning on Lidar Data"
client: Day Before the Fire
sector: Applied machine learning
year: "2026"
link: https://daybeforethefire.junhammer.com
image: /images/work/day-before-the-fire.webp
summary: I built a machine learning pipeline that measures 14,968 homes from
  public lidar, tests its predictions on wildfires the model never saw, and
  shows three neighborhoods in a 3D map.
description: How AI engineer Joe Unhammer built a machine learning pipeline on
  lidar data, tested it on unseen wildfires, caught data leakage and shipped a
  3D map.
order: 4
draft: false
services:
  - ai-engineering
results:
  - value: "14,968"
    label: labeled homes in the machine learning dataset
  - value: "20"
    label: wildfires, each scored by a model that never saw it
  - value: "22"
    label: public lidar surveys run through one data pipeline
---
[![Lidar view of Pacific Palisades split in two. The left half shows homes in yellow before the fire. The right half shows standing homes in white and destroyed homes in dark purple.](/images/work/day-before-the-fire.webp)](https://daybeforethefire.junhammer.com)

## The machine learning problem

When a wildfire reaches a neighborhood, some homes burn and others survive. I wanted to know how well a model could predict which ones from data collected before the fire, and how far to trust its score.

Each home's recorded outcome is the label. The features come from public lidar (light detection and ranging), plus the year each home was built. The [USGS 3D Elevation Program](https://www.usgs.gov/3d-elevation-program) collects lidar from aircraft and provides it free of charge.

## The data pipeline

- **Ingestion.** The pipeline reads 22 lidar surveys and drops any pulse recorded on or after the day the fire started.
- **Labels.** [CAL FIRE damage inspections](https://data.ca.gov/dataset/cal-fire-damage-inspection-dins-data) and [Boulder County's Marshall Fire list](https://bouldercounty.gov/news/boulder-county-releases-updated-list-of-structures-damaged-and-destroyed-in-the-marshall-fire/) record what happened to each home. I matched those records to buildings.
- **Feature engineering.** Each home gets measurements of its roof, trees, shrubs, slope and distance to the next building. Many of today's building outlines were redrawn after the fire and describe the rebuilt home, so I took every roof shape from the pre-fire lidar.
- **Models.** I trained logistic regression and gradient-boosted trees in scikit-learn and compared them on the same fires.
- **Front end.** The [3D map of Louisville, Altadena and Pacific Palisades](https://daybeforethefire.junhammer.com) draws about 900,000 lidar points for each neighborhood. It runs in the browser on plain WebGL2, with no mapping library.

## How I evaluated the model

**I held out whole fires.** Each fire was scored by a model trained only on the others. The best model ranked a lost home above a surviving one 62% of the time (AUC 0.62, 95% interval 0.59 to 0.65). A coin flip gets 50%.

**I compared that with an easier test.** With homes from every fire shuffled together, a model given only latitude and longitude scored 70% and beat every model that measured the homes. On an unseen fire it dropped to 49%. A shuffled test would have rewarded memorizing the map.

## How I caught data leakage

Inspectors fill in their forms after the fire. A model told only which boxes they left blank scored 85% on unseen fires, because burned homes leave less to record. The main models leave the inspectors' answers out.

## What the model found

**Nearby homes were the best clue.** The share of homes lost within 330 feet did 78% of the explaining in the full model. The house itself did 3%. On homes with complete inspection forms, where siding, vents, windows and decks count toward the house, the split was 47% to 25%. The neighbor count is known only after a fire, so it helps explain losses that already happened.

**Newer homes fared better on the same block.** Homes built in 2008 or later were lost 11.3 points less often than older homes nearby (95% interval 5.5 to 18.1). Newer homes differ from older ones in many ways, so the building code may explain only part of that gap.

## Limits

A score of 62% is too weak to judge a single property. The study covers homes in or near burned areas, so where a fire starts or spreads is outside its scope. Wind, embers and firefighting weren't measured, and homes hidden under trees are underrepresented.

## Tools and code

The pipeline is written in Python with scikit-learn, pandas, GeoPandas and laspy. The map is JavaScript and WebGL2, hosted on GitHub Pages. You can [read the code on GitHub](https://github.com/gizmojojojowojo/before-fire) or [open the 3D map](https://daybeforethefire.junhammer.com).

This project is part of my [AI engineering](/services/ai-engineering/) work. Related case studies cover [LandmAIn](/work/landmain/), an [AI search with cited answers](/work/site-ai-search/) and a [natural-language map agent](/work/map-agent/).
