# **Core Algorithm**
At its core, the app takes rows of transaction history in an ad hoc format, supplied from third party source, and transforms the data into a normalised format. We can then retrieve that data to run various tax calculations and product exportable reports.
# **Imports**
User can import via CSV or API formats. 
###### **Example 1**

|**Transaction Date**|**Type**|**Market**|**Amount**|**Rate inc. fee**|**Rate ex. fee**|**Fee**|**Fee AUD (inc GST)**|**GST AUD**|**Total AUD**|**Total (inc GST)**|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|11/01/2018 09:57 AM|Sell|BCH/AUD|0.31310115|4027.44|4152|38.99987924 AUD|39|3.55|1261|1260.99609556 AUD|
In example 1, the user has sold BCH to AUD. The format is already in the user's local currency (also referred to as fiat). We can rely on the market price of the exchange given under Rate ex. fee
###### **Example 2**

|Transaction Date|Type|Market|Amount|Rate inc. fee|Rate ex. fee|Fee|Fee AUD (inc GST)|GST AUD|Total AUD|Total (inc GST)|
| :- | :- | :- | :- | :- | :- | :- | :- | :- | :- | :- |
|01/11/2018 09:54 AM|Sell|GAS/TRX|0.01289725|219.43504249|221.65155807|0.02858696 TRX|0|0|0.09|2.83010860 TRX|
In example 2, user has sold GAS for TRX. There is no reference to AUD or any other fiat value. We need to decide what is the most reliable cryptocurrency (some cryptocurrencies are not liquid and their price information is not very accurate), get the rate of that cryptocurrency at the time of the transaction (or as close as possible) and then record this price in the app. Fortunately, the core algorithm mostly handles this for us.
## **Adding a new import data source:**
When adding support for a new data source we must specify the mapping of the ad-hoc exchange to the entry point of the core algorithm, the TransactionEntry
```javascript
export type TransactionEntry = {

`  `id: string;

`  `baseCurrency: string;

`  `baseQuantity: number;

`  `baseTrade: Trade;

`  `timestamp: number;

`  `fee?: number;

`  `feeCurrency?: string;

`  `exchangeName?: string; // the name of the exchange

`  `from?: string;

`  `to?: string;

`  `localCurrency: LocalCurrency;

`  `referencePrice?: ReferencePrice; // e.g. if market is ETH/BTC but exchange gives us reference price in AUD

`  `quoteCurrency?: string;

`  `quotePrice?: number; // quotePrice for 1 baseQuantity e.g. \*10,000\* for 1 BTC

`  `description?: string; // optional description for the transaction
```
};
### **ID**
If id is not available we generate a “hash” of the row to form the id, so that the id is consistent given the same row input (that way we can identify duplicates between CSV files, e.g. if you import the CSV again at a later date where there are new and old trades). You can think of a hash as a compression of the row.

**Note:** Where possible set the id as the ‘blockchain hash' so we can match transactions between different exchanges.
### **Base Currency vs Quote Currency**
The baseCurrency and quoteCurrency is standard terminology in FOREX markets:

<https://www.investopedia.com/terms/c/currencypair.asp>

