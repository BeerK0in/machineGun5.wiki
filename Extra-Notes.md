
## Table Of Contents

1. [Pair Cycling Times](https://github.com/BeerK0in/machineGun5/wiki/Extra-Notes#pair-cycling-times)
1. [UI Buy/Sell Notifications Spam](https://github.com/BeerK0in/machineGun5/wiki/Extra-Notes#ui-buysell-notifications-spam)
1. [Close Mode Fuck Up Trades](https://github.com/BeerK0in/machineGun5/wiki/Extra-Notes#close-mode-fuck-up-trades)
1. [Exchange Fees & Changing Them](https://github.com/BeerK0in/machineGun5/wiki/Extra-Notes#exchange-fees--changing-them)
1. [Manual Config.js Interactions](https://github.com/BeerK0in/machineGun5/wiki/Extra-Notes#manual-configjs-interactions)


***


## Pair Cycling Times

A user asked the other day in the official machineGun Telegram group if there was any advantage or disadvantage to running 20-30 pairs within a single instance of Gunbot. This is actually a great question and I thought it deserved a place in the manual, so let's talk about pair cycling.

Let's say it takes 8 seconds to get data you requested from an exchange. (that's what I'm generally getting right now on Coinbase) Then you also add your exchange delay value, which for a lot of users is around 2 seconds. (depends on exchange)

This means you have 10 seconds of time invested in a single pair cycle. Afterwards Gunbot will cycle the next pair and so on until it's finished all your pairs, at which it'll start back at the beginning. Meaning you're making it through 6 pairs per minute.

If you had 20 pairs running, this would mean there's a 3+ minute cycle time before you get back to your first pair. This is really anti-machineGun behavior and will cost you greatly in terms of performance. I cannot state enough how terrible this will be for your end results.

To help get around this, you should split your pairs up across multiple instances of the bot. Keep increasing the amount until you get temp banned for hammering your exchange. This will tell you how many pairs you can cycle at the same time simultaneously.

Dial it back down by a client once you've found the limit and after that add additional pairs to each of those clients. Spread them out evenly making sure each gets two pairs before any gets three pairs, etc.

This is the fastest you can possible run Gunbot / machineGun on your exchange with multiple pairs. Hopefully web sockets will help this a lot once it's completely integrated into Gunbot. Though for the time being, this is how you should go about trading multiple pairs.


***


## UI Buy/Sell Notifications Spam


***


## Close Mode Fuck Up Trades


***


## Exchange Fees & Changing Them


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
"MG_CLOSE_MODE_OVERRIDE_MIN_ROE": "-1",
"MG_CLOSE_MODE_OVERRIDE_BASED_ON_UNIT_COST": true,
"MG_GAIN_MOON_MODE": "0.5",
"MG_GAIN_DCA_MODE": "0.5",
"MG_GAIN_FLIPPER_MODE": "0.25",
"MG_GAIN_CLOSE_MODE_OVERRIDE": "1",
"MG_RISK_TUNING_MOON_ABOVE_AVERAGE_MULTIPLIER": "1",
"MG_RISK_TUNING_MOON_BELOW_AVERAGE_MULTIPLIER": "2",
"MG_RISK_TUNING_DCA_ABOVE_AVERAGE_MULTIPLIER": "0.5",
"MG_RISK_TUNING_DCA_BELOW_AVERAGE_MULTIPLIER": "2",
"MG_RISK_TUNING_FLIPPER_ABOVE_AVERAGE_MULTIPLIER": "0.5",
"MG_RISK_TUNING_FLIPPER_BELOW_AVERAGE_MULTIPLIER": "1",
"MG_RISK_TUNING_AVERAGE_OFFSET": "1",
"MG_RISK_TUNING_AVERAGE_LENGTH": "90",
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
"MG_DIP_ARTILLERY_MACD_AVERAGE_DOWN_OFFSET": "10",
"MG_DIP_ARTILLERY_MACD_AVERAGE_DOWN_LENGTH": "90",
"MG_DIP_ARTILLERY_MACD_AVERAGE_DOWN_HISTOGRAM_MULTIPLIER": "12",
"MG_DIP_ARTILLERY_MACD_AVERAGE_DOWN_MACD_MULTIPLIER": "18",
"MG_DIP_ARTILLERY_MACD_FAST_LENGTH": "12",
"MG_DIP_ARTILLERY_MACD_SLOW_LENGTH": "26",
"MG_DIP_ARTILLERY_MACD_SIGNAL_LENGTH": "9",
"MG_DIP_ARTILLERY_VIX_LOWEST_LENGTH": "100",
"MG_WICK_SNIPER": true,
"MG_WICK_SNIPER_CANDLE_DISTANCE": "1",
"MG_WICK_SNIPER_PERCENTAGE": "1",
"MG_FLOOD_PROTECTION": true,
"MG_FLOOD_CANDLE_DISTANCE": "1",
"MG_FLOOD_PERCENTAGE_SMIIO_RISING": "0.5",
"MG_FLOOD_PERCENTAGE_SMIIO_FALLING": "1",
"MG_WATERFALL_PROTECTION": true,
"MG_WATERFALL_CANDLE_DISTANCE": "1",
"MG_WATERFALL_PERCENTAGE_SMIIO_FALLING": "0.1",
"MG_WATERFALL_PERCENTAGE_SMIIO_RISING": "1",
"MG_RIVER_BUY_PROTECTION": true,
"MG_RIVER_BUY_PROTECTION_LENGTH": "10",
"MG_RIVER_BUY_PROTECTION_OFFSET": "80",
"MG_RIVER_BUY_PROTECTION_TRIGGER": "-1.5",
"MG_CLIMB_GAIN_MODIFIER": true,
"MG_CLIMB_GAIN_MODIFIER_LENGTH": "10",
"MG_CLIMB_GAIN_MODIFIER_OFFSET": "80",
"MG_CLIMB_GAIN_MODIFIER_TRIGGER": "1.5",
"MG_CLIMB_GAIN_MODIFIER_MULTIPLIER": "2",
"MG_FREEFALL_BUY_PROTECTION": true,
"MG_FREEFALL_BUY_PROTECTION_LENGTH": "60",
"MG_FREEFALL_BUY_PROTECTION_OFFSET": "1",
"MG_FREEFALL_BUY_PROTECTION_TRIGGER": "-1.5",
"MG_FREEFALL_BUY_PROTECTION_MIN_PERCENT": "5",
"MG_UNIT_COST_BUY_PROTECTION_MAX_ROE": "0",
"MG_UNIT_COST_SELL_PROTECTION_MIN_ROE": "0",
"MG_UNIT_COST_BUY_PROTECTION_MAX_CAPITAL_STAGE": "10",
"MG_UNIT_COST_SELL_PROTECTION_MAX_CAPITAL_STAGE": "5",
"MG_UNIT_COST_ANTILAG_LENGTH": "30",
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
"MG_KVO_SELL_PROTECTION_MIN_CAPITAL_STAGE": "1",
"MG_KVO_ANTILAG_LENGTH": "30",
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
"PERIOD": "1",
"GAIN": "0.01",
"GAIN_PARTIAL": "0.01",
"TRADING_LIMIT": 0.1,
"SMAPERIOD": "30",
"ATR_PERIOD": "1",
"MAX_BUY_COUNT": "9999999",
"MAX_INVESTMENT": "0.1"
"BUY_METHOD": "stepgridhybrid",
"SELL_METHOD": "stepgridhybrid"
```

***