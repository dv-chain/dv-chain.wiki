# Before You Start
## Step 1: Adding Security 
The importance of information security cannot be overstated. That's why at DV Chain we strongly recommend that users set up preventative security measures to protect against cyber attacks and unauthorized access to their accounts.
### Multi-Factor Verification 
At the top right of your screen. Click on the profile icon. Once clicked a panel should appear and have a button that reads security. Click on Security. Then choose a multi-factor option from the options listed below.
- Cross Platform Security Key (Yubikey)
- Platform-specific Security Key (Touch ID or Windows Hello)
- Token-Based Authentication (Google Authenticator)
- Blockchain Wallet Signing (Metamask)
#### Required Multi-factor Authentication 
Once multi-factor authentication has been enabled. The option to make them required is seen at the top right of the security page. As default it is set to zero and has the option to set it to the preference of the user. 
Profile > Security > Add Authenication > Required Multi-factor Authentication

## Step 2: Preferences
At DV Chain we offer many different ways to be notified including email, push notifications, websocket and UI, and Web Hook. This can be done by selecting the boxes beside the action you wish to be notified on.
![Pasted image 20221128172612.png](./images/Pasted%20image%2020221128172612.png)
### Email set-up
You can multiple emails to be notified. To add multiple emails it is required that they be separated by a comma.
Example: jack@company.ca, emily@company.ca
### Frequency 
After selecting the preferred notification methods users can select the frequency at which they get notified of each action. This is done by changing the value of the box beside the action from 0 to the preffered frequency at which the user wants to be notified.

> For more information about setting up [Preferences](./Preferences.md)

# DVOTC Functions

## How To Trade On DVOTC

### How to Access Trading Page
There are two different methods to access the trading interface within DVOTC. The first method is to access the market through the [Home Page](./Home%20Page.md). This is done by using the search bar located at the top left of the page. To search a market users are required to use the abbreviations of the assets of their choosing separated by a "/" (e.g. BTC/CAD to find exchange market for Bitcoin to the Canadian dollar). The second method is by using the [Chart](./Chart.md) page which will display a graph as well as the trading interface for the specific exchange under the 'Choose Market' option on the trading interface.

### Creating a buy or sell order
After selecting the market the user wants to trade a new page should appear with the updated price graph as well the option to buy or sell the selected coins.
#### Chart
Displayed over the left side of the screen is a graph that shows the value of the exchange price over a specific period of time.
#### Buy or Sell
As default the option to buy is selected from the perspective of the first coin entered using the second coin entered to purchase it. i.e. BTC/CAD market the default option is to buy BTC for CAD. To change this to sell BTC for CAD the user needs to select the sell option near the top right of the screen. To make sure if the user is buying or selling the box around the option that is currently selected will be highlighted green for buy and red for sell. 
#### Order Type
##### Market Order
The first option is an order to buy or sell at the market's current available price (market buy).
##### Limit Order
The second option is an order to buy or sell with a restriction on the maximum price or the minimum price to be purchased.
###### Expiry
When trading a limit order the user can select the duration to which the limit order is executable. As default the option is set to never closing, but users can change this to any of the current options of 5 minutes, 1 day, or 1 week. As well as can set it to expire at any preferred date through the custom option.
#### Quantity or Value
Users have the ability to choose between the quantity of coins being traded or by the monetary value they wish to trade. 
#### Market Price
The market price shows the current value of the exchange for one unit in exchange for the other selected unit.
#### Advanced Trading Option
On DVOTC users can use an alternative method to trade assets using the advanced feature. The advanced feature gives users the ability to see the spread that they will be buying or selling for each quantity we offer. 
> Click here for more information and additional methods of [Trading on DVOTC](./Trading%20on%20DVOTC.md)

## Batching 
A collection of orders that are carried out all at once is referred to as batch trading. By processing numerous buy and sell orders as one sizable transaction, batch trading reduces time and effort.
### Create a batch
To create a batch user needs to access the [History](./History.md) page. After doing this users should be able to see a page with list of their unbatched trades along with the details of each trade.

![Pasted image 20221128174844.png](./images/Pasted%20image%2020221128174844.png)
### Batch Specific Trades
To create batch of trades users can click the boxes of the trades they wish to batch. Once the user has selected all of the trades they wish to batch, the user then clicks the button at the top of the page labelled 'CREATE BATCH'.
### Batch All unbatched
To create a batch with all of the current unbatched trades users can click the button labeled 'BATCHED ALL unbatched'.

> For more information about batching visit the [History](./History.md) page

## Settlements
To perform settlements operations users must access the batch they request to view through the [[Batches]](./Batches.md) page in DVOTC. This is where users can view their current positions and settlements with any of their unsettled batches.
![[Pasted image 20221128175856.png]](./images/Pasted%20image%2020221128175856.png)
### How to access a batch
Once users have accessed the [[Batches]](./Batches.md) page in DVOTC a page of their unsettled batches will appear. To access a batch users can click on the batch ID of the batch they wish to view. Each batch can be uniquely identifiable by their batch ID, created date, updated date, as well as the assets that are in each batch.