+++
title = "MHHS: First Contact"
date = 2026-12-12T00:00Z
template = "blog_post.html"
+++

Every week I run a comparison report of the portfolio in Chellow against the
industry data in ECOES. It'll tell us if an LLFC is different for example, or a
meter serial number, and then we investigate the difference.

This week the thing happened that I'd been expecting for a while: the report
failed because some supplies had migrated to MHHS (Mandatory Half-Hourly
Settlement). Looking at the CSV of the ECOES portfolio, it seemed that all MHHS
supplies had a blank MTC. Okay so I made a tweak to Chellow to allow a null MTC
for an era, and gave that the name MHHS:

![Screenshot MTC MHHS](chellow_mtc_mhhs.png)

When that's selected, the Profile Class and Standard Settlement Class don't
need to be shown as they disappear with MHHS, so now the form for editing an era
looks like:

![Screenshot MHHS Era Edit](chellow_mhhs_era_edit.png)

Now we can happily run the ECOES vs Chellow report and get a clear view of the
differences, and also represent MHHS supplies correctly in Chellow.
Incidentally, getting rid of MTC, PC and SSC is a good idea in my view. However,
a new field Market Segment has now been introduced, but that's a subject for
another time.

See you next time! ✨
