## Introduction

Welcome to machineGun!

A subpercentage trading strategy that focuses on constant accumulation to lower overall Unit Cost. Here in v5 we now have over 35 protection mechanisms that help us determine the best times to invest in and exit from markets.

Compared to previous versions, this is a monumental leap, and v5 considers a plethora of market data before it does anything. At times it might not buy or sell, because all the conditions for either of these situations haven't been met.

You can breathe easy knowing it is constantly analyzing the markets across multiple time frames and changing its behavior, expectations, and risk tolerances with every update from your exchange.

Here in v5 we automatically manage over 150 settings inside Gunbot for you, with 100+ of those being unique to machineGun. We have spent countless hours back testing & improving the defaults and feel 99% of users should never need to change a thing.

Though if you’re one that loves to tinker then prepare for joy, all of these are completely open for you to change and customize as you see fit!

One of the our favorite new features in this version is the One & Done Automatic Setup!

The only thing a user needs to do before they can start trading is go to the settings menu, click Automatic Management, and input how much they’d like to invest, in totality, on the pair inside the “Investment Level” box.

That’s it, you’re done!! Instant high-end subpercentage trading that has spent years in development is now ready and at your fingertips! Save your changes and press start trading! 

Now when you pull up your charts screen, you’ll see our new overlay and if you pull out the right-side menu, you’ll see our entire custom user interface. It contains every bit of information you need to know to determine exactly what the bot is thinking and how your investment is doing.

We literally could not make it any easier for people to operate machineGun. Thank you for coming along on this journey with us! We really hope you enjoy the dichotomy of the effortless setup and it's ease of use when compared to the extensive complexity of the underlying algorithm. 

Here's to guidance, wealth, & success! Welcome to machineGun! Keep calm & Gunbot!

***


