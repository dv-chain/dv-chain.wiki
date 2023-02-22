# Before You Start
## Step 1: Adding Security 
The importance of information security cannot be overstated. That's why at DV Chain we strongly recommend that users set up preventative security measures to protect against cyber attacks and unauthorized access to their accounts.
### Multi-Factor Verification 
At the top right of your screen. Click on the profile icon. Once clicked a panel should appear and have a button that reads security. Click on Security. Then choose a multi-factor option from the options listed below.
- Cross Platform Security Key (Yubikey)
- Platform-specific Security Key (Touch ID or Windows Hello)
- Token-Based Authentication (Google Authenticator)
- Blockchain Wallet Signing (Metamask)
### Required Multi-factor Authentication 
Once multi-factor authentication has been enabled. The option to make them required is seen at the top right of the security page. As default it is set to zero and has the option to set it to the preference of the user. 
Profile > Security > Add Authenication > Required Multi-factor Authentication

## Step 2: Preferences
At DV Chain we offer many different ways to be notified including email, push notifications, websocket and UI, and Web Hook. This can be done by selecting the boxes beside the action you wish to be notified on.
![Pasted image 20221128172612.png](https://raw.githubusercontent.com/dv-chain/dv-chain/assets/Pasted%20image%2020221128172612.png)
### Email set-up
You can multiple emails to be notified. To add multiple emails it is required that they be separated by a comma.
Example: jack@company.ca, emily@company.ca
### Text Message
User can be notified by phone number via text message. To add the phone number you wish to be notified by is done by adding a valid phone number to the box labeled phone at the top of the preferences page.
### Websocket and UI
###  Web Hook 
### Frequency 
After selecting the preferred notification methods users can select the frequency at which they get notified of each action. This is done by changing the value of the box beside the action from 0 to the preferred frequency at which the user wants to be notified.

# How To Trade On DVOTC

## How to Access Trading Page
There are two different methods to access the trading interface within DVOTC. The first method is to access the market through the Home Page. This is done by using the search bar located at the top left of the page. To search a market users are required to use the abbreviations of the assets of their choosing separated by a "/" (e.g. BTC/CAD to find exchange market for Bitcoin to the Canadian dollar). The second method is by using the Chart page which will display a graph as well as the trading interface for the specific exchange under the 'Choose Market' option on the trading interface.

## Creating a buy or sell order
After selecting the market the user wants to trade a new page should appear with the updated price graph as well the option to buy or sell the selected coins.
### Chart
Displayed over the left side of the screen is a graph that shows the value of the exchange price over a specific period of time.
### Buy or Sell
As default the option to buy is selected from the perspective of the first coin entered using the second coin entered to purchase it. i.e. BTC/CAD market the default option is to buy BTC for CAD. To change this to sell BTC for CAD the user needs to select the sell option near the top right of the screen. To make sure if the user is buying or selling the box around the option that is currently selected will be highlighted green for buy and red for sell. 
### Order Type
#### Market Order
The first option is an order to buy or sell at the market's current available price (market buy).
#### Limit Order
The second option is an order to buy or sell with a restriction on the maximum price or the minimum price to be purchased.
##### Expiry
When trading a limit order the user can select the duration to which the limit order is executable. As default the option is set to never closing, but users can change this to any of the current options of 5 minutes, 1 day, or 1 week. As well as can set it to expire at any preferred date through the custom option.
### Quantity or Value
Users have the ability to choose between the quantity of coins being traded or by the monetary value they wish to trade. 
### Market Price
The market price shows the current value of the exchange for one unit in exchange for the other selected unit.
#### Advanced Trading Option
On DVOTC users can use an alternative method to trade assets using the advanced feature. The advanced feature gives users the ability to see the spread that they will be buying or selling for each quantity we offer. 

## Batching 
A collection of orders that are carried out all at once is referred to as batch trading. By processing numerous buy and sell orders as one sizable transaction, batch trading reduces time and effort.
### Create a batch
To create a batch user needs to access the History page. After doing this users should be able to see a page with list of their unbatched trades along with the details of each trade.

![Pasted image 20221128174844.png](https://raw.githubusercontent.com/dv-chain/dv-chain/assets/Pasted%20image%2020221128174844.png)
### Batch Specific Trades
To create batch of trades users can click the boxes of the trades they wish to batch. Once the user has selected all of the trades they wish to batch, the user then clicks the button at the top of the page labelled 'CREATE BATCH'.
### Batch All unbatched
To create a batch with all of the current unbatched trades users can click the button labeled 'BATCHED ALL unbatched'.
### Batch Specific Assets
To create a batch of specific coins user need to select the the icon at the top of the page with 3 lines. After clicking the the three line icon a page should appear on the right side of the screen with a list of assets and users. To batch specific assets users can then search and select the assets they wish to batch. Once selecting all of the assets the user wishes to batch the user then clicks the button labeled 'CREATE BATCH' to create a batch with the assets the user has selected.
![[Pasted image 20221128190236.png]](https://raw.githubusercontent.com/dv-chain/dv-chain/assets/Pasted%20image%2020221128190236%5B1%5D.png)

### Where To Locate Batch 
Once users have created a batch with the assets of their choosing. The batch can then be located using the Batches page in DVOTC with each batch being uniquely identifiable by their batch ID, created date, updated date, and contents.


## Settlements
To perform settlements operations users must access the batch they request to view through the Batches page in DVOTC. This is where users can view their current positions and settlements with any of their unsettled batches.
![[Pasted image 20221128175856.png]](https://raw.githubusercontent.com/dv-chain/dv-chain/assets/Pasted%20image%2020221128175856.png)
### How to access a batch
Once users have accessed the Batches page in DVOTC a page of their unsettled batches will appear. To access a batch users can click on the batch ID of the batch they wish to view. Each batch can be uniquely identifiable by their batch ID, created date, updated date, as well as the assets that are in each batch.

## Reports
On DVOTC we allow users to download reports of their trades, batches, and settlements. As well as giving users the flexibility to select the data they wish to include in their report.
![Pasted image 20221128180451.png](https://raw.githubusercontent.com/dv-chain/dv-chain/assets/Pasted%20image%2020221128180451.png)
### Report Type
Users can create reports on various different operations in DVOTC including developing reports on their trades, batches, and settlements. To access different report types can be done by selecting the dropdown menu labeled 'Report Type'. Once selected a menu will appear with the various different report types available for the user to download. 

### File Type
There are two types of files available to download from DVOTC including CSV and JSON. As default all files are CSV but can be changed to JSON using the dropdown menu labeled 'File Type'.

### Timeframe 
When collecting a report users can select their preferred timeframe using the start and end dates they request to gather the report from. As default the selected time is UTC (Coordinated Universal Time) but can be changed by unselecting UTC beside the timeframe. 

### Customizing a report
Once a report type is selected a unique set of columns will appear according to the report type the user has selected. The selected columns will be the columns that will be used in the report and the available columns are the columns available to add to the report. For users to create their own custom report, simply select the columns to be included and unselect the columns to be excluded in the report. 

### How to Download a Report?
Once the preferences for the report have been set, to download the file users should click the export button at the bottom of the page. Once clicked users should wait a few seconds then refresh the page. Once the page is refreshed and the status states the report is completed users can click the download link beside the report they just exported. The report can be identified by numerous factors including the report type, created by, and created at. 

## Bottom navbar
For ease of access DVOTC users can view their open trades, recent trades, and their limits at the bottom of every page in DVOTC.

### Open Orders
The open orders section allows users the ease of access to view all of their current open trades within DVOTC on any page. As well as the in depth details of each open order including it's ID, user, side, market, quantity, value etc.

### Recent Trades
Retrieve all of the recent trades that have been executed in DVOTC. Along with the details of each trade including market, quantity, value etc. 

### Limits
View your current limits enabled for each currency in DVOTC. Along with how much of your limits are currently being used up. 