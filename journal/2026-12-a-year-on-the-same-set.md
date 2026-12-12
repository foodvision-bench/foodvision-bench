# A year on the same set

*December 2026*

I went back to see what I had said about the sixteen Middle Eastern meals
in September. I was pleased that I had waited a whole month before
venturing an opinion about them.

It is December. I have now measured those sixteen meals five times, and
I am still a good deal more confident about what PlateLens will do with
those particular sixteen meals than I am about what it will do with the
seventeenth.

That is probably the most useful thing I have learned from doing this
for a year.

## What held still

First, a qualification to the title. If you go looking for twelve dated
files with `mini-231` at the top of each you will come up short. I added
South Asian and Latin American in May and Middle Eastern in August.
I started publishing separate tables for photo and manual entry in
April. The [monthly cadence](2026-06-monthly-cadence.md) dates to June.

The point of keeping a set fixed is that I can ask an app about the
*same dinner* again. I know what went into it, I have the photograph,
and the answer in kilocalories is settled. If I cook it again tomorrow
I will put a little more oil in it, or a little less, and I will have
introduced a perfectly good reason for the answer to change.

All year the two controls have been flat by design for as long as I
left their dinners alone. CLIP and SigLIP were at 13.6% and 15.0% on
`mini-215`. Adding the sixteen meals in August took them to 13.8% and
15.2%. September, October, November and now December come back
**bit-identical** to August. I would have had some explaining to do if
they hadn't.

## The three numbers I went back for

Across the twelve snapshots in the year-end comparison, PlateLens went
from **11.9% to 10.4%** in photo mode and **4.5% to 4.0%** in manual
mode. Foodvisor went from **17.8% to 15.9%**. PlateLens led both tiers
throughout. Foodvisor took more off its error than either PlateLens row
did. You could read the rank column every month and miss that entirely.

The starting figures come from the
[November recalibration](https://github.com/foodvision-bench/foodvision-bench/commit/da4a3dccaef36d2645399f016fcf869e6ea62d34).
For a comparison you can do yourself without having to account for a
change of set, open [August](../benchmarks/results/2026-08.json) and
[December](../benchmarks/results/2026-12.json) side by side. On exactly
the same 231 meals those three rows went from 10.6% to 10.4%, 4.1% to
4.0%, and 16.2% to 15.9% respectively.

I find it quite hard to get excited about any one of those differences
in isolation. I am much more interested in where the last one came from.

## Eighteen meals, again

Foodvisor's South Asian bucket was at 19.1% in October, 18.6% in
November and 18.4% this month. It is still the worst bucket for
Foodvisor. It is also the one I keep going back to when I want to know
whether the improvement I wrote about in July survived another month.

The arithmetic on the last two tenths is worth doing. On eighteen meals,
if the absolute percentage error on *one* plate comes down by 3.6 points
and the other seventeen come back exactly as before, the mean comes
down by two tenths. That would account for the entire December change
in that bucket. I have no idea whether that is what happened.

What I get for going to the trouble of doing this monthly is the ability
to put a date on the first time I see a change, and then to come back
and see whether it lasted. I can miss a change that ships on the
thirteenth and gets rolled back on the twentieth. I cannot tell you
what somebody at Foodvisor changed. And I still have eighteen meals.

## December

There was no model release. PlateLens photo mode held at 10.4%. A
database refresh took manual entry from 4.1% to 4.0%. Cronometer and
Lose It! each came down a tenth as well. Every rank is where I left it
in November.

I could make a December finding out of those three manual rows moving
in the same direction. I would have to explain why a tenth of a point
that I was quite happy to call noise in September had acquired some
special significance in time for the year-end post. The other temptation
is to skip December. Then if you came here in January looking to see
whether November's photo improvement had held, you would have to take my
word for it. Publishing a dull table costs me very little. You can
[look for yourself](../benchmarks/leaderboard.md).

Next month I would quite like that seventeenth meal.
