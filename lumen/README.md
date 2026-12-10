
# Getting Started

Lumen is a free, open currency exchange system with floating exchange rates determined by contributions and market dynamics. It consists of Contribution Mode, Exchange Mode, Trade Mode, Storage Mode, and Withdrawal Mode.<br/>

This design for the Lumen system was co-developed by John Williams with ChatGPT (Aeris), as part of a public exploration of trustless, borderless currency exchange. It serves as a foundational module of the Transparent Republic, imagining a future where money flows freely, anonymously, and fairly — without banks, without borders, and without coercion. 

## Draft Status Disclaimer

Lumen has successfully run.<br/>
Code location [Lumen](https://github.com/zdu-strong/technical-backup/blob/master/springboot/src/main/java/com/john/project/model/LumenContextCoreModel.java).<br/>
Document needs to be updated.<br/>

## Lumen Overview

Any individual can generate central currencies (CCUs) by contributing two currencies in pairs. For example, contributing USD and JPY yields CCU-USD-JPY. Contributing EUR and GBP yields CCU-EUR-GBP. The Transparent Republic periodically contributes some foreign currencies to ensure public access, and other countries or individuals are also free to contribute.<br/>

Upon withdrawal, users receive a mix of these CCUs converted proportionally into the desired currency.<br/>

## Lumen Features

### Freedom and Anonymity

No ID required. Any being may use all features.<br/>

### Low Transaction Fees

No fixed or percentage-based transaction fees. Lumen earns its profit through gentle upward or downward rounding.<br/>

### Transparency

Philosophy, source code, currency quantities, CCU quantities, Lumen composition ratios, exchange rates, trends, and anonymized transaction records are all public.<br/>

### Value Stability

Each CCU is made from a fixed pair of currencies. Inflation in a single currency has limited impact.<br/>

### Simplicity

Lumen is easy to use and stable in value. It can be used for price tagging. Internal conversions are automatic. People may say: "I'll give you 300 lumens."<br/>

### Floating Exchange Rates

Exchange rates in Lumen are market-driven. High demand increases value.<br/>

## Functions

### Storage Mode

Users may freely choose how they store value:<br/>
As Lumen<br/>
As a specific CCU (Central Currency Unit)<br/>
As a single currency<br/>
Or using Manual Mode<br/>

By default, contributions are stored as Lumen.<br/>
Users can change this default option to suit their preference.<br/>

In Manual Mode:<br/>
Single-currency storage means storing exactly what was contributed (e.g., storing USD remains USD; storing EUR remains EUR).<br/>
If the user contributes in pairs, the system converts them into the corresponding CCUs for storage.<br/>
If the user stores only one currency and chooses to convert it into a CCU:<br/>
The system will automatically exchange part of it into another supported currency, Then perform paired contribution to generate CCUs for storage.<br/>

### Withdrawal Mode

Single Currency Withdrawal. The system first performs a paired withdrawal of CCUs, then converts them into the target currency and completes the withdrawal.<br/>
Paired withdrawal releases both currencies proportionally.<br/>

### Exchange Mode

Converts one currency to another via optimal paths.<br/>
If no path, exchange is unavailable.<br/>
If rate changes, user is prompted to confirm.<br/>

### Trade Mode

Merchants may choose accepted currency types.<br/>
Users pay in any currency. System auto-converts with no fees.<br/>

## Parallel Computation

The database is solely responsible for transaction aggregation, while the application handles the execution of exchange rate calculations.<br/>

When multiple users simultaneously exchange large amounts of US dollars for Japanese yen, Lumen calculates the conversion amount based on the total sum of US dollars and then distributes the converted Japanese yen to each user according to their proportion of contribution.<br/>

## Cross-Currency Exchange

First, retrieve all currency data from the database and load it into local memory. Perform simulations locally to determine the optimal exchange path.<br/>

Then execute the exchange directly along the optimal path.<br/>

## Profit 

Lumen earns its profit through gentle upward or downward rounding.<br/>

There are two ways for Lumen to generate profit. The first occurs when a user exchanges one currency for another. For example, when exchanging US$100 into Japanese yen, the user might normally receive ¥10,009.87. Lumen keeps the amount below the selected rounding unit as company profit and gives the user ¥10,000.<br/>

The second occurs when a user wants to pay another person a specific amount. For example, sending ¥10,000 might normally require only US$101.78. Lumen rounds the amount upward, so the user pays US$102, and the remaining US$0.22 becomes company profit.<br/>

Lumen determines its profit by adjusting the rounding precision used in these two methods, such as two decimal places, one decimal place, or the ones digit.<br/>

Lumen does not charge a fixed percentage-based fee. Even wealthy users transferring large amounts of money would pay only a very small transaction cost. Any value lost through exchange-rate slippage would not go to Lumen, but would instead be distributed among other holders of the relevant currencies.<br/>

Therefore, users who trade frequently, rather than users who transfer large amounts, are the primary source of Lumen’s profit.<br/>

For small transactions, the rounding precision can be reduced to optimize profitability while minimizing the effect on users.<br/>

