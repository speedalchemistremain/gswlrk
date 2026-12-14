> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# ASF Item Dispenser Plugin

# Introduction
This plugin lets you configure your bot(s) to accept incoming trade requests for specific type(s) of items from your inventory. Its main use is giving away your coupons to people who need them. I originally planned to make the plugin for coupons only, but decided a little flexibility wouldn't hurt, so you can specify any inventory you want to give away. Also, if your bot has `AcceptDonations` set in `TradingPreferences`, trade offers may include **any** items you will receive as a donation, in addition to the items you give away. It **will not**, however, accept "mixed" trade offers—that is, trades where someone wants both to exchange some items with you on a 1:1 basis and, at the same time, take some items you dispense.

## Installation
- Download `ItemDispenser.zip` from [latest release](https://github.com/CatPoweredPlugins/ItemDispenser/releases/latest).
- Unpack the downloaded .zip file into the `plugins` folder inside your ASF folder.
- (re)start ASF; you should get a message indicating that the plugin loaded successfully.

## Configuration
To use this plugin, you need to add a specific configuration parameter to your bot's configuration. The general structure of the parameter is shown below:
```
"Rudokhvist.DispenseItems" : [
                              { "AppID": 753, "ContextID": 3},
                              { "AppID": 753, "ContextID": 6, "Types": [ 2, 4 ]},
                              { "AppID": 440, "ContextID": 2}
                             ]
```
This is only an example structure—**don't use it on real bots**, or you may lose items you still need. In this structure:

`Rudokhvist.DispenseItems` is a parameter of the **array of objects** type. Each element specifies a Steam inventory and, optionally, the type of item to give away. Each element has up to three fields:

`AppID` is a **uint** field. It is the AppID of the application whose inventory you want to give away. This field is required.
`ContextID` is a **ulong** field. It is the ContextID of the inventory you want to give away. This field is required.
`Types` is a field of the **array of bytes** type. This field is optional and only makes sense if you plan to give away items from the Steam "Community" inventory. The applicable types are the same as in the ASF option [MatchableTypes](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration#matchabletypes).

With the example above, the plugin will accept trade requests for these items:
1. `{ "AppID": 753, "ContextID": 3}` — Steam coupons
2. `{ "AppID": 753, "ContextID": 6, "Types": [ 2, 4 ]}` — emoticons and profile backgrounds
3. `{ "AppID": 440, "ContextID": 2}` — any items from the Team Fortress 2 inventory

If you only want to give away coupons—the main use of this plugin—simply add the following structure to your bot's configuration (you can copy & paste it):

```
"Rudokhvist.DispenseItems" : [{ "AppID": 753, "ContextID": 3}]
```

### How to find AppID and ContextID?
It's simple—just follow these steps:
1. Open the inventory you plan to give away in your browser and select any item.
2. Copy the item link and paste it into Notepad, or, if your browser shows the link when you hover over it, just look at it.
3. The link will have three numbers after the `#` character, separated by `_`. You need the first two; those are AppID and ContextID, respectively. See the following image for a clearer explanation:
![AppID and ContextID](https://i.imgur.com/85yUCAX.png)
![downloads](https://img.shields.io/github/downloads/CatPoweredPlugins/ItemDispenser/total.svg?style=social)
[![PayPal donate](https://img.shields.io/badge/PayPal-donate-00457c.svg?logo=paypal&logoColor=rgb(1,63,113))](https://www.paypal.com/donate/?business=SX99L4RVR8ZKS&no_recurring=0&item_name=Your+donations+help+me+to+keep+working+on+existing+and+future+plugins+for+ASF.+I+really+appreciate+this%21&currency_code=USD)
[![Ko-Fi donate](https://img.shields.io/badge/Ko%E2%80%91Fi-donate-ef5d5a.svg?logo=ko-fi)](https://ko-fi.com/rudokhvist)
[![BTC donate](https://img.shields.io/badge/BTC-donate-f7931a.svg?logo=bitcoin)](https://www.blockchain.com/explorer/addresses/btc/bc1q8f3zcss5j6gq7hpvum0nzxvfgnm5f8mtxflfxh)
[![LTC donate](https://img.shields.io/badge/LTC-donate-485fc7.svg?logo=litecoin&logoColor=rgb(92,115,219))](https://litecoinblockexplorer.net/address/LRFrKDFhyEgv7PKb2vFrdYBP7ibUg898Vk)
[![Steam donate](https://img.shields.io/badge/Steam-donate-000000.svg?logo=steam)](https://steamcommunity.com/tradeoffer/new/?partner=95843925&token=NTWfCz_R)


---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
