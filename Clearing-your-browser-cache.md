Is something not working right in the Home Assistant frontend?

Did you update a card from HACS but the new features still don't work?

Chances are (9/10) that your browser is displaying an old version from its cache.


# Clearing your cache

Clearing your cache is HARD. See below for why.

Here's some tricks that seem to work in several situations as of 2022-09-06, at least momentarily.
It's quite possible that the next time you request the same page, you get an older cached version again.

### Desktop Google Chrome 
- Navigate to the page
- Press F12 to open the chrome developers console
- Right click the refresh button to the left of the address bar (not in the developers console, but it needs to be open for this to work)
- Select the bottom option to clear the cache and perform a hard refresh

### Desktop Microsoft Edge
- Navigate to the page
- Press F12 to open the developers console
- Right click the refresh button to the left of the address bar (not in the developers console, but it needs to be open for this to work)
- Select the bottom option to clear the cache and perform a hard refresh

### Desktop Safari
- Navigate to the page
- Press Option+Cmd+E to clear the cache
- Press Cmd+R to reload the page

### Mobile Safari
- Jobs help you

### Home Assistant Companion App iOS
- Go to Home Assistant Settings
- Select Companion App (near the bottom)
- Select Debugging (at the bottom)
- Tap Reset Frontend Cache

### Home Assistant Companion App Android (unconfirmed)
- Force close the app
- Reopen the app

---
\
&nbsp;

# What is a cache?
The internet is full of repeated stuff. And I don't just mean everyone posting the same false information on facebook all the time. I mean things like code.

Take what's probably one of the cleanest pages on the internet right now: [https://www.google.com](https://www.google.com)

That's a header, a footer, a logo, a text field and two buttons.
Each time you open that, your browser loads over 900 kB of data from 40-something different files!
900 kB doesn't sound like much, but also consider that there's 5.6 BILLION google searches made every day. That's 5.04 petabytes of data and would be enough for bringing large chunks of the internet to a crawl with trafic congestion.

Luckily, most of that data is actually the same every time. And your browser realizes this. Therefore it won't request all 900 kB from google every time, but only about 74 kB or so which contains stuff that's actually changing. The rest will only be requested once and then stored in the **browser cache** and reused the next time.

So, that brings us down to 414 terrabytes daily. That's... still a lot...

Ok, maybe all of those 74 kb DO need to change every day, but do they need to change between every single search? Maybe once per second is enough? There's 63 thousand google searches done every second. So if new data could be sent once every second instead that'd be 4,6 gb - per second, but at least much more manageable. Unfortunately not all of those 63000 searches are made by you from your browser [citation needed], so where should it be cached?

The answer is everywhere. Every time the google servers send out new data it's given an expiry date and is stored in every machine it passes.
When you request the google homepage your browser asks your computer for the data, which asks your router, which asks your modem which asks your ISPs closet router, which asks another router, which asks... and so on. The first machine in that line which has data cached that's recent enough will break the chain and reply. And every machine that asked it will cache the data given.

Without this, the entire internet would grind to a halt in a fraction of a second - no doubt. But that's also why it's really really HARD to make sure you get the *absolutely 100% latest* information.

It's caches all the way down.
