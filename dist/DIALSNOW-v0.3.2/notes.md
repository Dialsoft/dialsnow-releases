
> The starfield stays up until a key is pressed, unless the sysop sets a limit

Changed
- The screen saver and /AFK no longer end by themselves, so the BBS doesn't
  log those callers off for being idle. Version 0.3.1 ended them after 15
  minutes and an hour.
- Sysops who do want idle callers logged off can set a limit in minutes:
  `/SNOW SET IDLEMAX 15` for the screen saver, `/SNOW SET AFKMAX 60` for /AFK.
  0 is no limit, and that is how it comes now.

Updating from 0.3.1: Setup turns the old limits of 15 and 60 off. Another
number you set yourself is kept.

