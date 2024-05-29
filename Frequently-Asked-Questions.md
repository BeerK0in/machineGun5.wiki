
## Table Of Contents

1. [What exchanges are currently supported?](https://github.com/BeerK0in/machineGun5/wiki/Frequently-Asked-Questions#what-exchanges-are-currently-supported)
1. [What types of currency pairs can machineGun run?](https://github.com/BeerK0in/machineGun5/wiki/Frequently-Asked-Questions#what-types-of-currency-pairs-can-machinegun-run)
1. [Why is machineGun Market Order only?](https://github.com/BeerK0in/machineGun5/wiki/Frequently-Asked-Questions#why-is-machinegun-market-order-only)
1. [How was I in profit yesterday, though I'm out today?](https://github.com/BeerK0in/machineGun5/wiki/Frequently-Asked-Questions#how-was-i-in-profit-yesterday-though-im-out-today)
1. [When do I extract profits? How Often?](https://github.com/BeerK0in/machineGun5/wiki/Frequently-Asked-Questions#when-do-i-extract-profits-how-often)
1. [Does each pair need it's own funding?](https://github.com/BeerK0in/machineGun5/wiki/Frequently-Asked-Questions#does-each-pair-need-its-own-funding)
1. [Can I deposit additional Base if bagged?](https://github.com/BeerK0in/machineGun5/wiki/Frequently-Asked-Questions#can-i-deposit-additional-base-if-bagged)


***

## What exchanges are currently supported?

Every Spot exchange supported by Gunbot is supported by machineGun.
     
See: https://www.gunbot.com/support/docs/about/supported-exchanges/


***

## What types of currency pairs can machineGun run?

Any Spot: Fiat, Stable, or Crypto works! Exchange is the limit!


***

## Why is machineGun Market Order only? 

This configuration is built on top of stepGridHybrid, which only allows Market Orders.


***

## How was I in profit yesterday, though I'm out today?

There is a number of ways in which you could view profits and when you're in profit. Every time you make a sell closing a position, you've made money. As it's returned investments + profits after accounting for fees. Every time you make a purchase, you're exchanging your Base Currency for a Crypto Currency and paying a small fee to do so.

Once you've started holding a Cryptocurrency (your quote), it's value will change relative to your Base. If the value goes down then your overall account balance, as measured in Base, goes down.

Which means, it's completely possible to be over your "MG_INVESTMENT_LEVEL" one day. Then have machineGun purchase large amounts of Quote throughout the evening & overnight while you're not paying attention. Then wake up the next day to being significantly under "MG_INVESTMENT_LEVEL" if the markets have continued to decline.
    
So you might ask, "where's my previous profits!?" ..and don't worry they're still there. What you need to do is go to your Chart screen and look at the machineGun UI via the right-side pull-out menu. In the top right hand corner of the interface you'll find your bag in base value. This represents how much in base, your current investment is worth.

Now look to the left and in the center of the Gunbot interface (towards the top) you can find your remaining balance in Base. Add these together and if you have a number over "MG_INVESTMENT_LEVEL" then the difference is your Profits!

If you don't have a number over "MG_INVESTMENT_LEVEL" then you're currently invested to a point where your previous returns are not greater then the market drop of your current holdings.

You can technically still extract your profits at this point if you wish by withdrawing the amount machineGun has listed as it's profit inside the "Financials" section of the right-side pull-out custom UI. At that point, everything would work out to where you'd just earn your first profits over initial investment again once the entire current hand has been returned.

Though it's considered best practice to wait until you're above your overall "MG_INVESTMENT_LEVEL" before taking profits, much simpler, fool proof.


***

## When do I extract profits? How Often?

You can safely withdrawal profits anytime your "Balance in Base" + "Bag in Base" number is greater than your "MG_INVESTMENT_LEVEL". See the question directly above this one if you have questions about this.
    
If you have your bank account tied to the exchange you're trading on, then you could transfer directly from your Fiat or Stable Base via traditional banking wires. Most exchanges offer these for free with funds being guaranteed within a period of time, often 2-3 business days. Or in most cases can be instantly available at the cost of an expedition fee.
    
If that's not your thing then you can also withdrawal from your exchange directly to Crypto ATMs. These might not be available depending on where you live. If they are, they generally come with pretty heavy Know Your Customer (KYC) requirements as well HEFTY charges. See: very expensive. Though if you'd like hard currency in your hand immediately, these work wonders.
    
If your exchange has a Crypto backed Debit Card that works in your region then this is another great way to access and spend your profits. In this case, you can literally just check your exchange balance via their mobile application when you're out on the town. Anything over your "MG_INVESTMENT_LEVEL" can be swiped and spent live with no negative impact to your bots health or performance.

Thanks to the failsafe mechanisms built in, you could even overspend and still be fine. It will handicap your bot, lowering it's ability to create profits. Though it'll properly catch itself with the Capital Stage + Phase systems and adjust its spendings and holdings accordingly.

I bring this up to say, if you find yourself in a tough financial spot and aren't sure what to do, don't worry, machineGun will keep working with what you have. At that point, it will actually redirect profits back into itself until normal operation is resumed when it reaches your initial "MG_INVESTMENT_LEVEL".

This makes it more user friendly and adaptable to living in the modern era. Which when compared to other more traditional forms of investing, is pretty amazing!


***

## Does each pair need it's own funding?

Absolutely yes. Whatever you input for your "Investment Level" in the settings menu is required in totality for proper operation of that pair.

If you open up a second pair, you will need to have both the first and second "Investment Level" amounts available as Base in your account.

It's not designed to be piggy backed where multiple pairs all share the same amount of money with matching "MG_INVESTMENT_LEVEL" settings.

Example:

```
2x Pairs, each with an Investment Level of $5,000 = $10,000 required in Base
6x Pairs, each with an Investment Level of $1,000 = $6,000 required in Base
1x Pair, with an Investment Level of $20,000 = $20,000 required in Base
```

It's extremely important you set a realistic Investment Level depending on where you're trading and which pairs you've selected. This calculation is based on your minimum volumes to buy/sell. If you haven't read the [Understanding Stage & Phase Logic](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#understanding-stage--phase-logic), [Understanding Risk Reward Scenarios](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#understanding-risk-reward-scenarios), & [Understanding Minimum Volume to Sell](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#understanding-minimum-volume-to-sell) chapters of the manual yet, make sure you do!


***

## Can I deposit additional Base if bagged?   

Yes you absolutely can!

Let's say you underestimated the MVTS and forgot to check your current Risk Scenario before trading. So you accidently ended up running something really risky and wild for a bit, let's say a couple hundred steps instead of a couple thousand. OR let's say you unfortunately hit a giant market correction mid operation.

Whatever the reason you can always deposit more Base into your account and update your pair's "MG_INVESTMENT_LEVEL" to reflect the new amount. The Capital Stage and Phase system will both adjust appropriately to the new funds as soon as you resume trading.

This will lower your Capital Stages and raise your available Phases to allow greater purchasing power and risk tolerances again. Effectively allowing you to make more money in Flipper Mode or greatly lower your overall Unit Cost in DCA Mode.

Once your entire position has been returned, your account balance in Base will now exceed your new greater Investment Level you set. This can be really handy for digging out a position that jumped off a cliff. Effectively allowing you to buy out a bad position at profit if you have the extra capital.

Once you've gotten to a scale were you're running multiple markets everyday 24/7/365, you can actually keep a bit of money back and rotate it around your pairs helping your worst positions, one at a time, dig themselves out and return to proper operation printing money while hunting Unit Cost in Moon Mode.

***
