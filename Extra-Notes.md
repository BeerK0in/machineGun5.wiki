
## Table Of Contents

1. [UI Buy/Sell Notifications Spam](https://github.com/BeerK0in/machineGun5/wiki/Extra-Notes#ui-buysell-notifications-spam)
1. [Utilizing Multiple AutoConfig Files Simultaneously](https://github.com/BeerK0in/machineGun5/wiki/Extra-Notes#utilizing-multiple-autoconfig-files-simultaneously)
1. [Close Mode Fuck Up Trades](https://github.com/BeerK0in/machineGun5/wiki/Extra-Notes#close-mode-fuck-up-trades)
1. [Changing Exchange Fees](https://github.com/BeerK0in/machineGun5/wiki/Extra-Notes#changing-exchange-fees)
1. [Manual Config.js Interactions](https://github.com/BeerK0in/machineGun5/wiki/Extra-Notes#manual-configjs-interactions)


***


## UI Buy/Sell Notifications Spam

A couple of users have reported that their machineGuns are broken as it's constantly spamming them with notifications in the bottom right hand of the screen.

This turns out to be normal operation and what you're seeing is the underlying system changing, as it's suppose to, as new data comes in. Though I understand it can be annoying to get notifications constantly.

If you don't want to see any notifications at all, then you can go to the "bot" section of your config.js file, and turn:

"SHOW_ORDER_NOTIFICATIONS": true, to false. 

Please note, this will turn off buy & sell notifications as well! Not just the extra notifications generated from the underlying mechanics changing.


***


## Utilizing Multiple AutoConfig Files Simultaneously

Hey everybody, been a couple users who have fallen into rough times while trying to utilize multiple AutoConfig strategies inside the same installation of Gunbot. This is happening because Gunbot can only run one AutoConfig file at a time.

In order to properly run both machineGun and say GTrend, or any other AutoConfig you like, simultaneously, then you’ll need to run multiple instances of Gunbot. This is covered inside the official Gunbot documentation here:

https://www.gunbot.com/support/guides/advanced-features/multiple-instances/

In short, what you’re doing is creating new installations of the bot, for each separate AutoConfig file you want to run. Inside each instance will be the pairs you’re trading with that AutoConfig and only that AutoConfig.

In the next will be the pairs you’re trading with a different AutoConfig file and so on. This is important because it allows each AutoConfig file to operate independently and prevents collision from occurring.

To make the management of multiple clients easier, the Gunbot staff has recently released a Monitoring tool you can use to watch all your different instances at once from a single location. You can check it out here: 

https://www.gunbot.com/blog/gunbot-monitor-for-power-users/ 

And if you want to support Team machineGun you can grab a copy using our OTC link here:

https://checkout.gunbot.com/goblin/monit

Now let’s talk about debugging a current install if you’ve already tried to double AutoConfig and currently have a broken bot. This is going to require you to edit your config.js file found inside your Gunbot installation directly. You can do this with a normal text editor, it does not require anything special.

What you’ll find if you scroll down to the “strategies” section is probably something like this:

![image](https://github.com/user-attachments/assets/b3abec06-1290-4a91-b5ab-dcd52c8c5425)

This is what is breaking your installation and we simply need to clean it up to where only machineGun is the remaining AutoConfig utilizing strategy. By removing the others, it should end up looking like this:

![image](https://github.com/user-attachments/assets/318c7450-4171-45f5-9b6c-ddcdc5e90af0)

Make sure you save the changes you’ve made. Now your bot is fixed and you can proceed with setting up multiple instances as outlined above. After you’ve done this, you can get back to trading!

Extra notes about pair cycling times and temp bans from hammering your exchange via multiple clients can be found on our Wiki here:

https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#understanding-pair-cycling-times

It’s not a long chapter and I can recommend giving it a read so you can better understand how to configure delay times across the exchanges you’re using. 


***


## Close Mode Fuck Up Trades

 If you happened to miss this part of the Technical Manual, then give [Understanding Operation Modes](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#understanding-operation-modes) a read through. Here's a snippet from the end of the chapter:

 One thing I'd like to discuss that happens when you're closing entire positions in profit thanks to Unit Cost... Fuck Up Trades.

 Yes. I said it. The big bad Fuck Up. When you close a prolonged position that has travelled increasingly long distances across the markets, you're going to have positions you acquired way at the top and some way at the bottom. 

 Now you're never going to close at a loss, we don't do that, but the way your Dashboard and trade logs will show this is actually pretty interesting. You'll see multiple trades will be listed, all from the same exact second and transaction.

 Here it'll show all the trades that closed in profit and all the trades that closed out of position at a loss. Add it up and the profit will always outweigh the loss or we wouldn't have done it.

 This is the power of Unit Cost; we can work a position down until we're returning our entire investment at profit. Though in your stats screen, you will now see a Fuck Up trade listed for the sum of the out of position units just traded during the return.


***


## Changing Exchange Fees

So here's a really interesting situation with Gunbot. The entire dashboard is calculated using what you've entered in for "TRADING_FEES". So if you change that number, all the information in your dashboard and trade history will change as well.

This is particularly difficult for users on exchanges like Coinbase because they generally change fee tiers quite regularly. Though I want to stress this process actually has a more serious consequence if done incorrectly then most users expect.

If you're currently inside the middle of an investment when the fee tier changes, then you have orders that you paid the older higher amount on, still left in your orderbook.

If you changed to the new lower amount before returning your entire hand, then it would miscalculate how much it cost you to trade them in the first place. Meaning you could very easily sell the entire position at a loss.

So, a couple of things need to happen before you update the "TRADING_FEES" setting.

1.) You need to turn "STOP_AFTER_SELL" true. This can be found in the [General Management](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#settings-general-management) section of the trade settings menu. Make sure you stop trading before making any changes. Also make sure to save changes after making them.

2.) Wait for the entire position to be closed at profit. It will stop cycling the pair once it's properly exited and finished.

3.) If you need to log any information the dashboard screen has to offer you then this is the time to do it. It's the last time you'll see those stats.

4.) Change your "TRADING_FEES" to your new tier value. If you have two different ones, always use the highest one. Save changes.

5.) Return to the [General Management](https://github.com/BeerK0in/machineGun5/wiki/Technical-Manual#settings-general-management) section of the trade settings menu. If Stop After Sell is still activated, disable it. Save changes.

6.) Now we'll need to add a new timestamp to the "IGNORE_TRADES_BEFORE" setting. This is a timestamp in milliseconds, that represents the cutoff point for Gunbot going back and adding trade history. This reflects the information you see in your dashboard screen and directly impacts your PNL calculations.

Since we're returning to the market, we want to make sure the timestamp is right before you start trading with the new "TRADING_FEES" set. Use [www.currentmillis.com](http://www.currentmillis.com/) to generate the proper timestamp. Save changes.

7.) Finally we can press the Start Trading button and return to the markets with a new exchange fee set. Your dashboard will now be reset but all data moving forward will be correct. 

Repeat this process for each time you need to change your exchange fee to ensure not just proper bot operation but proper data handling and accuracy.

***


## Manual Config.js Interactions

This is an extensive list of all the settings required inside Config.js for machineGun to operate correctly. I’ve only included them here for testing and debugging purposes.

These are all automatically generated for you when you first cycle a pair and there is zero reason you should need to manually interact with these settings.

Please use caution when doing such.

```
"MG_AUTO_STRATEGY_SETTINGS": true,
"MG_INVESTMENT_LEVEL": "0",
"MG_RISK_SCENARIO_AGGRESSION_PERCENTAGE": "100",
"MG_RISK_SCENARIO_CUSTOM_MAX_BUY_COUNT": "0",
"MG_DCA_MODE_MIN_CAPITAL_STAGE": "3",
"MG_FLIPPER_MODE_MIN_CAPITAL_STAGE": "6",
"MG_CLOSE_MODE_OVERRIDE_MIN_CAPITAL_STAGE": "3",
"MG_CLOSE_MODE_OVERRIDE_MIN_ROE": "-0.5",
"MG_CLOSE_MODE_OVERRIDE_BASED_ON_UNIT_COST": true,
"MG_GAIN_MOON_MODE": "0.5",
"MG_GAIN_DCA_MODE": "0.5",
"MG_GAIN_FLIPPER_MODE": "0.25",
"MG_GAIN_CLOSE_MODE_OVERRIDE": "0.75",
"MG_RISK_TUNING_MOON_ABOVE_AVERAGE_MULTIPLIER": "1",
"MG_RISK_TUNING_MOON_BELOW_AVERAGE_MULTIPLIER": "2",
"MG_RISK_TUNING_DCA_ABOVE_AVERAGE_MULTIPLIER": "0.5",
"MG_RISK_TUNING_DCA_BELOW_AVERAGE_MULTIPLIER": "1.5",
"MG_RISK_TUNING_FLIPPER_ABOVE_AVERAGE_MULTIPLIER": "0.5",
"MG_RISK_TUNING_FLIPPER_BELOW_AVERAGE_MULTIPLIER": "1",
"MG_RISK_TUNING_AVERAGE_OFFSET": "1",
"MG_RISK_TUNING_AVERAGE_LENGTH": "96",
"MG_BULL_ARTILLERY": true,
"MG_BULL_ARTILLERY_TL_MULTIPLIER": "10",
"MG_BULL_ARTILLERY_RSI_LENGTH": "10",
"MG_BULL_ARTILLERY_RSI_SIGNAL_LENGTH": "10",
"MG_BULL_ARTILLERY_RSI_UPPER_LIMIT": "45",
"MG_BULL_ARTILLERY_RSI_SIGNAL_UPPER_LIMIT": "20",
"MG_DIP_ARTILLERY": true,
"MG_DIP_ARTILLERY_TL_MULTIPLIER": "5",
"MG_DIP_ARTILLERY_MACD_TRIGGER_LOCK_TL_MULTIPLIER": "10",
"MG_DIP_ARTILLERY_MODE": "MACD",
"MG_DIP_ARTILLERY_MACD_TRIGGER_LOCK_MAX_ROE": "-2",
"MG_DIP_ARTILLERY_MACD_AVERAGE_DOWN_OFFSET": "3",
"MG_DIP_ARTILLERY_MACD_AVERAGE_DOWN_LENGTH": "96",
"MG_DIP_ARTILLERY_MACD_AVERAGE_DOWN_HISTOGRAM_MULTIPLIER": "12",
"MG_DIP_ARTILLERY_MACD_AVERAGE_DOWN_MACD_MULTIPLIER": "18",
"MG_DIP_ARTILLERY_MACD_FAST_LENGTH": "12",
"MG_DIP_ARTILLERY_MACD_SLOW_LENGTH": "26",
"MG_DIP_ARTILLERY_MACD_SIGNAL_LENGTH": "9",
"MG_DIP_ARTILLERY_VIX_LOWEST_LENGTH": "96",
"MG_WICK_SNIPER": true,
"MG_WICK_SNIPER_CANDLE_DISTANCE": "1",
"MG_WICK_SNIPER_PERCENTAGE": "1.5",
"MG_FLOOD_PROTECTION": true,
"MG_FLOOD_CANDLE_DISTANCE": "1",
"MG_FLOOD_PERCENTAGE_SMIIO_RISING": "0.5",
"MG_FLOOD_PERCENTAGE_SMIIO_FALLING": "1",
"MG_WATERFALL_PROTECTION": true,
"MG_WATERFALL_CANDLE_DISTANCE": "1",
"MG_WATERFALL_PERCENTAGE_SMIIO_FALLING": "0.1",
"MG_WATERFALL_PERCENTAGE_SMIIO_RISING": "1",
"MG_RIVER_BUY_PROTECTION": true,
"MG_RIVER_BUY_PROTECTION_LENGTH": "96",
"MG_RIVER_BUY_PROTECTION_OFFSET": "3",
"MG_RIVER_BUY_PROTECTION_TRIGGER": "-1.5",
"MG_CLIMB_GAIN_MODIFIER": true,
"MG_CLIMB_GAIN_MODIFIER_LENGTH": "96",
"MG_CLIMB_GAIN_MODIFIER_OFFSET": "3",
"MG_CLIMB_GAIN_MODIFIER_TRIGGER": "1.5",
"MG_CLIMB_GAIN_MODIFIER_MULTIPLIER": "1.5",
"MG_FREEFALL_BUY_PROTECTION": true,
"MG_FREEFALL_BUY_PROTECTION_LENGTH": "12",
"MG_FREEFALL_BUY_PROTECTION_OFFSET": "1",
"MG_FREEFALL_BUY_PROTECTION_TRIGGER": "-1.5",
"MG_FREEFALL_BUY_PROTECTION_MIN_PERCENT": "8.33",
"MG_UNIT_COST_BUY_PROTECTION_MAX_ROE": "0",
"MG_UNIT_COST_SELL_PROTECTION_MIN_ROE": "0",
"MG_UNIT_COST_BUY_PROTECTION_MAX_CAPITAL_STAGE": "10",
"MG_UNIT_COST_SELL_PROTECTION_MAX_CAPITAL_STAGE": "5",
"MG_UNIT_COST_ANTILAG_LENGTH": "12",
"MG_UNIT_COST_ANTILAG_OFFSET": "1",
"MG_UNIT_COST_ANTILAG_MIN_PERCENT": "100",
"MG_SMIIO_BUY_PROTECTION": true,
"MG_SMIIO_SELL_PROTECTION": true,
"MG_SMIIO_PHASE_PROTECTION": true,
"MG_SMIIO_BULL_PROTECTION": false,
"MG_SMIIO_DIP_PROTECTION": false,
"MG_SMIIO_WATERFALL_PROTECTION": true,
"MG_SMIIO_FLOOD_PROTECTION": true,
"MG_SMIIO_SIGNAL_BUY_PROTECTION_MIN_CAPITAL_STAGE": "1",
"MG_SMIIO_FAST_LENGTH": "5",
"MG_SMIIO_SLOW_LENGTH": "20",
"MG_SMIIO_SIGNAL_LENGTH": "5",
"MG_KVO_BUY_PROTECTION_MIN_CAPITAL_STAGE": "1",
"MG_KVO_SELL_PROTECTION_MIN_CAPITAL_STAGE": "6",
"MG_KVO_ANTILAG_LENGTH": "12",
"MG_KVO_ANTILAG_OFFSET": "1",
"MG_KVO_ANTILAG_MIN_PERCENT": "100",
"MG_KVO_FAST_LENGTH": "34",
"MG_KVO_SLOW_LENGTH": "55",
"MG_KVO_SIGNAL_LENGTH": "39",
"MG_CMO_LENGTH": "9",
"MG_MANUAL_MVTS": "0",
"__TIME__": "0",
"STOP_AFTER_SELL": false,
"IGNORE_TRADES_BEFORE": 0,
"KEEP_QUOTE": 0,
"FOREVER_BAGS": false,
"BUY_ENABLED": false,
"SELL_ENABLED": false,
"TREND_BASIC": true,
"TREND_PLUS": true,
"USE_PSR": true,
"AUTO_STEP_SIZE": false,
"AUTO_TREND_ORDERS": false,
"CUSTOM_TRADING_RANGE_MODE": false,
"DYNAMIC_EXIT_LOGIC": false,
"DYNAMIC_SL": false,
"ENFORCE_STEP": false,
"PARTIAL_SELL_CAP": false,
"PCT_SELL_TRAILING_RANGE": true,
"PCT_STEP_SIZE": true,
"PCT_TRAILING_RANGE": true,
"PULLBACK_MODE": false,
"TA_MODE": false,
"TREND_ORDERS": false,
"TREND_SYNC": false,
"TREND_TRAILING": false,
"unit_cost": true,
"USE_TLR": false,
"VOLATILITY_MODE": false,
"PARTIAL_SELL_RATIO": "0",
"TREND_TRAILING_BEARISH_MULTIPLIER": "10",
"TREND_TRAILING_MULTIPLIER": "10",
"TRAILING_MULTIPLIER": "10",
"SELL_STEP_MULTIPLIER": "2",
"STEP_SIZE": "0.000001",
"MIN_STEP_PCT": "0",
"CUSTOM_TRAILING_RANGE": "0.01",
"CUSTOM_SELL_TRAILING_RANGE": "0.01",
"MIN_VOLUME_TO_BUY": 0.000001,
"MIN_VOLUME_TO_SELL": 0.000001,
"PERIOD": "5",
"GAIN": "0.01",
"GAIN_PARTIAL": "0.01",
"TRADING_LIMIT": 0.1,
"SMAPERIOD": "96",
"ATR_PERIOD": "1",
"MAX_BUY_COUNT": "9999999",
"MAX_INVESTMENT": "0.1"
"BUY_METHOD": "stepgridhybrid",
"SELL_METHOD": "stepgridhybrid"
```

***