## Table Of Contents
1. [Documentation Version](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#documentation-version)
1. [Understanding the User Interface](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#understanding-the-user-interface)
1. [Understanding Stage & Phase Logic](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#understanding-stage--phase-logic)
1. [Understanding Risk Reward Scenarios](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#understanding-risk-reward-scenarios)
1. [Understanding Operation Modes](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#understanding-operation-modes)
1. [Understanding Buy Chain Logic](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#understanding-buy-chain-logic)
1. [Understanding Sell Chain Logic](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#understanding-sell-chain-logic)
1. [Understanding Pair Cycling Times](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#understanding-pair-cycling-times)
1. [Understanding Technical Analysis Periods](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#understanding-technical-analysis-periods)
1. [Understanding Minimum Volume to Sell](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#understanding-minimum-volume-to-sell)
1. [Understanding the Settings Menu](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#understanding-the-settings-menu)
1. [Settings: Automatic Management](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#settings-automatic-management)
1. [Settings: General Management](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#settings-general-management)
1. [Settings: Risk Management](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#settings-risk-management)
1. [Settings: Mode Management](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#settings-mode-management)
1. [Settings: Artillery Management](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#settings-artillery-management)
1. [Settings: Sniper Management](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#settings-sniper-management)
1. [Settings: Flood Management](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#settings-flood-management)
1. [Settings: Waterfall Management](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#settings-waterfall-management)
1. [Settings: River Management](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#settings-river-management)
1. [Settings: Climb Management](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#settings-climb-management)
1. [Settings: Freefall Management](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#settings-freefall-management)
1. [Settings: Unit Cost Management](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#settings-unit-cost-management)
1. [Settings: Oscillator Management](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#settings-oscillator-management)
1. [Settings: MVTS Management](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#settings-mvts-management)
1. [Settings: Automated Internals](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#settings-automated-internals)


***


## Documentation Version


*  Current machineGun Version: **5.3.7**
*  Technical Manual Version: **5.3.X**
*  Status: **Out Of Date**

**Update Note:** As of 7/18/2024 @ 11:30AM (MST) this is actively being worked on. Thank you for your patience! :D  


***


## Understanding the User Interface

machineGun's custom user interface is split into two parts. The chart screen overlay and the right-side pullout menu.

Starting with the overlay you'll see a line generated on the screen that reads:

```
Stage # | Phase # | TL # | B X | S X | A X
```

As the section after this one goes into great detail over, the first two are you current Stage & Phase your investment is in.

Next is the current Trading Limit it's arrived at after all the technical analysis has been completed. It's completely normal for this number to jump around a lot, there is over 20 different amounts it's considering at any given time. 

Next is a quick breakdown of the basics, letting you know if the bot is currently:

Buying | Selling | Artillery (active bull or dip)

Most the time these will read a "Red X" meaning No. That's okay, the bot is constantly doing analysis, it's not always buying or selling if conditions aren't perfect. Though when that happens, you'll see a "Green Checkmark" meaning Yes! And that means it's in the process of actively trying to trade.

Then every once in a while, you'll see that checkmark light up for Artillery meaning it's detecting a Dip or a Bull run situation. In either case you'll see your Trading Limit (to the left) change accordingly depending on which out of three scenarios its detected. Don't panic if it's making large trades during these times, it's picking up really good profit while it can.

Next on the screen is a line we generate that will read "Risk Avg". This is a form of technical analyst we do on closing prices with the line representing the average price relevant to recent history. You can use this information in many different ways, as we do throughout the strategy. Though it's nice to be able to glance at the screen and see what the average is verse the live market.

The green line you see on your screen marks Unit Cost, this is very important to understand because this is the line at which when you add everything you've purchased together, including trading fees, that you'd cross into profits.

Another line you'll occasionally see is the "River Avg" line, this is a form of technical analyst we do to detect short term bear markets. If you see the charts cross this line, it's going to stop accumulating until it's back above it. This helps ride markets down until it's safe to invest again.

Then, a much more extreme version of this, "Freefall Avg" is another line you might come across in your journeys as a trader. This detects when the market is crashing and halts accumulation upon crossing. This is a much more rapid response protection compared to the above and the two work well together.

Now if you look on the bottom right side of your chart screen, you'll see a blue tab with a black arrow pointing left on it. If you click that you'll expand the pullout menu which contains all the data you'd need to know exactly what machineGun is thinking.

This will start with the pair you're trading, your current distance from Unit Cost (ROE), exactly what Unit Cost is, and your current bag value in Base.

If you continue down, you'll see "Machine Gun" and what version you're running, both in white text. Below this is a basic overview of the pairs financial information. How much profit it's earned, volume generated, number of trading days, as well how many orders it's fired. Not just overall but split into buys and sells as well.

Next you'll see another white text section header called "Overview". This is a block containing a lot of data, some the same from the overlay UI we discussed above. These include what mode the bot is currently in, if a Climb has been found, and which; Capital Stage, Trade Phase, & Risk Reward Scenario the bot is currently in.

You can also find the current: Risk Average, Risk Tuning, Trading Limit, Artillery Status, & Artillery Trading Limit values here. Further information on all of these settings can be found below so don't panic if you just started out.

Below this, once again in white, you'll see "Core Overrides" which is the very heart of machineGun. This is telling you exactly what machineGun is doing, live, at all times.

You can see "BUY_ENABLED", "SELL_ENABLED", & "FOREVER_BAGS". They'll have either a "Red X" meaning no, or a "Green Checkmark" meaning yes. 

It is okay that all of them are disabled at once, this is common. This just means out of all the analysis its doing, conditions are not favorable for buying or selling, and is in a holding is best situation.

You can also see when it's transitioning between Modes as Forever Bags will sometimes be on and sometimes be off, depending on what type of exits it's trying to make.

Below this, we have another section, labelled in white, "Buy Conditions". Now this is very important, below this are twelve different conditions that need to be met before BUY_ENABLED can be set true.

These include the: KVO, CMO, SMIIO Signal, SMIIO/SMIEO, Waterfall, Flood, River, Freefall, UnitCost, Cash, Cooldown, & Last Order protection mechanisms.

If you see a "Green Light", then the live markets are currently passing this form of technical analysis.

If you see an "Orange Light", then Antilag, another form of protection that double checks other protections is active and overriding the original results. It works the same as a Green Light.

If you see a "Red Crossed Out Circle", then the markets are not passing analysis, and BUY_ENABLED will stay false.

To make this drop dead simple, you can look at this section of the UI, and if it's all lights you're good to go and the bot is now actively looking to purchase.

Below this, once again labelled in white, "Sell Conditions". These work exactly the same as the above, just for exiting the market.

These include the: SMIIO/SMIEO, CMO, KVO, UnitCost, Waterfall, Flood, Bull Artillery, Wick Sniper, & Last Order protection mechanisms.

The only difference this time being a special case for the Wick Sniper feature. When it turns on, SELL_ENABLED will be true regardless of every other protection except Unit Cost & Gain.

This does not influence the ability to turn "SELL_ENABLED" on when it comes to the other protections. If they're all Green Lights then you're good to go regardless of Wick Sniper's status.

Below this, the final section, as always, marked in white text, "Indicators". This section is the raw data from different indicators we're using at different points in our technical analysis.

They're mainly for us while developing but we thought all the data should be in the hands of the user. So, we've included them at the bottom in case anyone wants to investigate bot behavior on their own.

Also, just a quick note on closing. Sometimes stepGridHybrid will generate another category below the end of our UI. It's not labelled and just has random information in it about internal settings. You can ignore it as it comes and goes.

***


## Understanding Stage & Phase Logic

 This is an extremely important section! This is critical to understanding how machineGun utilizes your Investment Level.

 Let's start with a Capital Stage. This is created by dividing your Investment Level into two 10% sectioned stages, a "Base" and a "Quote". These measure your investment by looking at how much funds you have vs how much quote you have.

 Base & Quote Stages start at 1 and end at 10. If you are between 0-10% invested, you are in Stage 1. If you are 90-100% invested, you are in Stage 10.

 These protect each other by comparing what should be verse what actually is. Example, if your Investment Level is $5000 but you only have $1950 in the account, your Base Stage will be at 7 because you only have 39% of the expected base in your account.

 Meanwhile if you had $1100 of Base invested into Quote, then your Quote Stage would be 3 because you're holding 22% of your Investment Level as a bag.

 Capital Stage is determined by whichever of these two stages is highest or equal. Meaning:

```
 if Base Stage = 4 and Quote Stage = 7, Capital Stage = 7.
 if Base Stage = 9 and Quote Stage = 8, Capital Stage = 9.
```

 This allows for the system to adapt live to withdrawals and deposits. If you need to take Base funds out of the trading account temporarily you can do this, machineGun will adapt by assigning you a new Base Stage as soon as the funds leave the account. Get things straightened out? When you deposit the funds back into the account, it will once again adjust accordingly by changing your Base Stage.

 This works the same way with Quote Stage outside of the fact that the bot will see and react accordingly to manual sells if you were to make them. Meaning the only thing we're really discussing here is if you were to withdrawal quote by transferring it out while the bot is live.

 The same thing will happen with your Quote Stage automatically changing, machineGun can handle this. Though the underlying PNL & Orderbook systems inside Gunbot will become very confused. You absolutely do not want to mess up your orderbooks inside Gunbot. So overall this practice should be avoided at all costs.

 So let's review real quick:

 * moving Base around while live trading is not a problem, things keep working.
 * moving Quote around while live trading is a problem, things stop working.

 Now let's move onto understanding Phases because they're just as important as and work directly with the Capital Stage.

 A Phase is first created by dividing your Investment Level by your Max Buy Count (max steps) which gives you Phase 1.

 Example: Your Investment Level is 2500 and your Minimum Volume to Sell is 1.25, so your Max Buy Count = 2000.

 So, Investment Level (2500) / Max Buy Count (2000) = Phase 1 (1.25)

 Much like Stages, there are also 10 Phases.

 Now that we have Phase 1 determined, we can generate the other Phases on the grounds that:

 Phase 10 Max Buy Count = Phase 1 Max Buy Count / 10

 Phase 1 representing the theoretical maximum possible number of steps you could ever make.
 Phase 10 representing the theoretical fewest possible steps you could ever make before additional order manipulation.

 After Phase 1, each continual Phase represents an additional 10% reduction in maximum steps when compared to Phase 1.
 This translates into an additional 10% increase to your Risk : Reward ratio as measured from Phase 1.

 This concept can be confusing as it's 10% of the starting number of steps, not the current number of steps.

 An easy way to think about this, is that Phase 10 orders will always be worth 10x that of Phase 1 orders.


 Example 1: (Investment Level: 2500, Minimum Volume to Sell: 1.25)
```
 [Phase 1]  = [2000 Steps] = $1.2500 (MVTS)
 [Phase 2]  = [1800 Steps] = $1.3888
 [Phase 3]  = [1600 Steps] = $1.5625
 [Phase 4]  = [1400 Steps] = $1.7857
 [Phase 5]  = [1200 Steps] = $2.0833
 [Phase 6]  = [1000 Steps] = $2.5000
 [Phase 7]  = [ 800 Steps] = $3.1250
 [Phase 8]  = [ 600 Steps] = $4.1666
 [Phase 9]  = [ 400 Steps] = $6.2500
 [Phase 10] = [ 200 Steps] = $12.500
```

 Example 2: (Investment Level: 7500, Minimum Volume to Sell: 3.75)
```
 [Phase 1]  = [2000 Steps] = $3.7500 (MVTS)
 [Phase 2]  = [1800 Steps] = $4.1666
 [Phase 3]  = [1600 Steps] = $4.6875
 [Phase 4]  = [1400 Steps] = $5.3571
 [Phase 5]  = [1200 Steps] = $6.2500
 [Phase 6]  = [1000 Steps] = $7.5000
 [Phase 7]  = [ 800 Steps] = $9.3750
 [Phase 8]  = [ 600 Steps] = $12.500
 [Phase 9]  = [ 400 Steps] = $18.750
 [Phase 10] = [ 200 Steps] = $37.500
```

 Example 3: (Investment Level: 12500, Minimum Volume to Sell: 6.25)
```
 [Phase 1]  = [2000 Steps] = $6.2500 (MVTS)
 [Phase 2]  = [1800 Steps] = $6.9444
 [Phase 3]  = [1600 Steps] = $7.8125
 [Phase 4]  = [1400 Steps] = $8.9285
 [Phase 5]  = [1200 Steps] = $10.416
 [Phase 6]  = [1000 Steps] = $12.500
 [Phase 7]  = [ 800 Steps] = $15.625
 [Phase 8]  = [ 600 Steps] = $20.833
 [Phase 9]  = [ 400 Steps] = $31.250
 [Phase 10] = [ 200 Steps] = $62.500
```

 You can see these all have a Max Buy Count or Max Steps of 2000, even though they're different investment levels trading different pairs with different minimum volumes. 

 Meaning since their Risk Reward Scenarios are all the same, the bot will act the same with each pair in terms of aggression and risk acceptance / tolerance. This is something we'll discuss a lot more in the section below this one. 

 Okay so now you understand how we derive Capital Stage & Phase, here's where things get neat! 

 We assign each Phase to a Capital Stage. This allows us to start with and return to high-risk high reward behavior when the markets are great, we're not bagged, we can afford to ride Unit Cost just printing money.

 Though as our bags start to fill, buying dips, riding downward trends, we slowly decrease how risky we're willing to be by the same 10% steps from before.
```
 [Capital Stage 1]  = [Phase 10]
 [Capital Stage 2]  = [Phase 9]
 [Capital Stage 3]  = [Phase 8]
 [Capital Stage 4]  = [Phase 7]
 [Capital Stage 5]  = [Phase 6]
 [Capital Stage 6]  = [Phase 5]
 [Capital Stage 7]  = [Phase 4]
 [Capital Stage 8]  = [Phase 3]
 [Capital Stage 9]  = [Phase 2]
 [Capital Stage 10] = [Phase 1]
```
 Meaning if you're 35% bagged, you're in Capital Stage 4, meaning you're also in Phase 7. Your access to those very expensive top Phases has been revoked because as per your Risk Reward Scenario, you don't have an appropriate amount of Investment Level remaining to be that risky.

 Here's a more filled in example: (Investment Level: 12500, Minimum Volume to Sell: 6.25)
```
 [Capital Stage 1]  = [Phase 10] = [ 200 Steps] = $62.500 =  0-10%  Invested
 [Capital Stage 2]  = [Phase 9]  = [ 400 Steps] = $31.250 = 10-20%  Invested
 [Capital Stage 3]  = [Phase 8]  = [ 600 Steps] = $20.833 = 20-30%  Invested
 [Capital Stage 4]  = [Phase 7]  = [ 800 Steps] = $15.625 = 30-40%  Invested
 [Capital Stage 5]  = [Phase 6]  = [1000 Steps] = $12.500 = 40-50%  Invested
 [Capital Stage 6]  = [Phase 5]  = [1200 Steps] = $10.416 = 50-60%  Invested
 [Capital Stage 7]  = [Phase 4]  = [1400 Steps] = $8.9285 = 60-70%  Invested
 [Capital Stage 8]  = [Phase 3]  = [1600 Steps] = $7.8125 = 70-80%  Invested
 [Capital Stage 9]  = [Phase 2]  = [1800 Steps] = $6.9444 = 80-90%  Invested
 [Capital Stage 10] = [Phase 1]  = [2000 Steps] = $6.2500 = 90-100% Invested (MVTS)
```
 In this manner, even though we're machineGun and constantly accumulating, we slow burn through your Investment Level by constantly lowering our risk tolerances.

 This means that when the markets are hot, you're utilizing your investment level to the max, making great returns, though the very moment things start to slow down, so do we. 

 Look at the radical jump in Trading Limit from [Capital Stage 1] / [Phase 10] ($62.50) to [Capital Stage 2] / [Phase 9] ($31.25). That's cutting things in half just because we're 10% bagged. 

 This gives us a really good grasp on reality in the subpercentage markets and allows us to protect your Investment Level as we transition the strategy into different modes of operation.

 Now, that's a lot to take in. But wait, there's more! (lolol) So, what we do next is technical analysis via the Chande Momentum Oscillator.

 This allows us to make all 10 Phases selectable any given moment. It's no longer a downward stepping staircase of risk. Meaning with every update of data from the exchange, we now select a phase to push forward in the logic of the bot as appropriately for the current markets.

 This means you could be at [Capital Stage 1] but [Phase 3]. Meaning we didn't value the current markets at [Phase 10] or anything else above [Phase 3]. If we were going to purchase at this moment, it's only worth $7.8125 to us, not $62.50, as it would have previously been before CMO analysis.

 This means that every couple of seconds, as the market changes, our analysis changes with it, and your Trading Limits / Phases will be constantly moving around. This is normal!

 It is extremely difficult to trigger a [Phase 10] order, because if you're going to be spending 10x the money, it better be for a really good reason. Most the time, you will generally accumulate around the middle of the Phases you still have unlocked via Capital Stage.

 The technical analyst done through CMO actually spreads out risk evenly as you lock out Phases via growing Stages. Meaning if you have six phases left, it will treat [Phase 6] as if it was [Phase 10], the previous points of distinction from before have all be evenly distributed amongst the remaining Phases.

 Meaning no matter how many Phases you have left, we're still spending the proper amount at any given time, making sure to capitalize on opportunities as they show up. This means that it's impossible to determine how many actual buys / steps you'll make across your Investment Level, because it's always generated dynamically depending on the live markets.

 Though this is a good thing because now you're spending less when it's not a great deal and you're spending more when it is. This helps lower Unit Cost SIGNIFICANTLY. Meaning we can pull your Unit Cost on investments down much faster than ever before. I cannot express how big of a deal this part of our strategy is alone in increasing profits.

 Now, that's a lot to take in. But wait, there's even more!  (rofl) Next, we do another round of technical analysis, this time via the SMI Ergodic Indicator.

 What we're looking to determine here is when there's a recovery after a dip or bear in the market. Then we assign the highest three Phases you still have access to via Capital Stage, to only be enabled if the markets are actively recovering. 

 What does this do? This means at any time, your top Phases, worth the most amount of your money, are locked out, until a new bottom has been found and things are starting to travel upwards again. This means you cannot spend large sums of money on the way down or in the middle of a drop.

 How does this work with the previous CMO analyst? When Phases are locked, CMO now selects from the remaining ones just the same as if they were locked out via Capital Stage. When the markets recover, these Phases unlock, and CMO addresses having the additional three Phases to work with.

 This is another feature that allows us to drag down Unit Cost like never before! Light accumulation into a dip? You're always spending the most money at the very bottom, which drags Unit Cost down so fast compared to before.

 It's in this manner that machineGun v5 handles your Investment Level. Capital Stage + Phase + Chande Momentum Oscillator + SMI Ergodic Indicator = Current Risk Acceptance & Trading Limit. Updated every 5 seconds.

 Now before I end this section, I want to point out, there is even more going on past this that will determine your final Trading Limit value. Though this is how we interact with it up to this point in the logic.


***


## Understanding Risk Reward Scenarios

machineGun v5 comes with six preset scenarios that let you know roughly, in our opinion, where your investment current lands on the risk : reward ratio scale.

These are measured via the Max Buy Count (steps) available at Minimum Volume To Sell (MVTS) for your particular combination of: Exchange, Pair, & Investment Level. To make this easier for everybody we've converted this into a "Risk Score" system.

You can always check to see what you're currently running by placing your cursor over the "Risk Scenario" section of the right-side pull-out menu interface. The tool tip that pops up will contain not only your Risk Score but all of the relevant information as to how we calculated it.
```
   [- Risk Score -]   [- Risk Scenario -]  [- Risk Assessment -]

    [ 0000 - 1000 ] = [ Aggressive     ] = [ Highest Risk ]
    [ 1000 - 2000 ] = [ Moderate       ] = [ Higher Risk  ]
    [ 2000 - 3000 ] = [ Recommended    ] = [ Standard     ]
    [ 3000 - 5000 ] = [ Conservative 1 ] = [ Low Risk     ]
    [ 5000 - 7500 ] = [ Conservative 2 ] = [ Lower Risk   ]
    [      > 7500 ] = [ Conservative 3 ] = [ Lowest Risk  ]
```
Risk Point = 1x Buy Count (step) @ Minimum Volume to Sell, meaning your pair's current score in reference to the above is:
```
Investment Level / Minimum Volume to Sell = Risk Score
```
As titled, we recommend people generally start with a score of around 2000-3000. This is because if you have less then this, you are moving into increasingly risky behavior from the bot that is not typically advised. 

What does this mean in a practical sense? This means that you're going to spend your investment level much faster and more aggressively the higher in risk you go. Because of this, profits in the short term will be higher because you're swinging much larger trades.

Though your ability to "ride the market" or "ride the wave" is seriously compromised the lower you go with how many steps you're asking to be spread across your investment level. General rule of thumb, lower is not always better. Meaning, high(er) risk reward scenarios != higher profits.

Think about it like your ability to catch longer term market dips. If the market slowly winds down over the span of a week, you want to be able to buy every bit of that dip, because it'll constantly be lowering your overall unit cost.

Then when the markets pop back up, you'll have heavy bags ready for big profits, and be so much closer to unit cost then you were at the beginning of your accumulation.

To do this, you need larger step counts, meaning not trying to make casino money every day is actually the key to better long-term profits as you'll be able to capitalize on longer term market opportunities and trends. 

If you're trying to trade in anything but the day to day, super high risk, super high reward mindset, then lowering your risk will always yield better sustained profits. I cannot stress enough how the lower the risk scenario you can afford to run, generally the better off you will be.

So, unless there's a reason you want to gamble, like it's easier to do this then go to a casino for you, it's important you listen to what we're saying with these risk reward scenario settings.

If you are a whale, you're still going to see returns that blow your mind, while running conservative+ risk scenarios. Because of the size of your investment level, the amount you're throwing down at any given time is enough to more than surpass any traditional investment vehicle while accepting amongst the lowest risks you could ask of the day trading crypto industry.

Though if you're a traditional investor, like myself, who works another job, and doesn't have six+ figures to drop on trading, then we've got you covered too. This is exactly why we automatically place the user in the lowest possible risk they can handle between their; exchange, pair, and investment level.

The idea being, if you turn on a new pair and have say a Risk Score of 1350, then that's the best possible place you can be right now. Is it 2000-3000 as recommended? No, but working with what we have, this is how we can protect you the most while also keeping profits rolling in.

Overtime, with its earnings, you can build the pair up by letting it automatically reinvest profits until you're at a much safer risk scenario. After that you can either continue to lower risk, start taking profits, or open another market by starting an additional pair.

There are ten settings in the Risk Management part of the settings menu. One is Automated Aggression with a default of 100. This is percentage based and anything over 100 can be entered to increase how aggressive and risky the bot is.

If you have a Risk Score of 5500 and wanted more reward by raising your risk acceptance, then you could put Automated Aggression at 200. Now you would have a Risk Score of 2750. You moved from a Risk Scenario of Conservative 2 to Recommended.

Is this the right move? That's up to you personally and how you feel about investing. Any lower than that, I personally am not comfortable with, even though you could set it at 300 and get a Risk Score of 1833, I wouldn't do it. That's just not enough runtime.

But that's the beauty of machineGun, it's fully customizable and you can trade with whatever Risk Scenario you're comfortable with.

Also, inside the Risk Management section is a "Custom Risk" setting where you can enter in the exact Risk Score you're looking for. This is done so if you run the math yourself and know exactly what tolerance you have to risk, you can have machineGun respect it.

It's not a setting for casual users but a lot of fun to play around with in simulator mode if you have access to it. 99% of users will not need to ever use this option and can simply stick with the automatic system between initial placement and modification via Automatic Aggression.


***


## Understanding Operation Modes

 machineGun v5 comes with three different Operational Modes and one Mode Override, that change overall behavior of the bot.

 These include: Moon Mode, DCA Mode, Flipper Mode, & Close Mode Override

 Each fully configurable with its own settings, including the ability to turn modes on and off.

 By default, the bot changes Mode depending on which Capital Stage it's currently in.
```
 [Capital Stages 1 - 2]  = Moon Mode
 [Capital Stages 3 - 5]  = DCA Mode
 [Capital Stages 6 - 10] = Flipper Mode
```
 The only difference is the Override, Close Mode. This occurs whenever we're not in Moon Mode & within X distance of Unit Cost.
```
    [Moon Mode] = UnitCost Protections: True    Forever Bags: True    Partial Exits: True
     [DCA Mode] = UnitCost Protections: True    Forever Bags: False   Partial Exits: True
 [Flipper Mode] = UnitCost Protections: False   Forever Bags: False   Partial Exits: True
   [Close Mode] = UnitCost Protections: True    Forever Bags: False   Partial Exits: False
```
 Each Mode has its own Gain & Risk Tuning settings so you can further modify behavior based on your needs.
```
    [Moon Mode] = Gain: 0.5    Risk Tuning Above: 1.0   Risk Tuning Below: 2  
     [DCA Mode] = Gain: 0.5    Risk Tuning Above: 0.5   Risk Tuning Below: 1.5 
 [Flipper Mode] = Gain: 0.25   Risk Tuning Above: 0.5   Risk Tuning Below: 1  
   [Close Mode] = Gain: 0.75   Distance From Unit Cost: >= -0.5%
```
 As you move in and out of positions, your Operational Mode will change accordingly.

 The overall objective is for Moon Mode to ride Unit Cost. Making large and risky investments while exiting at technical moons for maximum profits. If we've lost track of Unit Cost or are in slow markets, we'll transition into Dollar Cost Average (DCA) Mode.

 Here we tweak our spending via lowering our risk tuning and stop looking for large gains via moon hunting. Since we're no longer riding Unit Cost, we'd like to take our bags and exit our entire position at once when given the next opportunity. 

 This works not only as a way to reset the hand and get our entire investment back, but as a method for resetting distance from Unit Cost. Given you'll close out in entirety, with the lowest units covering the out of position units, you'll start fresh riding Unit Cost in Moon Mode again as soon as you close.

 In the case that a market has continued to drop and you've not been able to make a traditional exit within the first 50% of your Investment Level, then you transition into Flipper Mode. Here we turn off Unit Cost Protections which are looking over the entire investment. We also turn back on Forever Bags and Partial Exits.

 From here on out, Capital Stage 6 onwards, you'll now continue accumulation, but always be on the search for profitable exits for these new positions. You'll actively take them whenever possible and bring back traditional rapid in and out trading.

 Meaning your investment is now split into two sections. The first 50%, where you're always buying down and constantly lowering overall Unit Cost, then the second 50% which you're only concern is keeping profits rolling in nonstop until the markets come back allowing for an exit of the first 50%. 

 Anything you purchase in the second 50% will be calculated into the first 50%'s Unit Cost. Meaning any distance you travel downwards in the markets is extremely valuable because of the extra weight orders will now hold against the previous overall Unit Cost.

 This is why we make this transition at 50% of your Investment Level, so that it still has plenty of time and resources left in the market for making good profits whenever possible and for still being able to help dig out the first 50%.

 The only time you'll be waiting on profits to come in, is the time transitioning in and out of DCA mode. Either you'll make an entire close of your position and go back to Moon Mode, or you'll spend enough time and resources to move into Flipper Mode. 

 We do this on purpose because we want to utilize your Investment Level as best as we can, and always with rapid returns. Meaning you're either in Moon riding Unit Cost printing big returns, attempting to dig out a Moon Mode that's off gone off target, or in Flipper printing consistent but smaller returns.

 It's the strategies’ ability to go in and out of these modes at all times and fluctuate with the markets that keeps machineGun in the money and making returns across the entire distance of your Investment Level.

 In this fashion, it's extremely hard to become 100% bagged while running machineGun v5. You may work an existing position down over a prolonged period of time, but you're actively making money while doing it.

 You can look at this as a subpercentage strategies ability to ride longer market trends that exist over days, weeks, and months, while still making money in the fast paced five-minute time frame catching every up and down. Literally riding the wave 24/7/365.

 Now the only thing I've not spoken about in detail is the Override, Close Mode. This is a dynamic mode that will override DCA or Flipper Mode, if it's within 0.5% of Unit Cost for the entire investment. 

 Here its only concern is closing the entire hand out and as listed above, you can control it's Gain level independent of any other Mode.

 This is done so that if you're in Flipper Mode making quick bucks and the markets start coming back, you'll transition away from wanting to make small profits, and get back into large profits.

 Once the Mode specific Gain setting has been satisfied, as well all the other forms of technical analysis we do, Close Mode will exit the entire position in one transaction.

 This does the exact same thing as DCA mode, it returns your entire investment at profit, and it resets Unit Cost, returning you to Moon Mode.

 Given you've probably spent a lot of time and money on that particular trade sequence, we ask more with a default Gain setting of 0.75%.

 Though one thing I'd like to discuss that happens when you're closing entire positions in profit thanks to Unit Cost. Fuck Up Trades.

 Yes. I said it. The big bad Fuck Up. When you close a prolonged position that has travelled increasingly long distances across the markets, you're going to have positions you acquired way at the top and some way at the bottom. 

 Now you're never going to close at a loss, we don't do that, but the way your Dashboard and trade logs will show this is actually pretty interesting. You'll see multiple trades will be listed, all from the same exact second and transaction.

 Here it'll show all the trades that closed in profit and all the trades that closed out of position at a loss. Add it up and the profit will always outweigh the loss or we wouldn't have done it.

 This is the power of Unit Cost; we can work a position down until we're returning our entire investment at profit. Though in your stats screen, you will now see a Fuck Up trade listed for the sum of the out of position units just traded during the return.

***


## Understanding Buy Chain Logic

So, let's talk about the Buy Chain Logic found here in v5. Up to this point in the manual, your current logic chain has been:

```
 [Capital Stage] -> [MVTS] -> [Risk Scenario] -> [Phase] -> [Phase CMO] -> [Phase SMIE] -> [Mode] = 7 Logic Steps to Market.
```

 Now let's add on to that, first with a [Stop After Sell] check. This is a simple one to check if the user has enabled this feature. If it is and we are not currently in a position, then we disable buys, properly closing out the pair.

 Next, we're going to do a [Bull Artillery] check. If we detect that we're in fact inside a Bull, then we skip all the rest of the BUY_ENABLED protections and go right into determining how much to spend on the next order. Though this is a very rare occasion. 

 Given it's not detecting a Bull we're going to continue our technical analysis with [KVO] or, the Klinger Volume Oscillator. This is an important as it helps us identify long-term trends in money flow while remaining sensitive enough to detect short-term fluctuations that machineGun loves to eat up.

 Though sometimes, this can be misleading and a pair will get stuck in a single direction while the markets go through a slow extended money flow. This will be 100% dependent on your exchange you trade on. You can have the same exact pair on two different exchanges see each of them going through this at completely different times.

 Because of this we do another form of technical analysis, this time across our own results. This is called Antilag, and we make sure that we're actually getting the results we expected from our previous logic. [KVO Antilag]

 If we find situations like the example above, then we correct them and the indicator in our right-side pullout menu will change from Green to Orange. This lets you know machineGun has decided to override the original results as it was later able to prove them incorrect with extended review. 

 Next, we're going to do two different forms of analysis using the SMI Ergodic Oscillator. At first, we use it for predicting upcoming reversals, [SMIIO]. Second, we look at the data differently and use it for identifying if markets have entered into a short-term recovery or not, [SIGNAL].

 So, to catch the logic chain up we're currently at:

```
 [Capital Stage] -> [MVTS] -> [Risk Scenario] -> [Phase] -> [Phase CMO] -> [Phase SMIE] -> [Mode] -> [Stop After Sell] -> [Bull Artillery] -> [KVO] -> [KVO Antilag] -> [SMIIO] -> [SIGNAL] = 13 Logic Steps to Market.
```

 Next, we'll look at the current overall [Unit Cost] situation and make a simple check to see which side of the market we're on.

 Though much like [KVO] this can at times be misleading, a great example of this is if the price stabilizes above Unit Cost but below your required gains. Because of this we bring in another round of Antilag, this time making sure our previous Unit Cost evaluation is valid. 

[Unit Cost Antilag] is another situation in which your indicator light in the user interface can change from Green to Orange letting you know Antilag is active and overriding the original decision. 

 Next, we check to see if the market is currently inside a short term drop via [Waterfall]. If not then we make sure we're not currently experiencing a short term run with [Flood]. This is one of those funny moments where we use exit related protections to also double check accumulation related functions.

 If you remember the Introduction to v5.1 video, there was moments where it would buy at the very peak, actually buying on wicks instead of selling. It was through checking Flood status while inside accumulation instead of just during exits that we ended up preventing erroneous purchases like those.

 Next, we're going to check if the markets are currently going through a slow downward trending bear pattern with [River]. Followed by checking if we're currently experiencing a market crash via [Freefall]. 

 Making the logic chain to this point:

```
 [Capital Stage] -> [MVTS] -> [Risk Scenario] -> [Phase] -> [Phase CMO] -> [Phase SMIE] -> [Mode] -> [Stop After Sell] -> [Bull Artillery] -> [KVO] -> [KVO Antilag] -> [SMIIO] -> [SIGNAL] -> [Unit Cost] -> [Unit Cost Antilag] -> [Waterfall] -> [Flood] -> [River] -> [Freefall] = 19 Logic Steps to Market.
```

 Now we're going to change from BUY_ENABLED related protections to modifying TRADING_LIMIT via [Phase] manipulation. 

 First, we'll check if we're inside a [Bull Artillery], if previously in the logic chain the answer to this was yes, then you'd arrive here having skipped the previous ten steps. By default, we modify the currently selected [Phase] via 10x when a Bull has been detected. Meaning a Phase 1 order would turn into a Phase 10 order.

 Then we check to see if we're currently inside a [Short Range Dip] or [Long Range Dip] Artillery. These are two different modes for detecting dips both doing different technical analyst using the Moving Average Convergence Divergence indicator. 

 If a Short Range is detected, we multiple the [Phase] by 5x. If a Long Range is detected, we multiple by 10x. If both systems detect the same dip, we always use Long Range multiplication over Short Range.

 These last three Logic Steps also come with an additional setting we don't have enabled by default. You can also pass them through a SMI Ergodic Indicator, Market Recovery protection as well. This means, these features will not function unless the market it's trading in is currently inside a detected Recovery.

 This can be great for making sure you always hit the very bottom with these large-scale orders but often becomes too restrictive for us to recommend by default. Meaning, the profits are higher having them fire whenever detected, not just when inside a Recovery.

 Meaning as related to the chain: we can add [SR Dip SMIE], [LR Dip SMIE], & [Bull SMIE] to the list of checks & outcomes.

 Next, we review the recent history of the market and draw an average across its closing prices. This is [Risk Tuning] and allows us to change a [Phases] TRADING_LIMIT via an above and below multiplier for when you're currently over or under historical value.

 Leaving us with a final TRADING_LIMIT value for this round of technical analysis. What we do next is a [Cash] protection. Which looks over all the previous math with final sanity checks.

 It also makes sure you have enough funds left in the account for the trade and if the increase to position size would exceed the max allowed investment for your given [Capital Stage] & [Investment Level]. 

 Meaning the final BUY_ENABLED Logic Chain comes out to be:

```
 [Capital Stage] -> [MVTS] -> [Risk Scenario] -> [Phase] -> [Phase CMO] -> [Phase SMIE] -> [Mode] -> [Stop After Sell] -> [Bull Artillery] -> [KVO] -> [KVO Antilag] -> [SMIIO] -> [SIGNAL] -> [Unit Cost] -> [Unit Cost Antilag] -> [Waterfall] -> [Flood] -> [River] -> [Freefall] -> [Bull Artillery] -> [Bull SMIE] -> [Short Range Dip] -> [SR Dip SMIE] -> [Long Range Dip] -> [LR Dip SMIE] -> [Risk Tuning] -> [Cash] = 27 Logic Steps to Market.
```

***


## Understanding Sell Chain Logic

So, let's talk about the Sell Chain Logic found here in v5. With the above buy logic chain ending with 27 steps to market, I think you'll find our Sell side much simpler.

First, we're going to start with a [Wick Sniper] check. This targets those multiple percentage tall wick runs you occasionally see in crypto markets.

If it finds ones, then it skips the next five logic steps, freeing the bot to start attempting exits in the middle of this volatility spike / liquidity pinch.

If that's not happening, we move on with a [Bull Artillery] check. Because if we're detecting bull levels of upward trends there is no reason we should be selling anything.

Next, we're going use [SMIIO] or the SMI Ergodic Oscillator, to help predict the beginning and end of runs. This allows us to better time exits as well wait out small drops in the markets during overall larger movements. 

We continue our technical analysis with [KVO] or the Klinger Volume Oscillator. This is an important as it helps us identify long-term trends in money flow while remaining sensitive enough to detect short-term fluctuations.

This helps us make sure that we're not exiting the market to early and allows a run time to mature. This at times can cause it to miss short term opportunities, though as rigorously tested, it always makes better money in the long run to work with money flow instead of trading against it.

Next, we check to see if the market is currently inside a short term drop via [Waterfall]. Just like above where we used exit logic to protect accumulation, here we're using buy logic to protect market exits. Which afterwards we make sure we're also not currently experiencing a short term run with [Flood]. 

Finally, we're going to let stepGridHybrid flex its v2 [Trends Module] and do its own entire sequence of built in technical analyst. Like if you were just using SGH as the native strategy by itself. 


This brings our logic chain we're currently at up too:

```
[Wick Sniper] -> [Bull Artillery] -> [SMIIO] -> [KVO] -> [Waterfall] -> [Flood] -> [Trends Module] = 7 Logic Steps to Market.
```

Now things get more interesting as we do a [Mode] check to determine how much [Gain] we're currently looking for.

Also, if we respect: [Unit Cost] protections, [Forever Bags], & [Partial Exits].

It's important to note that [Flipper Mode] does not follow Unit Cost protections as its now making money separate of your original investment.

While looking at our custom UI inside the right-side pull-out bar, you will see this protection now labelled with "---" showing it's currently disabled.

Once you enter back into Moon or DCA mode and this protection will become active again. The UI will now change the indicator back to the Green Light / Crossed Out Red Circle system.

Finally, while looking for short term bull markets, we do a [Climb] check seeing if we have any active Gain Multiplications in place.

Meaning the final SELL_ENABLED Logic Chain comes out to be:

```
[Wick Sniper] -> [Bull Artillery] -> [SMIIO] -> [KVO] -> [Waterfall] -> [Flood] -> [Trends Module] -> [Mode] -> [Gain] -> [Unit Cost] -> [Forever Bags] -> [Partial Exits] -> [Climb] = 13 Logic Steps to Market.
```


***

## Understanding Pair Cycling Times

A user asked the other day in the official machineGun Telegram group if there was any advantage or disadvantage to running 20-30 pairs within a single instance of Gunbot. This is actually a great question and I thought it deserved a place in the manual, so let's talk about pair cycling.

Let's say it takes 8 seconds to get data you requested from an exchange. (that's what I'm generally getting right now on Coinbase) Then you also add your exchange delay value, which for a lot of users is around 2 seconds. (depends on exchange)

This means you have 10 seconds of time invested in a single pair cycle. Afterwards Gunbot will cycle the next pair and so on until it's finished all your pairs, at which it'll start back at the beginning. Meaning you're making it through 6 pairs per minute.

If you had 20 pairs running, this would mean there's a 3+ minute cycle time before you get back to your first pair. This is really anti-machineGun behavior and will cost you greatly in terms of performance. I cannot state enough how terrible this will be for your end results.

To help get around this, you should split your pairs up across multiple instances of the bot. Keep increasing the amount until you get temp banned for hammering your exchange. This will tell you how many pairs you can cycle at the same time simultaneously.

Dial it back down by a client once you've found the limit and after that add additional pairs to each of those clients. Spread them out evenly making sure each gets two pairs before any gets three pairs, etc.

This is the fastest you can possible run Gunbot / machineGun on your exchange with multiple pairs. Hopefully web sockets will help this a lot once it's completely integrated into Gunbot. Though for the time being, this is how you should go about trading multiple pairs.


***

## Understanding Technical Analysis Periods

Every exchange returns a different amount of candles when you request data from them. Some will give you access to weeks of history, some days, some only hours. This means that when we perform any technical analysis, we have to work within the time frames allowed by the exchange.

Almost every mainstream exchange offers at least the last 100 candles of data to their customers. So the time we have to study the markets becomes 100 candles. This way the strategy works the same for everybody no matter where they're trading.

Now the underlying stepGridHybrid system we build on top of does it's own technical analysis by looking at these candles across the: 15 minute, 1 hour, and 4 hour periods.

machineGun itself does all it's own technical analysis utilizing the 5 minute period. Though extrapolates multiple protections across various time frames ranging from 5 minutes all the way to 8 hours.

This is because 100 candles x 5 minutes = 500 minutes of historical data = 8.33 hours to examine.

Here are some of our protections and features, with what time frames they review:

```
     8 Hour: [Support], [Resistance], [Risk Tuning], [River], [Climb], [Dip MACD], [Dip Histogram], & [Dip Synthetic VIX]
 
   2-4 Hour: [KVO Buy] & [KVO Sell]

   1-2 Hour: [UnitCost Antilag], [KVO Antilag], [SMIIO Buy], [SMIIO Sell], [Phase SMIE], [Bull SMIE], [SR Dip SMIE], & [LR Dip SMIE]

5-60 Minute: [Waterfall], [Flood], [Freefall], [Phase CMO], [SIGNAL], [Wick Sniper], & [Bull Artillery]
```

***


## Understanding Minimum Volume to Sell

 This is a complex topic so I hope this section helps more people understand why some pairs are expensive to trade while others are literally just above the exchanges minimums. Let's use KuCoin as an example.


KuCoin has a MVTS of:

```
a) 0.1 USDT 
AND 
b) 0.01 SOL
```

If you were trying to trade SOL and it's price was 145 USDT (for 1 SOL), the MVTS in USDT is $1.45 because of **b)**.

If you wanted to invest $1000 into this pair, it would give you a Max Buy Count of $1000 / $1.45 = 689. This places you in what we consider a very aggressive, high risk scenario. That just isn't enough steps for proper not insane operation.

But there is another problem. The size of an order is given in Quote, not Base.

So while Gunbot uses Base as the way to define the Trading Limit, the orders have to contain the Trading Limit in Quote.

Now each exchange allows a different number of digits to send in an order for each coin. For USDT-SOL, KuCoin allows 2 digits. That means the lowest possible order size is 0.01 SOL.

Since Gunbot works with Base, the Trading Limit needs to be converted from USDT to SOL. Because of rounding issues by divisions and dynamic prices, we could end up at a SOL order size lower than the allowed 0.01 SOL.

Example:

```
Trading Limit is set to $1.45
SOL price is $147

Order size would be 1.45 / 147 = $0.0098

GB truncates the order size to 2 digits: $0.00
```

**That order would be rejected.**

To address this issue we have to increase the Trading Limit (in Base). The entire Minimum Trading Limit Calculation is done in price ranges, we do this as to not constantly change the Trading Limit and the rest of the underlying depending values every 5 seconds as the script runs.

mG5 finds a TL which will always result in an allowed order size for any given 50% price range. If the value of the asset goes beyond this, it will be recalculated.

This situation hits hard if a Quote has only a few (1 to 2) allowed digits on your exchange.


Example:

```
An order of 0.01 SOL will cost you $1.45 USDT.
The next possible order size is 0.02 SOL. That will cost you $2.9 USDT.

That means your Trading Limit has doubled and your Max Buy Count has been halved.
```

This also hits hard if the value of your asset is extremely high.

Example:

```
If your MVTS = $8.66

Then for every 1000 Max Buy Count (steps) you'd require $8,660 in Investment Level.

If you wanted to run right in the middle of the "Recommended" Risk Reward Scenario, then you'd need:

$8.66 x 2500 = $21,650 Investment Level
```

This means that some users might accidently run machineGun at extremely high risk scenarios without realizing it, simply because the pair they're trying to trade has a high MVTS on their exchange.

MVTS is extremely important to how machineGun v5 works as we base so much of our logic around it. It's important you read the [Understanding Risk Reward Scenarios](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#understanding-risk-reward-scenarios) chapter of the manual and combine it's knowledge with what you've learned here.

***


## Understanding the Settings Menu

 The settings menu can be accessed at any time by clicking "Trade Settings" at the top of the Gunbot UI. 

 Here you can add and remove pairs, as well adjust their individual settings. Once you have a pair, you'll be able to press the "edit" button on the right side of the screen to access our unique settings menu.

 Everything machineGun does is separated out into 15 different categories.


 These include, top to bottom:

```
  Automatic Management - "The one & done setup! Recommended settings at the click of a button."
    General Management - "Basic settings used for general operation & pair management." 
       Risk Management - "Risk controls & automatic management for investment level."
       Mode Management - "Individual mode settings & transition timings."
  Artillery Management - "Dip & Bull detection resulting in order multiplications."
     Sniper Management - "On the spot run detection & wick sniping engagement."
      Flood Management - "On the spot run detection & exit protection."
  Waterfall Management - "On the spot drop detection & accumulation protection."
      River Management - "Short term bear market detection & accumulation protection."
      Climb Management - "Short term bull market detection & gain multiplication."
   Freefall Management - "Market crash detection & accumulation protection."
  Unit Cost Management - "Interactions with unit cost on both sides of the market."
 Oscillator Management - "Extended technical analyst & expansion of protection mechanisms."
       MVTS Management - "Override the Automatic MVTS."
   Automated Internals - "Internal settings automatically managed."
```

 There are only three that most users will ever need to interact with. The first, Automatic Management. Here you'll be able to set your "Investment Level" which dictates how much in base total you want machineGun to utilize while trading.

 Then, occasionally a user might need a setting in the second category, General Management. This would be things like if you're planning on exiting a pair once this hand is returned or if you needed to ignore previous trades when returning to a market. 

 The last, Risk Management, would be for users who want to change the default automatic aggression & risk reward ratio of a pair. We've made this very user friendly and modification requires zero understanding of underlying mechanics.

 The remaining 12 sections never really need to be touched by the end user unless they're looking to customize / alter behaviors. The settings in the last section "Automated Internals", all get dynamically changed throughout normal operation. Meaning even if you changed these, they would get altered again as soon as the bot cycled.

 Best practice for making changes is to stop the bot from trading beforehand. Make sure it has stopped cycling completely, then make settings changes. Don't forget to save them before starting the bot again, there is not an autosave function, you need to manually click save.

 Once you see the screen reload with a message saying your settings were saved, resume trading.


***


## Settings: Automatic Management

 These are the settings for our "One & Done" automatic setup. First is "MG_AUTO_STRATEGY_SETTINGS", a togglable option that's on by default. What this does is have machineGun automatically manage all of the required settings for operation. We highly suggest you leave this enabled.

 If you want to customize any stepGridHybrid setting from our "Automated Internals" section of the settings menu, then you will need to turn this off.

 If you want to customize any machineGun setting from inside the settings menu, except "Automated Internals", then you can leave this enabled. We do not change your machineGun configuration settings, those are for you to use for tweaking & personalizing the strategy. 

 Second is "MG_INVESTMENT_LEVEL", which is the only required input by the user to run all of machineGun. This represents the total amount of money, as measured in your pair's Base, that you want machineGun to have access to while trading. 

 The rest is done for you! After entering this and saving the changes, you can start trading immediately. 

```
        "MG_AUTO_STRATEGY_SETTINGS": {
          "label": "Auto Setup",
          "tooltip": "Automatic Setup, only Investment Level is required for operation.",
          "inputType": "boolean",
          "defaultValue": true

        "MG_INVESTMENT_LEVEL": {
          "label": "Investment Level",
          "tooltip": "Enter the total amount you want to invest in this pair.",
          "inputType": "string"
```

***


## Settings: General Management

 These are the settings one occasionally needs for pair management. The first "STOP_AFTER_SELL", is a togglable option that will halt trading of the pair once it's returned it's entire hand back at profit. This does not mean it will immediately stop buying and selling.

 The second, "IGNORE_TRADES_BEFORE", is a timestamp in milliseconds, that represents the cutoff point for Gunbot going back and adding trade history. This reflects the information you see in your dashboard screen and directly impacts your PNL calculations. 

 If you've traded a pair before and are returning to the market, then use www.currentmillis.com to generate the proper timestamp. Make sure it's right before you start trading with machineGun so you can see all the correct information across the user interface while trading.

 Lastly is "KEEP_QUOTE", which is used incase you have previous holdings of a coin that you don't want machineGun to be able to touch. Example, if you put in 4, machineGun will always leave 4 quote in your account. This can be used in conjunction with "IGNORE_TRADES_BEFORE" to run machineGun on top of markets you have both previous history in and current holdings. 

```
        "STOP_AFTER_SELL": {
          "label": "Stop After Next Sell",
          "tooltip": "Stop trading after completely exiting current position.",
          "inputType": "boolean"


        "IGNORE_TRADES_BEFORE": {
          "label": "Ignore Trades Before",
          "tooltip": "Force mG to not consider any trades before the set timestamp. Use www.currentmillis.com to convert human readable time to unix timestamps, make sure to use the timestamp in milliseconds.",
          "inputType": "string"


        "KEEP_QUOTE": {
          "label": "Keep Quote",
          "tooltip": "Sets the amount of Quote to be held back from ever being sold.",
          "inputType": "string"
```

***


## Settings: Risk Management

 These settings allow the user to interact with how aggressive machineGun is being by increasing the risk side of the Risk Reward Scenario. This lowers MAX_BUY_COUNT / Max Step Count meaning you're spending more of your MG_INVESTMENT_LEVEL across every buy / step. 

 After the automatic setup were we place you in the lowest possible Risk Reward Scenario your combination of; Investment Level, Exchange, & Pair MVTS can afford, we have two ways for the user to further control their Risk Reward Scenario. 

 First "MG_RISK_SCENARIO_AGGRESSION_PERCENTAGE", by default a value of 100% representing normal machineGun aggression and behavior. This can be increased to any number over 100% and machineGun will respond accordingly. Meaning if you set it at 200%, machineGun will be twice as risky.

 Your current Risk Reward Scenario as automatically assigned will be divided in half. This means if you had a default setting of 4500 steps, you would now have a setting of 2250. This moved you from the Conservative 1 Risk Reward Scenario to the Recommended Scenario. 

 Second "MG_RISK_SCENARIO_CUSTOM_MAX_BUY_COUNT", this allows you to set exactly the number of steps (MAX_BUY_COUNT) you want machineGun to assign across your "MG_INVESTMENT_LEVEL". For instance, if you get automatically set with 10,000 steps by default and you're at a Conservative 3 Scenario, then instead of trying to use the Automatic Aggression setting to dial in your steps, you can simply type in 3500, or whatever value you like.

 This allows a quick and easy way for the user to set the Risk Reward Scenario they're most comfortable with. Entering in your own custom step count will override anything entered into the previous Automatic Aggression setting. Meaning you can use one or the other to modify your Risk Reward Scenario but not both.

```
        "MG_RISK_SCENARIO_AGGRESSION_PERCENTAGE": {
          "label": "Automatic Aggression",
          "tooltip": "Automatic Aggression Management. As measured by percentage. 100% being normal. Can only be above 100%.",
          "inputType": "string",
          "defaultValue": "100"

        "MG_RISK_SCENARIO_CUSTOM_MAX_BUY_COUNT": {
          "label": "Custom Risk Setting",
          "tooltip": "Manually define your risk tolerance via maximum step count.",
          "inputType": "string",
          "defaultValue": "0"
```

***


## Settings: Mode Management


 These settings allow customization across the Operational Modes, including transition timings & the ability to turn them on and off.

 Here with the first two settings we see what the minimum required Capital Stage is for both DCA and Flipper Mode. If you set them at 1 they will turn on right away when a pair first starts and if you set them at 11 they will never turn on and be disabled.

```
        "MG_DCA_MODE_MIN_CAPITAL_STAGE": {
          "label": "DCA Min Stage",
          "tooltip": "Sets minimum Capital Stage required for transition from Moon Mode to DCA Mode.",
          "inputType": "string",
          "defaultValue": "3"

        "MG_FLIPPER_MODE_MIN_CAPITAL_STAGE": {
          "label": "Flipper Min Stage",
          "tooltip": "Sets minimum Capital Stage required for transition from Moon or DCA Mode to Flipper Mode.",
          "inputType": "string",
          "defaultValue": "6"
```

The above is also true for the Close Mode Override. It can be controlled via minimum Capital Stage, but it also needs to know how far away from Unit Cost it needs to be for the transition out of a previous mode and into Close mode to be activated. Finally for testing purposes, you can actually disable the stepGridHybrid Unit Cost exit calculation while inside Close Mode.

This would change the exit logic from Unit Cost to Break Even Target. The difference being this would now look for the price at which remaining quote must be sold to cover the cost of fees for the whole order group, including profits made on partial sell orders. This aims to get positive profit on a full trade group, but not on each individual order. We don't recommend you change this.

```
        "MG_CLOSE_MODE_OVERRIDE_MIN_CAPITAL_STAGE": {
          "label": "Close Min Stage",
          "tooltip": "Sets minimum Capital Stage required for Close ModeOverride to be possible.\n\nKeep in mind, both Close Min Stage & Close Min Distance must be satisfied.",
          "inputType": "string",
          "defaultValue": "3"

        "MG_CLOSE_MODE_OVERRIDE_MIN_ROE": {
          "label": "Close Min Distance",
          "tooltip": "Sets minimum distance required from Unit Cost for Close ModeOverride to be possible.\n\nKeep in mind, both Close Min Stage & Close Min Distance must be satisfied.",
          "inputType": "string",
          "defaultValue": "-0.5"

        "MG_CLOSE_MODE_OVERRIDE_BASED_ON_UNIT_COST": {
          "label": "Close Mode Based on Unit Cost",
          "tooltip": "Switches Close Mode exit logic.\n\nOn: exits based on Unit Cost Target\nOff: exits based on Break Even Target.",
          "inputType": "boolean",
          "defaultValue": true
```

 Next, pretty simple settings here, these control each individual Mode's Gain requirements before an exit can be made.

```
        "MG_GAIN_MOON_MODE": {
          "label": "Moon Gain",
          "tooltip": "Sets Gain during Mood Mode",
          "inputType": "string",
          "defaultValue": "0.5"

        "MG_GAIN_DCA_MODE": {
          "label": "DCA Gain",
          "tooltip": "Sets Gain during DCA Mode",
          "inputType": "string",
          "defaultValue": "0.5"

        "MG_GAIN_FLIPPER_MODE": {
          "label": "Flipper Gain",
          "tooltip": "Sets Gain during Flipper Mode",
          "inputType": "string",
          "defaultValue": "0.25"

        "MG_GAIN_CLOSE_MODE_OVERRIDE": {
          "label": "Close Gain",
          "tooltip": "Sets Gain during Close ModeOverride",
          "inputType": "string",
          "defaultValue": "0.75"
```

 The following settings control the Risk Tuning system, not just in itself but it's individual ABOVE / BELOW settings for each Mode. You can think of this system as a good deal bad deal indicator. What we do here is draw an average of the closing prices then compare the current price to it.

 You can see this has it's own line on the charts via our custom UI. If it's above this line, then we're not valuing it as a particularly good deal, because on average, it's not. It doesn't mean we're not interested in continuing the purchase, it just changes how much we're looking to invest.

 On the other side of this, if it's below the line, well then that's historically a pretty good deal. Now the same as before, we adjust how much we're willing to spend. These amounts change depending on which Mode of operation you're currently in. The values represent multipliers. 

```
        "MG_RISK_TUNING_MOON_ABOVE_AVERAGE_MULTIPLIER": {
          "label": "Moon Above Average",
          "tooltip": "Sets multiplier for orders above Risk Average in Moon Mode.",
          "inputType": "string",
          "defaultValue": "1"

        "MG_RISK_TUNING_MOON_BELOW_AVERAGE_MULTIPLIER": {
          "label": "Moon Below Average",
          "tooltip": "Sets multiplier for orders below Risk Average in Moon Mode.",
          "inputType": "string",
          "defaultValue": "2"

        "MG_RISK_TUNING_DCA_ABOVE_AVERAGE_MULTIPLIER": {
          "label": "DCA Above Average",
          "tooltip": "Sets multiplier for orders above Risk Average in DCA Mode.",
          "inputType": "string",
          "defaultValue": "0.5"

        "MG_RISK_TUNING_DCA_BELOW_AVERAGE_MULTIPLIER": {
          "label": "DCA Below Average",
          "tooltip": "Sets multiplier for orders below Risk Average in DCA Mode.",
          "inputType": "string",
          "defaultValue": "1.5"

        "MG_RISK_TUNING_FLIPPER_ABOVE_AVERAGE_MULTIPLIER": {
          "label": "Flipper Above Average",
          "tooltip": "Sets multiplier for orders above Risk Average in Flipper Mode.",
          "inputType": "string",
          "defaultValue": "0.5"

        "MG_RISK_TUNING_FLIPPER_BELOW_AVERAGE_MULTIPLIER": {
          "label": "Flipper Below Average",
          "tooltip": "Sets multiplier for orders below Risk Average in Flipper Mode.",
          "inputType": "string",
          "defaultValue": "1"

        "MG_RISK_TUNING_AVERAGE_OFFSET": {
          "label": "Risk Average Offset",
          "tooltip": "Sets how many candles back in history to ignore before Risk average starts.",
          "inputType": "string",
          "defaultValue": "1"

        "MG_RISK_TUNING_AVERAGE_LENGTH": {
          "label": "Risk Average Period",
          "tooltip": "Sets how many candles are used in the average calculation to determine Risk.",
          "inputType": "string",
          "defaultValue": "96"
```


***


## Settings: Artillery Management

 Now here's a rather long section but it's how we manage large scale order multiplication while inside dips and bull runs. 

 First let's start with the toggleable "MG_BULL_ARTILLERY" & "MG_DIP_ARTILLERY" switches. They turn on and off the feature. 

```
        "MG_BULL_ARTILLERY": {
          "label": "Bull Artillery",
          "tooltip": "Multiple orders when Bull Runs conditions are satisfied.",
          "inputType": "boolean",
          "defaultValue": true

        "MG_DIP_ARTILLERY": {
          "label": "Dip Artillery",
          "tooltip": "Multiple orders when Dip conditions are satisfied.",
          "inputType": "boolean",
          "defaultValue": true
```

Next we have the order multipliers: first for when Bulls are detected, default of 10x. Next for when Short Range & Long Range Dips have been detected, with defaults of 5x and 10x.

```
        "MG_BULL_ARTILLERY_TL_MULTIPLIER": {
          "label": "Bull Run Multiplier",
          "tooltip": "Order multiplier for when a Bull Run is detected.",
          "inputType": "string",
          "defaultValue": "10"

        "MG_DIP_ARTILLERY_TL_MULTIPLIER": {
          "label": "Short Range Multiplier",
          "tooltip": "Order multiplier for when a Dip is detected within Short Range of Unit Cost.",
          "inputType": "string",
          "defaultValue": "5"

        "MG_DIP_ARTILLERY_MACD_TRIGGER_LOCK_TL_MULTIPLIER": {
          "label": "Long Range Multiplier",
          "tooltip": "Order multiplier for when a Dip is detected within Long Range of Unit Cost.",
          "inputType": "string",
          "defaultValue": "10"
```

The difference between Short Range & Long Range dip detections is that they're controlled by difference forms of technical analyst. Short Range is done using Moving Average Convergence/Divergence (MACD)'s "HISTOGRAM" data and when inside the required distance from Unit Cost via it's Trigger Lock setting. This is very good at detecting smaller dips across shorter time frames.

Long Range detection isn't hardcoded and the user can choose if they want it done via our MACD, HISTOGRAM, or VIX systems. By default we do Long Range detection via Moving Average Convergence/Divergence (MACD). This one is very good at finding dips across long term market trends. These generally represent the lowest point the market is going to be at for it's current cycle so we also spend more on these.

The next two settings control how often you trigger these order multiplications by comparing the live market vs historical averages. Once the market crosses the set multiplier this feature is activated.

We do not recommend changing these values as they're both very good at finding different types of dips as configured by default. 

```
        "MG_DIP_ARTILLERY_MODE": {
          "label": "Long Range System",
          "tooltip": "Sets algorithm used for Long Range Dip Detection: MACD, HISTOGRAM, or VIX.",
          "inputType": "string",
          "defaultValue": "MACD"

        "MG_DIP_ARTILLERY_MACD_TRIGGER_LOCK_MAX_ROE": {
          "label": "Long Range Distance",
          "tooltip": "Sets maximum distance required from Unit Cost for transition between Short Range to Long Range Dip Detection.",
          "inputType": "string",
          "defaultValue": "-2"

        "MG_DIP_ARTILLERY_MACD_AVERAGE_DOWN_HISTOGRAM_MULTIPLIER": {
          "label": "Short Range Requirement",
          "tooltip": "Sets multiplier for determination of required distance from average for Short Range Dip Detection.",
          "inputType": "string",
          "defaultValue": "12"

        "MG_DIP_ARTILLERY_MACD_AVERAGE_DOWN_MACD_MULTIPLIER": {
          "label": "Long Range Requirement",
          "tooltip": "Sets multiplier for determination of required distance from average for Short Range Dip Detection.",
          "inputType": "string",
          "defaultValue": "18"

```

The following are the underlying settings we use for the dip & bull detection calculations. These generally do not need altered and I'd recommend users keep them at their default values.

```
        "MG_BULL_ARTILLERY_RSI_LENGTH": {
          "label": "Bull Length",
          "tooltip": "Represents RSI Length value",
          "inputType": "string",
          "defaultValue": "10"

        "MG_BULL_ARTILLERY_RSI_SIGNAL_LENGTH": {
          "label": "Bull Signal Length",
          "tooltip": "Represents RSI Signal Length value",
          "inputType": "string",
          "defaultValue": "10"

        "MG_BULL_ARTILLERY_RSI_UPPER_LIMIT": {
          "label": "Bull Upper Limit",
          "tooltip": "Represents RSI Upper Limit value",
          "inputType": "string",
          "defaultValue": "45"

        "MG_BULL_ARTILLERY_RSI_SIGNAL_UPPER_LIMIT": {
          "label": "Bull Signal Upper Limit",
          "tooltip": "Represents RSI Signal Upper Limit value",
          "inputType": "string",
          "defaultValue": "20"

        "MG_DIP_ARTILLERY_MACD_AVERAGE_DOWN_OFFSET": {
          "label": "Dip Average Offset",
          "tooltip": "Sets how many candles back in history to ignore before Dip average starts.",
          "inputType": "string",
          "defaultValue": "3"

        "MG_DIP_ARTILLERY_MACD_AVERAGE_DOWN_LENGTH": {
          "label": "Dip Average Period",
          "tooltip": "Sets how many candles are used in the average calculation to determine Dips.",
          "inputType": "string",
          "defaultValue": "96"

        "MG_DIP_ARTILLERY_MACD_FAST_LENGTH": {
          "label": "Dip Fast Length",
          "tooltip": "Represents MACD Fast Length value",
          "inputType": "string",
          "defaultValue": "12"

        "MG_DIP_ARTILLERY_MACD_SLOW_LENGTH": {
          "label": "Dip Slow Length",
          "tooltip": "Represents MACD Slow Length value",
          "inputType": "string",
          "defaultValue": "26"

        "MG_DIP_ARTILLERY_MACD_SIGNAL_LENGTH": {
          "label": "Dip Signal Length",
          "tooltip": "Represents MACD Signal Length value",
          "inputType": "string",
          "defaultValue": "9"

        "MG_DIP_ARTILLERY_VIX_LOWEST_LENGTH": {
          "label": "Dip VIX Lowest Length",
          "tooltip": "Represents VIX Lowest Length value",
          "inputType": "string",
          "defaultValue": "96"
```

***


## Settings: Sniper Management

 These settings let you control when to activate the Wick Sniper feature that attempts to exit positions during massive runs in short time frames. This picks up where Flood Protection leaves off, transitioning from an exit protection into an exit detector. 

 The first setting is a simple toggle that enables the feature. The next is how many candles backwards we compare against to run the calculation for trigger via meeting the last settings requirements. 

```
        "MG_WICK_SNIPER": {
          "label": "Wick Sniper",
          "tooltip": "Detects extreme candle movement & enables exits.",
          "inputType": "boolean",
          "defaultValue": true

        "MG_WICK_SNIPER_CANDLE_DISTANCE": {
          "label": "Wick Sniper Distance",
          "tooltip": "Sets how many candles back to measure against for Wick Sniper.",
          "inputType": "string",
          "defaultValue": "1"

        "MG_WICK_SNIPER_PERCENTAGE": {
          "label": "Snipe Sensitivity",
          "tooltip": "Percentage required as measured from \"Wick Sniper Distance\" for exit activation while markets are soaring.",
          "inputType": "string",
          "defaultValue": "1.5"
```


***

## Settings: Flood Management

 This is a short term bull detector that looks for trending movement upwards in the market and temporarily disables exits. 

 The first setting is a simple toggle that enables the feature. The next is how many candles backwards we compare against to run the calculation for trigger via meeting the last two settings requirements. 

 Here we do another form of technical analysis and change our expectations depending on if the market is or isn't currently testing stabilization.

 The first value representing distance while the markets are running and the second representing distance while testing for stabilization.

```
        "MG_FLOOD_PROTECTION": {
          "label": "Flood Protection",
          "tooltip": "Detects runs & suspends exits until stabilization.",
          "inputType": "boolean",
          "defaultValue": true

        "MG_FLOOD_CANDLE_DISTANCE": {
          "label": "Flood Distance",
          "tooltip": "Sets how many candles back to measure against for Flood Detection",
          "inputType": "string",
          "defaultValue": "1"

        "MG_FLOOD_PERCENTAGE_SMIIO_RISING": {
          "label": "Run Sensitivity",
          "tooltip": "Percentage required as measured from \"Flood Distance\" for protection activation while markets are stabilizing.",
          "inputType": "string",
          "defaultValue": "0.5"

        "MG_FLOOD_PERCENTAGE_SMIIO_FALLING": {
          "label": "Stabilization Sensitivity",
          "tooltip": "Percentage required as measured from \"Flood Distance\" for protection activation while markets are running.",
          "inputType": "string",
          "defaultValue": "1"
```

***

## Settings: Waterfall Management

 This is a drop detector that looks for instantaneous downward movement in the market and temporarily disables accumulation. 

 The first setting is a simple toggle that enables the feature. The next is how many candles backwards we compare against to run the calculation for trigger via meeting the last two settings requirements. 

 Here we do another form of technical analysis and change our expectations depending on if the market is or isn't currently in a state of recovery.

 The first value representing distance while the markets are dropping and the second representing distance while they are attempting to recover.

```
        "MG_WATERFALL_PROTECTION": {
          "label": "Waterfall Protection",
          "tooltip": "Detects drops & suspends accumulation until recovery.",
          "inputType": "boolean",
          "defaultValue": true

        "MG_WATERFALL_CANDLE_DISTANCE": {
          "label": "Waterfall Distance",
          "tooltip": "Sets how many candles back to measure against for Waterfall Detection",
          "inputType": "string",
          "defaultValue": "1"

        "MG_WATERFALL_PERCENTAGE_SMIIO_FALLING": {
          "label": "Drop Sensitivity",
          "tooltip": "Percentage required as measured from \"Waterfall Distance\" for protection activation while markets are dropping.",
          "inputType": "string",
          "defaultValue": "0.1"

        "MG_WATERFALL_PERCENTAGE_SMIIO_RISING": {
          "label": "Recovery Sensitivity",
          "tooltip": "Percentage required as measured from \"Waterfall Distance\" for protection activation while markets are recovering.",
          "inputType": "string",
          "defaultValue": "1"
```

***

## Settings: River Management

 This is a short term bear market detector that looks for slow downward trending markets and temporarily disables accumulation. 

 The first setting is a simple toggle that enables the feature. The next is how many candles backwards we compare against to run the calculation.

 The third is an offset that determines how many candles back from live the calculation uses as a starting point.

 Finally ending with the trigger via meeting the last settings requirements.

```
        "MG_RIVER_BUY_PROTECTION": {
          "label": "River Protection",
          "tooltip": "Detects short term bear markets & suspends accumulation until recovery.",
          "inputType": "boolean",
          "defaultValue": true

        "MG_RIVER_BUY_PROTECTION_LENGTH": {
          "label": "River Average Period",
          "tooltip": "Sets how many candles are used in the average calculation to determine Rivers.",
          "inputType": "string",
          "defaultValue": "96"

        "MG_RIVER_BUY_PROTECTION_OFFSET": {
          "label": "River Average Offset",
          "tooltip": "Sets how many candles back in history to ignore before River average starts.",
          "inputType": "string",
          "defaultValue": "3"

        "MG_RIVER_BUY_PROTECTION_TRIGGER": {
          "label": "River Distance",
          "tooltip": "Percentage required as measured from average for protection activation in bear markets.",
          "inputType": "string",
          "defaultValue": "-1.5"
```

***

## Settings: Climb Management

 This is a short term bull market detector that looks for upward trending markets and temporarily multiplies the required Gain for exit.

 The first setting is a simple toggle that enables the feature. The next is how many candles backwards we compare against to run the calculation.

 The third is an offset that determines how many candles back from live the calculation uses as a starting point. Finally ending with the trigger via meeting the last settings requirements.

 We do this so that if the markets are trending upwards, we can ask for a bit more from the situation.

 When Climb is Active, each Mode's required Gain increases by x 1.5:

```
Moon    0.50 + Climb = 0.75%
DCA     0.50 + Climb = 0.75%
Flipper 0.25 + Climb = 0.375%
Close   0.75 + Climb = 1.125%
```

 It's important not to ask to much during a Climb or it'll become overly restrictive and hinder profits by limiting your agility of exits.

 The default setting of 1.5x is a good balance between returning extra profits but not limiting exits.

```
        "MG_CLIMB_GAIN_MODIFIER": {
          "label": "Climb Protection",
          "tooltip": "Detects short term bull markets & multiplies gain.",
          "inputType": "boolean",
          "defaultValue": true

        "MG_CLIMB_GAIN_MODIFIER_LENGTH": {
          "label": "Climb Average Period",
          "tooltip": "Sets how many candles are used in the average calculation to determine Climbs.",
          "inputType": "string",
          "defaultValue": "96"

        "MG_CLIMB_GAIN_MODIFIER_OFFSET": {
          "label": "Climb Average Offset",
          "tooltip": "Sets how many candles back in history to ignore before Climb average starts.",
          "inputType": "string",
          "defaultValue": "3"

        "MG_CLIMB_GAIN_MODIFIER_TRIGGER": {
          "label": "Climb Distance",
          "tooltip": "Percentage required as measured from average for gain multiplication in bull markets.",
          "inputType": "string",
          "defaultValue": "1.5"

        "MG_CLIMB_GAIN_MODIFIER_MULTIPLIER": {
          "label": "Climb Multiplier",
          "tooltip": "Gain multiplier when Climb Protection is active.",
          "inputType": "string",
          "defaultValue": "1.5"
```


***

## Settings: Freefall Management

 This is a market crash detector that looks for quick, fast falling markets, and temporarily disables accumulation with an additional lockout time period. 

 The first setting is a simple toggle that enables the feature. The next is how many candles backwards we compare against to run the calculation.

 The third is an offset that determines how many candles back from live the calculation uses as a starting point. The fourth is the requirement trigger.

 Ending with the last setting, which controls the lockout time. The live value needs to be below the required minimum percentage for activation before accumulation can resume.

 Meaning once detected, accumulation cannot continue until a market recovery and stabilization has occurred.

 One thing about all of our Protections is that if you dial them in to much, then machineGun doesn't have any room to breath and will miss plays because it's getting to heavily restricted. 

 The default settings are a good balance of allowing room for really good dip hits and normal market riding while still staying safe when trouble is detected. Let these work and study their results before modifying them. 

```
        "MG_FREEFALL_BUY_PROTECTION": {
          "label": "Freefall Protection",
          "tooltip": "Detects market crashes & suspends accumulation until recovery.",
          "inputType": "boolean",
          "defaultValue": true

        "MG_FREEFALL_BUY_PROTECTION_LENGTH": {
          "label": "Freefall Average Period",
          "tooltip": "Sets how many candles are used in the calculation to determine Freefalls.",
          "inputType": "string",
          "defaultValue": "12"

        "MG_FREEFALL_BUY_PROTECTION_OFFSET": {
          "label": "Freefall Average Offset",
          "tooltip": "Sets how many candles back in history to ignore before Freefall calculation starts.",
          "inputType": "string",
          "defaultValue": "1"

        "MG_FREEFALL_BUY_PROTECTION_TRIGGER": {
          "label": "Freefall Distance",
          "tooltip": "Percentage required as measured from average for consideration as a freefalling market.",
          "inputType": "string",
          "defaultValue": "-1.5"

        "MG_FREEFALL_BUY_PROTECTION_MIN_PERCENT": {
          "label": "Freefall Requirement",
          "tooltip": "Percentage required of \"Average Period\" time spent in Freefall before protection activation.",
          "inputType": "string",
          "defaultValue": "8.33"
```


***

## Settings: Unit Cost Management

 These settings control the bots behavior on both sides of your investment's Unit Cost. Because of the seriousness of these settings we don't recommend the end user change them. 

 The first two represent how far above or below Unit Cost the live market needs to be before protections are enabled. A setting of 0 means they're enabled as soon as you cross over Unit Cost in either direction. 

```
        "MG_UNIT_COST_BUY_PROTECTION_MAX_ROE": {
          "label": "Unit Cost Buy Protection Distance",
          "tooltip": "Sets maximum distance from Unit Cost required before accumulation can be activated.",
          "inputType": "string",
          "defaultValue": "0"

        "MG_UNIT_COST_SELL_PROTECTION_MIN_ROE": {
          "label": "Unit Cost Sell Protection Distance",
          "tooltip": "Sets minimum distance from Unit Cost required before exits can be activated.",
          "inputType": "string",
          "defaultValue": "0"
```

 Next we have the maximum Capital Stage these protections can be active. We always want Unit Cost Buy Protection enabled, so its maximum is our last stage, number 10.

 Though we only want Unit Cost Sell Protection to be active up until we turn on Flipper Mode, as it needs the ability to make exits below the overall investments Unit Cost line.

 This means that once inside Flipper Mode, it is possible to exit enough of your position to change back into DCA Mode where Unit Cost will be respected again. This is normal.

```
        "MG_UNIT_COST_BUY_PROTECTION_MAX_CAPITAL_STAGE": {
          "label": "Unit Cost Max Buy Protection Stage",
          "tooltip": "Sets Maximum Capital Stage allowed for Unit Cost Buy Protection.",
          "inputType": "string",
          "defaultValue": "10"

        "MG_UNIT_COST_SELL_PROTECTION_MAX_CAPITAL_STAGE": {
          "label": "Unit Cost Max Sell Protection Stage",
          "tooltip": "Sets Maximum Capital Stage allowed for Unit Cost Sell Protection.",
          "inputType": "string",
          "defaultValue": "5"
```

 Now here's a very interesting feature called AntiLag. What we're doing here is checking to make sure our previous Unit Cost Buy Protection was on point and meaningful. 

 So we draw an average out for the time period we've spent with Unit Cost Buy Protection active. If after that time period we're still locking buys out, this probably means the markets have stabilized above Unit Cost, but below our exit points. 

 Thanks to this, we're actually hindering trading instead of helping it, so we reverse our previous technical analysis and give it the green light instead. This means we can start accumulating ABOVE our overall Unit Cost. This is not done in error and helps us keep profits coming in during these moments were you'd normally be stuck between exiting and accumulating. 

 The first setting is how many candles backwards we compare against to run the calculation. The second is an offset that determines how many candles back from live the calculation uses as a starting point. Finally the last setting controls how long via percentage of your previous Length setting you need to be over Unit Cost before activating Antilag. Default is 100%.

```
        "MG_UNIT_COST_ANTILAG_LENGTH": {
          "label": "Unit Cost Antilag Period",
          "tooltip": "Sets how many candles are used in the Antilag calculation.",
          "inputType": "string",
          "defaultValue": "12"

        "MG_UNIT_COST_ANTILAG_OFFSET": {
          "label": "Unit Cost Antilag Offset",
          "tooltip": "Sets how many candles back in history to ignore before Antilag calculation starts.",
          "inputType": "string",
          "defaultValue": "1"

        "MG_UNIT_COST_ANTILAG_MIN_PERCENT": {
          "label": "Unit Cost Antilag Requirement",
          "tooltip": "Required amount of \"Antilag Period\" time spent above Unit Cost before neutralizing Unit Cost Buy Protection.",
          "inputType": "string",
          "defaultValue": "100"
```


***

## Settings: Oscillator Management

This is the real heart of the operation and controls many key decisions the bot is making. The first seven settings are all toggleable switches for turning off and on protection mechanisms. We do not recommend you disable any of these.

Though you might notice, two of them are disabled by default. These are the Bull and Dip detection systems SMIIO Market Recovery protections. If you enable these, Bull and Dip multiplied orders will not be able to fire unless the markets are currently inside a recovery.

This can be great for riding down the markets and spending the most money at the very bottom of the drop.

Though we found in our testing it was largely too restrictive and hindered profits. We don't need the markets to be inside a recovery to buy the dip properly, nor do we care what state the market is in if we're currently detecting a Bull run. That's why these are disabled by default.

```
        "MG_SMIIO_BUY_PROTECTION": {
          "label": "SMIIO Buy Protection",
          "tooltip": "Disables accumulation until favorable via SMIIO Protection.",
          "inputType": "boolean",
          "defaultValue": true

        "MG_SMIIO_SELL_PROTECTION": {
          "label": "SMIIO Sell Protection",
          "tooltip": "Disables exits until favorable via SMIIO Protection.",
          "inputType": "boolean",
          "defaultValue": true

        "MG_SMIIO_PHASE_PROTECTION": {
          "label": "SMIIO Phase Protection",
          "tooltip": "Locks out top three Phases until inside a market recovery.",
          "inputType": "boolean",
          "defaultValue": true

        "MG_SMIIO_BULL_PROTECTION": {
          "label": "SMIIO Bull Protection",
          "tooltip": "Disables Bull Artillery until inside a market recovery.",
          "inputType": "boolean",
          "defaultValue": false

        "MG_SMIIO_DIP_PROTECTION": {
          "label": "SMIIO Dip Protection",
          "tooltip": "Disables Dip Artillery until inside a market recovery.",
          "inputType": "boolean",
          "defaultValue": false

        "MG_SMIIO_WATERFALL_PROTECTION": {
          "label": "SMIIO Waterfall Unlock",
          "tooltip": "Disables Waterfall Protection during market recovery.",
          "inputType": "boolean",
          "defaultValue": true

        "MG_SMIIO_FLOOD_PROTECTION": {
          "label": "SMIIO Flood Unlock",
          "tooltip": "Disables Flood Protection during market stabilization.",
          "inputType": "boolean",
          "defaultValue": true
```

Here you can control the minimum required Capital Stage for various protections to be activated. With the first two being activated as soon as you turn on the bot and the last being activated as you transition into Flipper Mode. (aka: while >= 50% invested)

```
        "MG_SMIIO_SIGNAL_BUY_PROTECTION_MIN_CAPITAL_STAGE": {
          "label": "SMIIO Signal Buy Protection Min Stage",
          "tooltip": "Sets minimum Capital Stage required for activation of SMIIO Signal Buy Protection.",
          "inputType": "string",
          "defaultValue": "1"

        "MG_KVO_BUY_PROTECTION_MIN_CAPITAL_STAGE": {
          "label": "KVO Buy Protection Min Stage",
          "tooltip": "Sets minimum Capital Stage required for activation of KVO Buy Protection.",
          "inputType": "string",
          "defaultValue": "1"

        "MG_KVO_SELL_PROTECTION_MIN_CAPITAL_STAGE": {
          "label": "KVO Sell Protection Min Stage",
          "tooltip": "Sets minimum Capital Stage required for activation of KVO Sell Protection.",
          "inputType": "string",
          "defaultValue": "6"
```

 Now here we use the same AntiLag feature from above, but instead of monitoring Unit Cost, we're monitoring the KVO Buy Protection system.

 We draw an average out for the time period we've spent with KVO Buy Protection active. Then if after that length of time we're still locking buys out, this probably means that the money flow has started to very slowly trickle on the positive side of the market, instead of actively fluctuating.

 Thanks to this, we're once again hindering trading instead of helping it. So we reverse our previous technical analysis and give it the green light instead.

 This is a very interesting indicator because if you're trading the same exact pair but on two different exchanges you can see one's money flow get locked up for hours while the other exchange is completely normal. Which is why we run an Antilag check on it.

 The first setting is how many candles backwards we compare against to run the calculation. The second is an offset that determines how many candles back from live the calculation uses as a starting point. Finally the last setting controls how long via percentage of your previous Length setting you need to be over Unit Cost before activating Antilag. Default is 100%.

```
        "MG_KVO_ANTILAG_LENGTH": {
          "label": "KVO Antilag Length",
          "tooltip": "Sets how many candles are used in the Antilag calculation.",
          "inputType": "string",
          "defaultValue": "12"
        },
        "MG_KVO_ANTILAG_OFFSET": {
          "label": "KVO Antilag Offset",
          "tooltip": "Sets how many candles back in history to ignore before Antilag calculation starts.",
          "inputType": "string",
          "defaultValue": "1"
        },
        "MG_KVO_ANTILAG_MIN_PERCENT": {
          "label": "KVO Antilag Requirement",
          "tooltip": "Required amount of \"Antilag Period\" time spent positive before neutralizing KVO Buy Protection.",
          "inputType": "string",
          "defaultValue": "100"
        },
```

The rest of the settings impact how each technical indicator is calculated and do not require any modification. It is highly advised not to change these.


```
        "MG_SMIIO_FAST_LENGTH": {
          "label": "SMIIO Fast Length",
          "tooltip": "SMI Ergodic Indicator & Oscillator Fast Length value.",
          "inputType": "string",
          "defaultValue": "5"

        "MG_SMIIO_SLOW_LENGTH": {
          "label": "SMIIO Slow Length",
          "tooltip": "SMI Ergodic Indicator & Oscillator Slow Length value.",
          "inputType": "string",
          "defaultValue": "20"

        "MG_SMIIO_SIGNAL_LENGTH": {
          "label": "SMIIO Signal Length",
          "tooltip": "SMI Ergodic Indicator & Oscillator Signal Length value.",
          "inputType": "string",
          "defaultValue": "5"

        "MG_KVO_FAST_LENGTH": {
          "label": "KVO Fast Length",
          "tooltip": "Klinger Oscillator Fast Length value.",
          "inputType": "string",
          "defaultValue": "34"

        "MG_KVO_SLOW_LENGTH": {
          "label": "KVO Slow Length",
          "tooltip": "Klinger Oscillator Slow Length value.",
          "inputType": "string",
          "defaultValue": "55"

        "MG_KVO_SIGNAL_LENGTH": {
          "label": "KVO Signal Length",
          "tooltip": "Klinger Oscillator Signal Length value.",
          "inputType": "string",
          "defaultValue": "39"

        "MG_CMO_LENGTH": {
          "label": "CMO Length",
          "tooltip": "Chande Momentum Oscillator Length value.",
          "inputType": "string",
          "defaultValue": "9"
```


***

## Settings: MVTS Management

 This setting manually overrides our automatic assessment of an exchange + pairs Minimum Volume to Sell.

 You should not need to ever change this value unless you're experiencing a detection issue with the automatic system.

 Remember, MVTS = 1 Step / Buy Count when it comes to calculating your Risk Reward Scenario!

 Please read the [Understanding Risk Reward Scenarios](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#understanding-risk-reward-scenarios) & [Understanding Minimum Volume to Sell](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#understanding-minimum-volume-to-sell) sections of the manual before changing this.

```
        "MG_MANUAL_MVTS": {
          "label": "Manual Min Vol To Sell",
          "tooltip": "In case machineGun is not trading as expected, or you got the hint to change 'MG_MANUAL_MVTS', you can manually set it here. This value will override the MIN_VOLUME_TOS_ELL.\n\nTo disable Manual MVTS, set this field to 0.",
          "inputType": "string",
          "defaultValue": "0"
```

***


## Settings: Automated Internals

 All of these settings are internally managed by machineGun. Even if you were to change them, they will automatically be changed back.

 You should not ever need to modify these settings. Extreme behavioral changes can result from even small modifications.

 If you still wish to change these, then go up to the top of the settings menu. Inside [Automatic Management](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#settings-automatic-management) there is a toggleable switch called "Auto Setup", which is enabled by default. 

 You'll need to disable this first, so it doesn't control and reset your modifications. Once it's been turned off, you're free to make changes to settings inside the Automated Internals section. Please use caution. 

```
        "FOREVER_BAGS": {
          "label": "Forever Bags",
          "tooltip": "Hunt Moons!",
          "inputType": "boolean",
          "defaultValue": false

        "BUY_ENABLED": {
          "label": "Buy Enabled",
          "tooltip": "Accumulate!",
          "inputType": "boolean",
          "defaultValue": false

        "SELL_ENABLED": {
          "label": "Sell Enabled",
          "tooltip": "Exits Activated!",
          "inputType": "boolean",
          "defaultValue": false

        "TREND_BASIC": {
          "label": "Trend Basic",
          "tooltip": "Trend Basic",
          "inputType": "boolean",
          "defaultValue": true

        "TREND_PLUS": {
          "label": "Trend Plus",
          "tooltip": "Trend Plus",
          "inputType": "boolean",
          "defaultValue": true

        "USE_PSR": {
          "label": "Use PSR",
          "tooltip": "Use PSR",
          "inputType": "boolean",
          "defaultValue": true

        "AUTO_STEP_SIZE": {
          "label": "Auto Step Size",
          "tooltip": "Auto Step Size",
          "inputType": "boolean",
          "defaultValue": false

        "AUTO_TREND_ORDERS": {
          "label": "Auto Trend Orders",
          "tooltip": "Auto Trend Orders",
          "inputType": "boolean",
          "defaultValue": false

        "CUSTOM_TRADING_RANGE_MODE": {
          "label": "Custom Trading Range Mode",
          "tooltip": "Custom Trading Range Mode",
          "inputType": "boolean",
          "defaultValue": false

        "DYNAMIC_EXIT_LOGIC": {
          "label": "Dynamic Exit Logic",
          "tooltip": "Dynamic Exit Logic",
          "inputType": "boolean",
          "defaultValue": false

        "DYNAMIC_SL": {
          "label": "Dynamic Step Limits",
          "tooltip": "Dynamic Step Limits",
          "inputType": "boolean",
          "defaultValue": false

        "ENFORCE_STEP": {
          "label": "Enforce Step Size",
          "tooltip": "Enforce Step Size",
          "inputType": "boolean",
          "defaultValue": false

        "PARTIAL_SELL_CAP": {
          "label": "Partial Sell Cap",
          "tooltip": "Partial Sell Cap",
          "inputType": "boolean",
          "defaultValue": false

        "PCT_SELL_TRAILING_RANGE": {
          "label": "Percent Sell Trailing Range",
          "tooltip": "Percent Sell Trailing Range",
          "inputType": "boolean",
          "defaultValue": true

        "PCT_STEP_SIZE": {
          "label": "Percent Step Size",
          "tooltip": "Percent Step Size",
          "inputType": "boolean",
          "defaultValue": true

        "PCT_TRAILING_RANGE": {
          "label": "Percent Trailing Range",
          "tooltip": "Percent Trailing Range",
          "inputType": "boolean",
          "defaultValue": true

        "PULLBACK_MODE": {
          "label": "Pullback Mode",
          "tooltip": "Pullback Mode",
          "inputType": "boolean",
          "defaultValue": false

        "TA_MODE": {
          "label": "TA Mode",
          "tooltip": "TA Mode",
          "inputType": "boolean",
          "defaultValue": false

        "TREND_ORDERS": {
          "label": "Trend Orders",
          "tooltip": "Trend Orders",
          "inputType": "boolean",
          "defaultValue": false

        "TREND_SYNC": {
          "label": "Trend Sync",
          "tooltip": "Trend Sync",
          "inputType": "boolean",
          "defaultValue": false

        "TREND_TRAILING": {
          "label": "Trend Trailing",
          "tooltip": "Trend Trailing",
          "inputType": "boolean",
          "defaultValue": false

        "unit_cost": {
          "label": "Unit Cost",
          "tooltip": "Unit Cost",
          "inputType": "boolean",
          "defaultValue": true

        "USE_TLR": {
          "label": "Use TRL",
          "tooltip": "Use TRL",
          "inputType": "boolean",
          "defaultValue": false

        "VOLATILITY_MODE": {
          "label": "Volatility Mode",
          "tooltip": "Volatility Mode",
          "inputType": "boolean",
          "defaultValue": false

        "PARTIAL_SELL_RATIO": {
          "label": "Partial Sell Ratio",
          "tooltip": "Partial Sell Ratio",
          "inputType": "string",
          "defaultValue": "0"

        "TREND_TRAILING_BEARISH_MULTIPLIER": {
          "label": "Trend Trailing Bearish Multiplier",
          "tooltip": "Trend Trailing Bearish Multiplier",
          "inputType": "string",
          "defaultValue": "10"

        "TREND_TRAILING_MULTIPLIER": {
          "label": "Trend Trailing Multiplier",
          "tooltip": "Trend Trailing Multiplier",
          "inputType": "string",
          "defaultValue": "10"

        "TRAILING_MULTIPLIER": {
          "label": "Trailing Multiplier",
          "tooltip": "Trailing Multiplier",
          "inputType": "string",
          "defaultValue": "10"

        "SELL_STEP_MULTIPLIER": {
          "label": "Sell Step Multiplier",
          "tooltip": "Sell Step Multiplier",
          "inputType": "string",
          "defaultValue": "2"

        "STEP_SIZE": {
          "label": "Step Size",
          "tooltip": "Step Size",
          "inputType": "string",
          "defaultValue": "0.000001"

        "MIN_STEP_PCT": {
          "label": "Minimum Step Percent",
          "tooltip": "Minimum Step Percent",
          "inputType": "string",
          "defaultValue": "0"

        "CUSTOM_TRAILING_RANGE": {
          "label": "Custom Trailing Range",
          "tooltip": "Custom Trailing Range",
          "inputType": "string",
          "defaultValue": "0.01"

        "CUSTOM_SELL_TRAILING_RANGE": {
          "label": "Custom Sell Trailing Range",
          "tooltip": "Custom Sell Trailing Range",
          "inputType": "string",
          "defaultValue": "0.01"

        "MIN_VOLUME_TO_BUY": {
          "label": "Min Vol To Buy",
          "tooltip": "Minimum Volume To Buy",
          "inputType": "string",
          "defaultValue": "0.000001"

        "MIN_VOLUME_TO_SELL": {
          "label": "Min Vol To Sell",
          "tooltip": "Minimum Volume To Sell",
          "inputType": "string",
          "defaultValue": "0.000001"

        "PERIOD": {
          "label": "Period",
          "tooltip": "Period",
          "inputType": "string",
          "defaultValue": "5"

        "GAIN": {
          "label": "Gain",
          "tooltip": "Gain",
          "inputType": "string",
          "defaultValue": "0.01"

        "GAIN_PARTIAL": {
          "label": "Gain Partial",
          "tooltip": "",
          "inputType": "string",
          "defaultValue": "0.01"

        "TRADING_LIMIT": {
          "label": "Trading Limit",
          "tooltip": "Trading Limit",
          "inputType": "string",
          "defaultValue": "0"

        "SMAPERIOD": {
          "label": "SMA Period",
          "tooltip": "Used to calculate support & resistance.",
          "inputType": "string",
          "defaultValue": "96"

        "ATR_PERIOD": {
          "label": "ATR Period",
          "tooltip": "Used to calculate autoStep sizes.",
          "inputType": "string",
          "defaultValue": "1"

        "MAX_BUY_COUNT": {
          "label": "Max Buy Count",
          "tooltip": "Max Buy Count",
          "inputType": "string",
          "defaultValue": "9999999"

        "MAX_INVESTMENT": {
          "label": "Max Investment",
          "tooltip": "Max Investment",
          "inputType": "string",
          "defaultValue": "0"

        "__TIME__": {
          "label": "Last AC Execution",
          "tooltip": "Timestamp when mG5 has bin executed the last time.\n\nThis is just an information and will be overwritten whenever mG5 is running.",
          "inputType": "string"
```

***
