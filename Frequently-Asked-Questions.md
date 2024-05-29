
## Table Of Contents

1. [What exchanges are currently supported?]()
1. [What types of currency pairs can machineGun run?]()
1. [Why is machineGun Market Order only?]()
1. [How was I in profit yesterday, though I'm out today?]()
1. [When do I extract profits? How Often?]()
1. [Does each pair need it's own funding?]()
1. [Can I deposit additional Base if bagged?]()

***

## What exchanges are currently supported?

Every Spot exchange supported by Gunbot is supported by machineGun.
     
Complete List: https://www.gunbot.com/support/docs/about/supported-exchanges/

***


## What types of currency pairs can machineGun run?

Any Spot: Fiat, Stable, or Crypto works! Exchange is the limit!

***


## Why is machineGun Market Order only? 

This configuration is built on top of stepGridHybrid, which only allows Market Orders.

***

## How was I in profit yesterday, though I'm out today?

There is a number of ways in which you could view profits and when you're in profit. Every time you make a sell closing a position, you've made money. This returns investments + profits after fees. Every time you make a purchase, you're exchanging your Base Currency for a Crypto Currency and paying a small fee for so.

Once you've started holding a Cryptocurrency (your quote), it's value will change relative to your Base. If the value goes down then your overall account balance, as measured in Base, goes down.

Which means, it's completely possible to be over your "MG_INVESTMENT_LEVEL" one day. Then have machineGun purchase large amounts of Quote throughout the evening & overnight while you're not paying attention. Then wake up the next day to being significantly under "MG_INVESTMENT_LEVEL" if the markets have continued to decline.
    
So you might ask, "where's my previous profits!?" ..and don't worry they're still there. What you need to do is go to your Chart screen and look at the machineGun UI via the right-side pull-out menu. In the top right hand corner of our interface you'll find your bag in base value.

Now look to the left and in the center of the Gunbot interface there's your remaining balance in Base. Add these together and if you have a number over "MG_INVESTMENT_LEVEL" then the difference is your Profits!

If you don't have a number over "MG_INVESTMENT_LEVEL" then you're currently invested to a point where your previous returns are not greater then the market drop of your current assets. You can technically still extract your profits at this point if you wish by withdrawing the amount machineGun has listed as it's profit inside the "Financials" section of the right-side pull-out custom UI.

At that point, everything would work out to where you'd just break even across your initial investment again once the entire hand was returned. Though it's considered best practice to wait until you're above your overall "MG_INVESTMENT_LEVEL" before taking profit.

***


## When do I extract profits? How Often?

You can withdraw profits anytime your "Balances" + "Bag in Base" number is greater than "INVESTMENT_LEVEL".
     See the question directly above this one if you have questions about this process.
    
     If you have your bank account tied to the exchange you're trading on. Then you could transfer directly from your Fiat or Stable
     Base via traditional banking wires. Most exchanges offer these for free with funds being guaranteed within a period of time,
     often 2-3 business days. Or can be instantly available at the cost of some sort of fee.
    
     If that's not your thing then you can also withdrawal from your exchange directly to Crypto ATMs. These might not be available depending
     on where you live. If they are, they generally come with pretty heavy Know Your Customer (KYC) requirements as well HEFTY charges.
     See: very expensive. Though if you'd like hard currency in your hand immediately, these work wonders.
    
     If your exchange has a Crypto backed Debit card that works in your region then this is another great way to access and spend your profits.
     In this case, you can literally just check your exchange balance via their mobile application when you're out on the town.
     Anything over your INVESTMENT_LEVEL can be swiped and spent live with no negative impact to your bot s health or performance.
    
     Thanks to the failsafe mechanisms built into the bot, you could even overspend and still be fine. It will handicap your bot though, lowering
     it's ability to create profits. Though it'll properly catch itself with the Capital Stage + Phase system and adjust its spendings and holdings accordingly.
     I bring this up to say, if you find yourself in a tough financial spot and aren't sure what to do, don't worry, the machineGun will keep
     working with what you have. At that point, it will redirect profits back into itself until normal operation is resumed. 


***
## Does each pair need it's own funding?

***
## Can I deposit additional Base if bagged?   

***



