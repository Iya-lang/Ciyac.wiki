When you are a maintainer or even admin, you shouldn't just randomly click-post a version like that. You will have to follow some specific requirements on versioning.

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/3ae27c46-7f48-4d1b-948f-514838a2f0c5" />

# How do I make a release right?
As I said, you don't just post the release right away following the numerical order of the decimals. What I mean is using something like:
`0.0.1 -> 0.0.2 -> 0.0.3 -> 0.0.4 -> 0.0.5 -> 0.0.6 -> 0.0.7 -> 0.0.8 -> 0.0.9 -> 0.1.0`

When you do that style, it's kinda confusing to look but it's more common sense. Haven't you noticed some popular software versions reaching something like `v1.90.15`? They actually use a software versioning rule called **Semantic Versioning**. Some software uses the date or labels like `-alpha` though.

## Using Semantic Versioning
To use this method, you change some specific digits on the release.

**Note:** You only use 3 digits for the version.
_______________________________________________
If you made patches or just fixed a bug, you update the very last digit of the version.
Ex.: `0.0.1` turns into `0.0.2` after fixing a bug

________________________________________________

On the other hand, when you made a new feature, update the middle digit of the version.
For example, the version `0.0.1` turns into `0.1.0` because of the feature
**Note:** When you add a new feature, you update the middle digit right? You actually also make the last digit a whole `0`
_________________________________________________

For major changes that break the current programs that is based on the previous version.
Don't understand? Let's say that a script is using the old current keyword to output something (out) but you changed it into `say` so the script doesn't work anymore.
Then you change the very first digit and change all of the other digits into `0`

# Why this kind of versioning?
I chose to use this kind of versioning since the change could be recognizable instantly. If you look at the version `v0.1.0` and the program is using that "common-sense" method, you'll have to browse the releases and look for a description to see what changed. In this method, instead of looking to the releases page, you just instantly know what changed.

# The most preferred release:
It may depend on what you wanted or needed, but it's really divided now, as one of the contributors wanted a rolling release (or Nguyễn Phước Thành Lâm, username: phuocthanhlamnguyen-gif), but the author of this repo (johnryzon123) wanted a stable release. If you want to participate, here's the
place for you to vote: #23 

Author of this page: Johnryzon Z. Abejero (johnryzon123)