It is easy to confuse the baseCurrency and quoteCurrency, especially when trading crypto to crypto, where there is no reference price in [fiat](https://www.investopedia.com/terms/f/fiatmoney.asp) dollars. 
##### **Base Currency and Base Trade**
The baseCurrency is the currency that you are executing on and is usually the prefix in the standard ticker format BASE/QUOTE. When we say executing on, this refers to what you are doing with the transaction. E.g. You can either execute a buy or sell of BTC on a cryptocurrency exchange. Therefore the baseCurrency and baseTrade are linked. The baseTrade is the operation you are executing on the baseCurrency. 
##### **Quote Currency and Quote Price**
The quoteCurrency is what we represent the value of the baseCurrency in. For example, if we say BTC is worth AUD 10,000, then the quote currency is AUD. You always need a quote currency as a reference point to compare the asset. For example, we could also say BTC is worth 5000 snickers bars, in which case the quote currency is snickers bars. The quotePrice is the value of **1 unit** of the baseCurrency. This is important to note since many exchanges will show you output for how much the user spent for x amount of the base currency, and not the single unit price. 
##### **“Flipping” Transactions**
Importantly, some exchanges might provide a non-desirable format such as BTC/ALT, SELL where the quoteCurrency is a non-liquid asset. When making conversions to fiat currency, we look at the quotePrice and try to convert that to the user's local currency. In this case, ALT is a non-liquid asset and would give us a less accurate price compared to BTC. So what we can do is “flip” the transaction. ALT/BTC, BUY is the same transaction, just flipped. We then have to invert the price and quantity to also match this new format.
### **BaseQuantity & Fee**
**TODO: INFO FOR TRADE.BUY & TRADE.SELL & - What about Trade.RealisedPNL, Trade.Income etc?**

For all transactions other than Trade.Buy or Trade.Sell the baseQuantity is the quantity (of the underlying baseCurrency) **that was actually transferred**. This **excludes** any fees paid if the feeCurrency is the same currency as the underlying baseCurrency (please see the section at the end of the document if the feeCurrency is different from the baseCurrency). Below are some examples to illustrate the idea:

Example 1:

- Before this transaction:
  - I have 10 BTC in my exchange account
  - I have 0 BTC in my personal BTC wallet
- When parsing the transactions, the exchange says that I have withdrawn 1.1 BTC from my exchange account, and paid a 0.1 BTC fee to the exchange to do so.
- Checking the personal BTC wallet, we see that it has a balance of 1 BTC
- Hence, as a result, 1.1 BTC will come out of my account, 1 BTC will go to my personal BTC wallet, and 0.1 BTC will be paid to the exchange (as the fee)
- *What this means is that the exchange has **NOT** separated the fee quantity from the withdrawal quantity for us, so we need to separate this out manually*
- We should set the baseQuantity here as 1 BTC since 1 BTC is actually being transferred from the exchange into my personal BTC wallet
- We should set the fee to 0.1 BTC since the fee paid to the exchange is 0.1 BTC
- After this transaction:
  - Our balance in the exchange account after this transaction will be 8.9 BTC
  - Our balance in the personal BTC wallet after this transaction will be 1 BTC

Example 2:

- Before this transaction:
  - I have 100 ETH in my exchange account
  - I have 0 ETH in my personal ETH wallet
- When parsing the transactions, the exchange says that I have withdrawn 99 ETH from my exchange account, and paid a 1 ETH fee to do so
- Checking the personal ETH wallet, we see that it has 99 ETH after the transaction
- *What this means is that the exchange has already separated the fee quantity from the withdrawal quantity for us*
- We should set the baseQuantity to 99 ETH since 99 ETH is actually being transferred from the exchange into my personal ETH wallet
- We should set the fee to 1 ETH since 1 ETH is being paid to the exchange to execute this transaction
- After this transaction:
  - Our balance remaining in the exchange account after this transaction will be 0 ETH
  - Our balance remaining in the personal ETH wallet after this transaction will be 99 ETH
### **Timestamp**
It is important to detail the timezone of the data format. Most exchanges will represent the time in UTC format, however, some exchanges will show the time in their own local format, whilst other exchanges will show the format in the user's local format. You can usually tell if it is a UTC timestamp, or if it has a timezone associated with it. If you are unsure of the timezone, you can often google online to see if it is user-specific or a fixed timezone, or contact support. We store the time in UTC format and perform calculations on all transactions in UTC time. When we display it to the user it should be in the user's local time format according to the browser.

Here are some examples of different timestamp formats, where ZZZZ represents the timezone offset.

|yyyy-MM-dd'T'HH:mm:ss\*SSSZZZZ|2018-08-20'T'13:20:10\*633+0000|
| :- | :- |
|yyyy MMM dd HH:mm:ss.SSS zzz|2017 Mar 03 05:12:41.211 PDT|
|MMM dd HH:mm:ss ZZZZ yyyy|Jan 21 18:20:11 +0000 2017|
|dd/MMM/yyyy:HH:mm:ss ZZZZ|19/Apr/2017:06:36:15 -0700|
Once we have the UTC time and any offset information we store it as a [unix timestamp](https://www.unixtimestamp.com/).
### **From vs To**
If the user is trading on an exchange, the from and to fields will be the same as the exchange name. However, the user might also transfer to and from a third party or another account. In this case the from is the party or wallet ID of the source of the transaction, and the to is the source of the recipient. If it is unknown we set the field as unknown, for the user to edit later.
### **Reference Price**
export interface ReferencePrice {

`  `[quoteTicker: string]: { pricePerUnit: number; priceCurrency: string };

}

Sometimes a crypto-crypto transaction will have an associated reference price which can help with accurately determining the value of the transactions. This is particularly valuable if the reference price is in the user's local currency. In this case, we set the quoteTicker to be the cryptocurrency we have a reference to and fill out the associated pricePerUnit and priceCurrency.
### **Additional Fields**
localCurrency is defined by the user account and is not of a concern

description is an optional parameter usually defined by the user, or when we want to capture specific detailed information to display to the user.
## **Trade Types**
```javascript
export enum Trade {

`  `Buy = "buy",

`  `ZeroCostBuy = "notAvailable",

`  `Sell = "sell",

`  `In = "in", // raise warning

`  `Out = "out", // raise warning

`  `Deposit = "deposit", // don't handle

`  `Withdrawal = "withdrawal", // don't handle

`  `Airdrop = "airdrop", // buy/0

`  `ChainSplit = "chainSplit", // buy/0

`  `Lost = "lost", // sell/0

`  `Stolen = "stolen", // sell/0

`  `PersonalUse = "personalUse", // sell/ same as purchase price

`  `Staking = "staking", // buy/@market rate + add market rate as assessible income

`  `Mining = "mining", // buy/0

`  `Interest = "interest", // e.g. interest from lending crypo

`  `Reward = "reward", // e.g. reward for some activity e.g. card cashback

`  `Fee = "fee", // used to cover fee transactions (e.g. gas fees generated by eth)

`  `Long = "long", // CFD, margin, future etc

`  `Short = "short", // CFD, margin, future et  RealisedProfit = "realisedProfit", // CFD, margin, futures etc realised profit

`  `RealisedProfit = "realisedProfit", // CFD, margin, futures etc realised profit

`  `RealisedLoss = "realisedLoss", // CFD, margin, futures etc realised loss

`  `MarginFee = "marginFee", // CFD, margin, futures etc fee

}
```

Usually, a trade would be a buy or sell. If a user transfers funds into an exchange that is a deposit, with withdrawal being outgoing transfers. There are additional transaction types that have various tax implications. Refer to <https://cryptotaxcalculator.io/guides/crypto-tax-australia> for now.
## **Transaction Record**
Once the algorithm parses the transaction, it will go through a series of transformations before being normalized into a singular transaction record, with all prices in the user's local currency.
```javascript
export type TransactionRecord = {

`  `id: string;

`  `timestamp: number;

`  `currency: string; // e.g. BTC, ETH, USDT

`  `trade: Trade; // buy || sell

`  `from: string; // binance, 0x3254...

`  `to: string; // binance, 0x3254...

`  `quantity: number; // amount of currency going in/out

`  `price: number; //  in local price defined by user profile

`  `fee: number; // in local currency e.g. AUD

`  `fromName?: string; // user input

`  `toName?: string; // user input

`  `description?: string; // optional description for the transaction record

};
```

Notice how there is only a single currency in the record. In the case of crypto to crypto transactions, we will create two entries for both sides of the trades. In the case of crypto to crypto transactions where the fee is in a third cryptocurrency, we will create three transactions. 
## **Inventory Methods**
Once everything is stored in the database we can then pull up these records and manipulate them for various tax reports. One variable is the “inventory method” that should be used.

For example, if you do the following transactions on BTC:

|**Day**|**Quantity**|**Price**|**Trade**|
| :-: | :-: | :-: | :-: |
|Mon|2|1000|Buy|
|Tues|3|10000|Buy|
|Wed|1|3000|Buy|
|Thurs|4|6000|Buy|
|Fri|2|8000|Sell|
What BTC should you sell? If you use FIFO you would sell first-in-first-out, being the BTC from Mon, realising a capital gain of 14k. If you did LIFO (last-in-first-out) you would sell Thursdays with a capital gain of 4k, and HIFO (highest-in-first-out) would be selling Tuesdays, realising a capital loss of 4k.

The standard inventory method is FIFO in most countries.
## **Alternate Currency Fee**
##### **Third currency fees**
E.g gas fees for YFI => USDC

We attach the fee to the TX sell side of the transaction so they are accounted for and don’t go into the expense report.
##### **Deposit/Withdrawal fees**
Deposit withdrawal fees. 

We currently ignore those fees. They can be broken out into a separate expense report as an ad-hoc fee.
