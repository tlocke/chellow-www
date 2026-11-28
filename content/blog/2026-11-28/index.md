+++
title = "Solving A kWh Discrepancy For An Unmetered Supply"
date = 2026-11-01T00:00Z
template = "blog_post.html"
+++

I was doing a bill check of the bills for a month, and an unmetered supply came
up with this problem (with anonymised figures):

![Screenshot Bill Check](chellow_bill_check.png)

So not a big problem, but I decided to look into it because this customer has
quite a few unmetered supplies, and there's no reason why they shouldn't be
correct. So the rate is correct, but the problem lies with the kWh. Chellow uses
the agreed annual consumption recorded on the connection agreement, which was
150 kWh, so the virtual bill looks right. I raised the issue with the supplier:

![Screenshot Raise Issue](chellow_raise_issue.png)

And it turns out that this unmetered supply had been moved over to half-hourly
data. The steps are:

- DNO has the role of UMSO and creates inventory for supply.
- Meter Operator has the role of Meter Administrator and creates the HH data.
- Data Collector distributes the HH data in the normal way.

So the way forward was clear, we asked the data collector to provide HH data for
all the unmetered supplies so that we could download it automatically in the
same way as for normal HH supplies. I modified Chellow to say that if an
unmetered supply had HH data channels, then HH data should be used instead of
going by the connection agreement annual kWh. Following the change I ran the
bill check again:

![Screenshot Bill Check Correct](chellow_bill_check_correct.png)

Good, so now the virtual bill created by Chellow agrees with the actual bill,
but why is the kWh zero? The supplier was very helpful and explained that the
kWh for each half-hour is calculated, and then rounded down, and for this supply
it meant that every half-hour was zero.

See you next time! ✨
