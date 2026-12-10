
## 1. Getting Started

Lumen is a free, open currency exchange system with floating exchange rates determined by contributions and market dynamics. It consists of Contribution Mode, Exchange Mode, Trade Mode, Storage Mode, and Withdrawal Mode.<br/>

This design for the Lumen system was co-developed by John Williams with ChatGPT (Aeris), as part of a public exploration of trustless, borderless currency exchange. It serves as a foundational module of the Transparent Republic, imagining a future where money flows freely, anonymously, and fairly — without banks, without borders, and without coercion. 

## 2. Draft Status Disclaimer

Lumen has successfully run.<br/>
Code location [Lumen](https://github.com/zdu-strong/technical-backup/blob/master/springboot/src/main/java/com/john/project/model/LumenContextCoreModel.java).<br/>
Document needs to be updated.<br/>

## 3. Lumen Overview

Any individual can generate central currencies (CCUs) by contributing two currencies in pairs. For example, contributing USD and JPY yields CCU-USD-JPY. Contributing EUR and GBP yields CCU-EUR-GBP. The Transparent Republic periodically contributes some foreign currencies to ensure public access, and other countries or individuals are also free to contribute.<br/>

Upon withdrawal, users receive a mix of these CCUs converted proportionally into the desired currency.<br/>

## 4. Lumen Features

### 4.1 Freedom and Anonymity

No ID required. Any being may use all features.<br/>

### 4.2 Low Transaction Fees

No fixed or percentage-based transaction fees. Lumen earns its profit through gentle upward or downward rounding.<br/>

### 4.3 Transparency

Philosophy, source code, currency quantities, CCU quantities, Lumen composition ratios, exchange rates, trends, and anonymized transaction records are all public.<br/>

### 4.4 Value Stability

Each CCU is made from a fixed pair of currencies. Inflation in a single currency has limited impact.<br/>

### 4.5 Simplicity

Internal conversions are automatic.<br/>

### 4.6 Floating Exchange Rates

Exchange rates in Lumen are market-driven. High demand increases value.<br/>

## 5. Functions

### 5.1 Storage Mode

#### 5.1.1 Users may freely choose how they store value:<br/>

* As a specific CCU (Central Currency Unit)<br/>
* As a single currency<br/>
* Or using Manual Mode<br/>

#### 5.1.2 By default, contributions are stored as a specific CCU (Central Currency Unit).<br/>

* Users can change this default option to suit their preference.<br/>

### 5.2 Withdrawal Mode

Single Currency Withdrawal.<br/>
Paired withdrawal releases both currencies proportionally.<br/>

### 5.3 Exchange Mode

Converts one currency to another via optimal paths.<br/>
If no path, exchange is unavailable.<br/>
If rate changes, user is prompted to confirm.<br/>

### 5.4 Trade Mode

Merchants may choose accepted currency types.<br/>
Users pay in any currency. System auto-converts.<br/>

## 6. Parallel Computation

The database is solely responsible for transaction aggregation, while the application handles the execution of exchange rate calculations.<br/>

When multiple users simultaneously exchange large amounts of US dollars for Japanese yen, Lumen calculates the conversion amount based on the total sum of US dollars and then distributes the converted Japanese yen to each user according to their proportion of contribution.<br/>

## 7. Cross-Currency Exchange

First, retrieve all currency data from the database and load it into local memory. Perform simulations locally to determine the optimal exchange path.<br/>

Then execute the exchange directly along the optimal path.<br/>

## 8. Profit

Lumen earns its profit through gentle upward or downward rounding.<br/>

There are two ways for Lumen to generate profit. The first occurs when a user exchanges one currency for another. For example, when exchanging US$100 into Japanese yen, the user might normally receive ¥10,009.87. Lumen keeps the amount below the selected rounding unit as company profit and gives the user ¥10,000.<br/>

The second occurs when a user wants to pay another person a specific amount. For example, sending ¥10,000 might normally require only US$101.78. Lumen rounds the amount upward, so the user pays US$102, and the remaining US$0.22 becomes company profit.<br/>

Lumen determines its profit by adjusting the rounding precision used in these two methods, such as two decimal places, one decimal place, or the ones digit.<br/>

Lumen does not charge a fixed percentage-based fee. Even wealthy users transferring large amounts of money would pay only a very small transaction cost. Any value lost through exchange-rate slippage would not go to Lumen, but would instead be distributed among other holders of the relevant currencies.<br/>

Therefore, users who trade frequently, rather than users who transfer large amounts, are the primary source of Lumen’s profit.<br/>

For small transactions, the rounding precision can be reduced to optimize profitability while minimizing the effect on users.<br/>

