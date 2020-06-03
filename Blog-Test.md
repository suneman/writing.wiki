# Escape from Covid island
## Online gaming as a getaway from the pandemic

The last few months of social-distancing have forced all of us to escape from the self-isolation caused by the COVID-19 pandemic by finding new and innovative ways of gathering and socialising: [singing with your neighbours from the balcony](https://www.theguardian.com/world/2020/mar/14/italians-sing-patriotic-songs-from-their-balconies-during-coronavirus-lockdown), [hugging through plastic drop clothes](https://abcnews.go.com/International/photos/coronavirus-outbreak-sparks-global-health-emergency-68676204/image-70870500), and [throwing online parties to celebrate your birthday](https://www.nytimes.com/2020/04/15/style/self-care/birthday-party-coronavirus-online-zoom.html). Among all the activities that one can perform at home while staying away from others, one stands out: **online gaming**. 

The COVID-19 epidemic is an extraordinary moment for games, which have become more popular than ever before as people are turning to both new and familiar games to make up for the loss of physical activity and interaction that self-isolation is causing.

![png](https://raw.githubusercontent.com/SocialComplexityLab/writing/master/images/output_5_0.png?token=AHM64PIY5ZWTPU4LYTBZTAK64ETRO)

Even the World Health Organization (WHO) has teamed up with the gaming industry and started the promotional campaign [#PlayApartTogether](https://womenlovetech.com/gaming-industry-launches-playaparttogether-in-fight-against-covid-19/) in an effort to nudge people to stay at home and incorporate WHO information about COVID-19 into online games and platforms. This is a strong signal from the WHO, an organization which just last year included [gaming disorder](https://www.who.int/news-room/q-a-detail/gaming-disorder) in the 11th Revision of the International Classification of Diseases. 

The gaming industry has registered a staggering boost in online activity of players from all over the world. Let's start with taking some overall stats documenting this surge:
1. In the United States, reports claimed a [75% increase in gaming usage](https://www.hollywoodreporter.com/news/gaming-usage-up-75-percent-coronavirus-outbreak-verizon-reports-1285140) during the coronavirus outbreak;
2. Italy has registered a 70% increase in internet use, credited to online gaming and especially to [Fortnite and Call of Duty](https://www.forbes.com/sites/paultassi/2020/03/13/fortnite-and-call-of-duty-straining-italian-internet-as-coronavirus-keeps-kids-home/#155e144d357e);
3. Call of Duty: Warzone has surpassed [30 million players](https://www.forbes.com/sites/erikkain/2020/03/20/as-social-distancing-intensifies-call-of-duty-warzone-crosses-30-million-players/#57ece77d1a3d) after just ten days from its release, partially because of the measures put in place to fight the COVID-19 pandemic;
4. The gaming platform Steam [smashed the 20 million concurrent users barrier on March 15th](https://www.theverge.com/2020/3/16/21181272/steam-concurrent-user-record-set-cs-go) with 20.3M users active on the platform and 6.4M players in-game.

In this post we'll focus on Steam, which is the perfect place for a bit of data-powered analyses of gaming patterns thanks to its [open API](https://developer.valvesoftware.com/wiki/Steam_Web_API), the always [up-to-date news](https://store.steampowered.com/news/) of its games, and [third-party tools](https://steamdb.info/) tracking the activity of its users online. So let's take a look at what happened during the lockdown and identify which games drove the boost of activity.

## Steam on the rise

The Steam Database reported breakign the all-time record of users online on March, 15th and credited this unprecedented achievement to the COVID-19 lockdown. 

![png](output_9_0.png)

Over that weekend, there were no special Steam releases. Thus, the spike in the number of concurrent users on the platform was most likely due to people stayng at home, social-distancing and following quarantine guidelines. 

Let's have a close look at what happened that weekend. The rise in concurrent users actually started before the weekend, as levels on Friday, 13th were already above the average for a weekday. This phenomenon became clear on March, 14th, when the number of users on Steam and in-game went beyond 19.7M and 6.2M respectively. As we can see from the figure below, this was not a one-time event! The number of concurrent users both on Steam and In-Game kept increasing in the whole month following March, 14th.

![png](output_11_0.png)

Not only these numbers increased of about 30% in this period of time, but also the discrepancy between the number of concurrent users during weekdays and weekends has shrinked. The number of concurrent users on Steam before March, 14th was consistently about 13.4% more during weekends than weekdays. This difference leveled out in just a month after March, 14th, reaching a 0.7% users more during weekends, and especially till the end of May, when the difference became subtle: just 0.04% users more during the weekends.

![png](output_13_0.png)

This distinction is not as dramatic when considering the number of In-Game users, whose difference between weekdays and weekend only decreased from 21.8% to 12%. This is presumably another effect of lockdown policies and specifically of smart working. With more people working from home, it is easier to surf webpages and keep them open while working. However, it is hard to work and actively playing a game at the same time. Thus, the difference most likely depends on people that during the lockdown are working less or not working at all, while the rest of them are able to play during their free time.

![png](output_15_0.png)

## Life is slowly going back to normal

How did people behave before and after Easter (when many countries set in place new policies to start the re-opening phase)? We can understand how the number of users both on Steam and In-Game is evolving over time, by computing their percentual change relative to a baseline (figure below). We considered data about concurrent users in the month before March, 14th, to compute the average number of user per day of the week and use it as a baseline. The platform recorded a growth in the number of users both on Steam and In-Game which settled in mid April above 40%. This trend started to slowly decrease after Easter, especially when considering In-Game users that have now reached back values close to March 14th. 

![png](output_17_0.png)

The percentual change of In-Game users reached a peak on Monday, April 13th, probably driven by Easter holidays taking place especially in Western countries. By taking a closer look to the graph, we can detect another peak on Saturday, April 4th of about 39.8% more In-Game users, in comparison to an average of 25% more up until that day. We will have a more detailed inspection at what is driving this surge in concurrent users in the following of this post. Stay tuned!

## What games are players attracted to?

At first glance, if we just take into account the absolute values of users online the most popular games are also the one attracting more players during the lockdown. Players indeed mostly stucked to old favorites: Counter-Strike: Global Offensive (CS:GO) hit an all-time peak of 1,024,845 simultaneous players and became the most popular game over the weekend of March 14th-15th, while Dota 2 and PLAYERUNKNOWN'S BATTLEGROUNDS (PUBG) followed with 701,632 and 515,050 players respectively.

![png](output_21_0.png)

As a matter of fact, among the thousands of games that Steam has, just a handful of them brings so many concurrent players In-Game. The top 10 popular games on the platform account for more than 50% of all daily concurrent users, with CS:GO, Dota 2, and PUBG reaching 37.5% alone!

![png](output_23_0.png)

But, what is really driving the change in the activity of users on Steam? If we take into account the number of players relative to each game the resulting picture is a quite different. Indeed, not all games registered and increase in the number of players, with some of them actually having a decrease. This is the case of PUBG, that, despite being the third game in the ranking and accounting for 9.7% of all gamers on Steam, reached -1.7% of concurrent users in the month after March 14th.

Let's have a look at the top 50 popular games on Steam and at the percentual difference of their average number of In-Game users between the months before and after March, 14th (figure below). Clearly, the effect of the lockdown was heterogeneous. There are both games that are drastically increasing their concurrent players, such as Stellaris and Football Manager 2020 with 207% and 103.9% more users than before, down to games that faced a loss of more than 10% of users, such as Monster Hunter: World and Red Dead Redemption 2.

![png](output_26_0.png)

Are you wondering whether the postponing of the football season has brought all sport aficionados to play Football Manager 2020? We did as well, but unfortunately the short answer is: not really. The lockdown had partial influence on Football Manager 2020, however it is not the main reason why more and more people played it after March, 14th. This is also true for other games in the ranking. Let's observe as an example those games that gained the highest relative difference: Stellaris, Football Manager 2020, and Cities: Skylines (figure below). 

![png](output_28_0.png)

**Stellaris** more than doubled its players on March 17th followed by another growth after May 12th. This changes were actually driven by:
1. the release of [Stellaris - Federations and the free 2.6.0 "Verne" update](https://steamcommunity.com/games/281990/announcements/detail/2701536662568287291) on March 17th;
2. the release of Stellaris [2.7 Anniversary Patch](https://steamcommunity.com/games/281990/announcements/detail/2175746291898008198).

**Football Manager 2020** experienced a huge increase in concurrent users on March 18th that lasted until April 1st, and indeed March 18th was the start of a full [free week](https://steamcommunity.com/games/1100600/announcements/detail/3221702421026099937) that have been then extended till April, 1st. In this case however, concurrent players started to increase around March, 14th and the numbers after the free period kept being high. Probably these smaller effects are indeed due to the lockdown.

The same happened to **Cities: Skylines**, which started to slightly increase in the second half of March; an increase in concurrent players that has then been boosted on March 26th. This game has indeed been [free from March 26th to March 30th](https://steamcommunity.com/games/255710/announcements/detail/2086796394489969938).

These addictional factors, e.g., patch releases, events, etc. make it difficult to disentangle the real impact of the lockdown on these games. Thus, we cross-checked the news published on [Steampowered](store.steampowered.com/news) with the dates in which the games in our ranking had seen a change in their number of concurrent users to detect the subset that actually had a change with no apparent reason. Here below, you can find the updated list of games and the respective relative difference.

![png](output_31_0.png)

Intrestingly, the most popular games such as CS:GO and Dota 2 are not the one having experienced the highest players' turnout. At the top of the ranking reaching more than 60% increase in players are: Age of Empires II, the old favuorite Counter-Strike, Sid Meier's Civilization (V and VI), and Terraria. Note that three of them are actually strategy games based on creating a civilization or an empire.

## Is the lockdown effect long-lasting?

Despite lockdown policies are still enforced all over the world, many countries had taken steps to relax them in the last month. With life slowly going back to normal, and the overall numbers of concurrent players going down daily, is there any game that is going to experience a long-lasting effect of the lockdown and be able to avoid players' churn? We can explore this by computing the percentual difference between the month after Easter and the baseline previously computed (figure below in light blue).

![png](output_35_0.png)

The majority of games in our list had indeed faced players' churn, with some currently being back to baseline levels, e.g., Stardew Valley and Football Manager 2019. Few others experienced instead a gain in concurrent players even higher than in the month after March, 14th. In particular, Terraria, PAYDAY2, and Total War: WARHAMMER II were those with the highest gain. Let's have a look at what happened to these three games: we found that some major events recently occurred for these games. We marked these moments in grey in the figure below.

![png](output_37_0.png)

**Terraria**, whose number of players kept increasing during the lockdown, had a final major burst on May, 16th, the day in which [The End of the Journey](https://steamcommunity.com/games/105600/announcements/detail/2205019689483623800) was released. This main update marks the beginning of the final chapter of Terraria and understandably catched so much the attention of players that their number on the release date quintupled!

**Total War: WARHAMMER II** had a first jump in concurrent players on the weekend following Easter (April, 17th-19th) and it indeed went [free on that weekend](https://steamcommunity.com/games/594570/announcements/detail/4325087404599258575). A second burst in players occurred on May, 21st, when [The Warden & The Paunch](https://steamcommunity.com/games/594570/announcements/detail/2172369859084179358) was released. 

**PAYDAY 2** has seen a rise in players during the lockdown period. This rise was then followed by a new increase in the number of players following April, 28th-29th. On these two dates the [update 199.3](https://steamcommunity.com/games/218620/announcements/detail/2197137123022851331) was released followed by a [Steam sale](https://steamcommunity.com/games/218620/announcements/detail/2198263655981661117) with discounts up to 80%.

## Outliers to outline

### The phantom game

Did you notice something weird in the top 50 popular games? Maybe a game you didn't even know existed? You are not alone! While examining the ranking of the top 50 games and their percentual chenge in the number of users we discovered that Spacewar, a seemingly ancient game, had reached more than 40% increase in concurrent users.

![png](output_42_0.png)

Spacewar had a boost in its number of users starting from March, 14th, that is still above baseline levels up-to-date. At a first glance Spacewar seems just like all the other games. However, we were interested in understanding how could it be possible that such a simple and outdated game would achieve a bigger gain than CS:GO.

![png](output_44_0.png)

This is what we found out:

*"Spacewar was one of the first multiplayer games ever made. [...] It started out as an example for developers using Steam’s SDK, but it has ended up with a far more nefarious purpose."* [(source)](https://www.rockpapershotgun.com/2019/11/19/spacewar-why-a-hidden-ancient-game-keeps-showing-in-steams-most-played-games/)

In short, the game, that was meant to be a tool for developers to understand the Steamworks API and its aspects, is now a hidden door used by pirated games with the only goal of getting onto Steam. This is done by using the Spacewar's app identifier to cover a different game.

### Everybody In-Game on April 4th

As we previously noticed, Steam reached its all time record of concurrent players on April 4th with more than 8.1M players In-Game at the same time. What happened that day that brought so many players on the platform? Different things were actually going on in parallel that day. By investigating what happened in our list of top popular games, we identified many that had a boost or spike in their number of players. Among these we find Don't Starve Together, Wall Paper Engine, and in particular Human: Fall Flat and PUBG. We are especially interested in PUBG, because as we have seen its players account for about 9.7% of In-Game users on Steam. As shown in the figure below, PUBG had a striking peak on April, 4th, reaching 925.699 concurrent users, an achievement that was published on the [official community page](https://forums.pubg.com/topic/401699-player-count-at-900k-release-ranking-now-or-never/).

![png](output_48_0.png)

Many players wondered what happened that day and whether they had missed something. We went further and tried to find main events that occurred that day to try to shed some light on what happened.

![png](output_50_0.png)

The first reason that could have explained this sudden burst in the activity of gamers is related to the [Fantasy Battle Royale](https://www.pubg.com/2020/03/31/fantasy-battle-royale/) event that PUBG run in the week from April, 1st to April, 7th. However, this does not explain why April, 4th was the only day in which the number of users skyrocketed. A second, and most likely, explanation could be related to the decision of some gaming companies, including Tencent, with Call of Duty: Mobile and PUBG Mobile, to pause access to their servers for a whole day beginning at midnight on that day. The server shutdown of PUBG Mobile affected regions including mainland China, Hong Kong, Macao and Taiwan and was due to the Chinese government decision to include a [shutdown of mobile game servers](https://www.hollywoodreporter.com/news/chinas-mobile-game-servers-shutter-24-hours-coronavirus-memorial-1288471) in its national mourning day. As [BBC reported](https://www.bbc.com/news/world-asia-china-52162004): on April, 4th "China has mourned the victims of the coronavirus outbreak by observing a three-minute silence, bringing the nation to a halt". With PUBG Mobile on hold, many gamers probably moved on platforms such as Steam to keep playing.

## How did gaming companies react to COVID-19?

Overall, we have seen that the lockdown and social-distancing have been a powerful incentive for people all over the world to play, thus starting a bright period for gaming companies that also received support by organizations such as WHO. Gaming companies moved along and reacted in different ways while being under the spotlight. We have seen that some of them exploited this moment to acquire a even bigger audience, through incentives such as new patch releases and periods of time in which their games were free to use. Sports Interactive, for instance, not only gave Football Manager 2020 for free for a week, but ended also to subsequently extend this period. Other gaming companies put their efforts in strengthening their online communities and run COVID-19 fundraiser campaigns inside their games. For instance, this was the case for: 
1. Humble Bundle, which [raised over 6.5million dollars for coronavirus relief](https://www.nme.com/en_au/news/gaming-news/humble-bundle-raises-over-6-5million-for-coronavirus-relief-2654352);
2. Paradox Interactive, which run a [COVID-19 Response Fundraiser](https://store.steampowered.com/newshub/app/255710/view/2086796394507092200) between March, 31st and April, 3rd;
3. SCS Software, which launched the [#TruckAtHome Event](https://store.steampowered.com/newshub/app/227300/view/2082292794877847420) in Euro Truck Simulator 2.

Finally, some games were used to help other industries and boost participation online. Among them, Fortnite led its biggest event ever on April 23rd, when more than 12 million players of the battle-royale video game put down their guns to attend to [Travis Scott's concert](https://www.wired.com/story/fortnite-travis-scott-party-royale-third-place/). Here, the [full event video](https://www.youtube.com/watch?time_continue=2&v=wYeFAlVC8qU&feature=emb_title) if you missed it!

## It's all fun and games until someone loses an eye

Unfortunally, it is not all good news. Despite WHO endorsed gaiming as an alternative to being social while social-distancing with #PlayApartTogether, some issues related to this boost in the gaiming activity have already arised. It has been [reported](https://www.dr.dk/sporten/oevrig/spillerforening-raaber-vagt-i-gevaer-stress-er-et-stigende-problem-i-counter-strike) that a growing number of Counter-Strike players are experiencing stress-related problems and that 

*"[...] a total of three players have decided to take a break from their respective teams. The two Danes Markus Kjærbye from North and Lukas Rossander from Astralis and Swedish Olof Kajbjer Gustafsson from Faze Clan."*

Markus Kjærbye and Lukas Rossander explained on Twitter that, in the last three months, they had experienced symptoms of stress and burnout.

![png](output_54_0.png)

![png](output_55_0.png)

The Counter-Strike Professional Players Association (CSPPA) had indeed reported that the association is being approached by players who have symptoms of stress, anxiety, depression, sleep problems and addiction problems. CSPPA will reach out specifically CS:GO teams to put in action a plan to cope with this issue. In the meantime, all amateurs will have to keep this in mind and start to reclaim their offline lives, equipped with face masks of course!
