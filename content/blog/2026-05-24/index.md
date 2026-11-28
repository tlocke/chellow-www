+++
title = "NESO Date Format Problem 🚨"
date = 2026-05-24T00:00Z
template = "blog_post.html"
+++

Our bill checking system Chellow is continually automatically importing data
from various sources, and occasionally one of those importers goes wrong and we
get a 'red alert' 🚨 message. I saw this last week:

![Screenshot Red Alert](screenshot_red_alert.png)

Clicking on that link takes us to the NESO automatic importer page, which shows
a log of what's going on:

![Screenshot Log](screenshot_log.png)

The NESO Data Portal is very useful, containing a trove of essential energy
data. Looking at the log, the importer failed when it was trying to import the
TNUoS Triad tariffs. In particular it was trying to interpret the date
'1/30/2026' as being the first day of the 30th month! Downloading the tariff
file and looking at a couple of lines shows:

- Final,2027,1/30/2026,14,South Western,14.130209,3.143391,0,17.2736
- Draft,2027,19/12/2025,1,Northern Scotland,-44.360368,3.158116,0,0

Those two dates 1/30/2026 and 19/12/2025 can't both have the same format,
because there can't be the 30th month or the 19th month. I've written to NESO
asking them to have a look at this and I got a prompt reply saying they'd fixed
it and republished the data set, but to me it looks like the problem is still
there. Let me know if you've run into the same problem.

See you next time! ✨
