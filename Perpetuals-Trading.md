## Buy/Sell
In this program a Buy or a Sell only increase your position to enter a long or short respectively. In coinbase a buy simply moved your position from short to long and a sell moves it from long to short. So if you have 10k USD in margin available at 1x leverage you can "buy" 10k worth of long contracts and Enter long. You can then sell 20k worth of short contracts and in one transaction it will then exit your entire 10k worth of long and enter 10k worth of short. You will then pay trading fees on 20k even though your max margin is 10k. 

This program abstracts that into buy/sell/exit. So if you are currently long and you want to go short you would first exit, then you would sell. This takes the guess work out of clearing your position out. You can only enter a long or a short with the amount of available margin in your account

## Margin
Perpetual cross margin futures differ greatly from spot trading. Most notably when you purchase either a long or a short contract you still have your same USD but you can only purchase as much contracts per how much margin you have. So if you have 10k in your account and a 1x leverage you can only buy 10k worth of contracts. This may seem logically the same as spot trading until you increase or decrease your margin on an open position. The amount that you have to buy contracts is NOT just how much USD you have in your account but calculated unlocked USD + unrealized PnL on open positions. This allows you to increase your position as the market moves favorable without first exiting. 

So if you have:                                                                                                                                 
  - $5,000 free USDC                                        
  - $3,000 locked margin in an open position                                                                                                      
  - $500 unrealized profit on that position 
  - 10x leverage                                                                                                                                  
                     
Then you have
* (5k+500) * 10 = $55k in available margin to trade
* (5k+3k+500) = $8,500 in total equity if you wanted to withdraw everything to your bank account
* (5k+3k+500)*10 = $85,000 in notional exposure or the max you position you could have.

In this program it sets the max notational exposure to 0.99 of the value to avoid a margin call on the edge

The danger in maximum leverage or increasing your position on unrealized PnL having an over leveraged account is the increase risk of forced liquidation from coinbase

Coinbase US has recently received approval (April of 2026) to pull in international product IDs so you now have access to about 15 products. Unfortunately the API has not been updated to report the contract size and leverage for each product, so these have been hardcoded to match what is available on the site. If you put in a margin higher then the max you will get an error reported. currently bitcoins max leverage is 3.3x. This program has no way of taking into account the increase daily max leverage function until the API gets updated. 

## Margin Call
Coinbase does force liquidation well above account zero-ing out. The liquidation equation is a bit confusing though it seems simple at first. Liquidation triggers when:                                                                                                                      
                                                                                                                                                 * Unrealized Loss ≥ 80% of Initial Margin 
* Initial Margin = Notional / Leverage (e.g. $100,000 notional at 10x = $10,000 margin)                                                         
* Maintenance Margin = Initial Margin × 20%
* Liquidation Price (Long) = Entry Price × (1 - 0.8 / Leverage)                                                                                 
* Liquidation Price (Short) = Entry Price × (1 + 0.8 / Leverage)                                                                                
   
So at 10x leverage:                                                                                                                             
* Long liquidates at 8% below entry (0.8/10)              
* Short liquidates at 8% above entry                                                                                                            
                                      
At 3x leverage:                                                                                                                                 
* Long liquidates at 26.7% below entry (0.8/3)                                                                                                  
* Short liquidates at 26.7% above entry 

Coming up with the liquidation prices assuming your entry was 100% of your available margin 
* Long position: Liquidation Price = Entry Price × (1 - 0.8 / Leverage)
* Short position: Liquidation Price = Entry Price × (1 + 0.8 / Leverage)
* Example — Long at $90,000 with 10x leverage: 90,000 × (1 - 0.8/10) = 90,000 × 0.92 = $82,800
* Example — Short at $90,000 with 3x leverage: 90,000 × (1 + 0.8/3) = 90,000 × 1.267 = $114,000
                                                                                                                                                  
However, in cross-margin (which Coinbase INTX uses), it's slightly more complex because your unrealized PnL on other positions and your free USDC also act as a buffer. The true liquidation price depends on your total account equity, not just the margin on that one position.           
                                                                                                                                       
If you only have one position open and no free cash buffer, the simple formula above is accurate. But if you have extra free USDC sitting in the account, your actual liquidation price will be more favorable than the formula suggests — that extra cash absorbs losses and pushes the liquidation price further away.

## Coinbase Fees
There are two types of fees, maker and taker. The maker's fees are lower (and as of writing this they are free!). The reason is that makers fees add to the liquidity on the market and help coinbase grow. Takers fees are 0.03% and consume liquidity on the market place. Taker's fee happen when you execute a market order, or execute a limit/stop order that is within current market price (essentially turning it into a market order). For example you will pay takers fee on all market orders and if the current price of bitcoin is 100k and you set a limit long for 102k it will execute immediately and be treated as a market order. 

This program is design to allow you to write an algorithm where all transactions are maker's fees. Of course it will keep track of all fees paid in its summary of the simulation. Of course with only historical candles it can't be exact recreation of if a limit or stop order would get converted because that can only be determined by real time market data. You also pay fees on the notational value of the contract nor your marginal level, so fees increase with margin. For example

Example — Buy (long) $10,000 notional at 10x leverage:                                                                                          
  - Margin required = $1,000                                                                                                                      
  - Notional = $10,000      
  - Taker fee = $10,000 × 0.0003 = $3.00                                                                                                          
                                                            
The fee comes out of your free USDC balance, not your margin. 

## Trade Types
Coinbase has the following trade types (not this program)
* Market
* Limit
* Stop
* Bracket (basically limit+stop)

When creating an order type you usually just set either the limit price or the stop price and the program does the rest. If in this app you
* Create any order that would execute immediately it will create a market order on live trading. 
* Create an order with just a limit value it will create a limit order on coinbase
* create an order with just stop it will create a stop order on coinbase
* create an order with limit and stop it will create a bracket order on coinbase
* create an order with limit or stop prices outside the allowed bounds on coinbase it will create an internal order and track it each tick to see if it can be created on coinbase
* create an order with a trailing limit or stop percent it will create the order when the trigger happens and update the limit and stop percentages as necessary, be cancelling and creating a new limit/stop/bracket order. 
* limit always refers to the direction that is profitable no matter if buy/sell/entry/exit
* stop always refers to the direction of a loss no matter if buy/sell/entry/exit
```
  # Market order (auto-sized)                                                                                                                     
  TradeOrder(tradetype=TradeType.Buy)                                                                                                             
   
  # Limit entry                                                                                                                                   
  TradeOrder(tradetype=TradeType.Sell, limitprice=close * 1.02)
                                                                                                                                                  
  # Bracket exit with trailing limit                                                                                                              
  TradeOrder(tradetype=TradeType.Exit, limitprice=close * 1.05, stopprice=close * 0.93, limittrailpercent=0.02)             
```
### Limit Trail Percent
This is the only tricky part because this is abstracted completely sense it is not available on coinbase at all. 
### Entry Example
If you set a limittrailpercent on a buy order as the market moves up the limit price moves up and follows the tip by the limit trail percent Let's say BTC is at $100,000 and you want to buy on a pullback, but you also want the target to follow the market up if it keeps rising before you get filled.                 
                                                                                                                                                  
You place:
```
TradeOrder(tradetype=TradeType.Buy, limitprice=98000, limittrailpercent=0.03)                                                                   
```

This means: "buy at $98,000, but if price rises, trail my buy target up staying 3% below market."    

  | Scenario | Price (close) | Limit Price | What Happened |  
  |----------|--------------|-------------|---------------|
  | Order placed | $100,000 | $98,000 | Limit set at $98K |  
  | Price rises | $102,000 | $98,940 | Trail kicks in: 102K × 0.97 = 98,940 | 
  | Price rises | $105,000 | $101,850 | Trail updates: 105K × 0.97 = 101,850 |  
  | Price drops | $105,000 | $101,850 | Low hits $101,850 → **FILLED** | 

### Exit Example
You're long BTC entered at $100,000, and you place:                                                                                       
                                         
  TradeOrder(tradetype=TradeType.Exit, limitprice=105000, stopprice=93000, limittrailpercent=0.03)                                                
                                                                                                                                                  
  This means: "don't start trailing until price hits $105,000 (5% profit), then trail a stop 3% below the peak. Hard stop at $93,000 if it never  
  activates."                                                                                                                                     
                                                                                                                                                  
  ---                                                       
  Scenario — price rallies, activates, then pulls back:

  | Phase | Price (close) | Trailing Stop | What Happened |
  |-------|--------------|---------------|---------------|
  | Holding | $101,000 | inactive | Below $105K activation, hard stop at $93K |
  | Holding | $103,000 | inactive | Still below activation |                                                                                      
  | Activates | $105,000 | $101,850 | Hit $105K — trail activates, stop = 105K × 0.97 |
  | Rallying | $108,000 | $104,760 | New peak, stop trails up: 108K × 0.97 |                                                                      
  | Rallying | $112,000 | $108,640 | New peak, stop trails up: 112K × 0.97 |                                                                      
  | Pullback | $110,000 | $108,640 | Price drops but stop doesn't move down |                                                                     
  | Pullback | $108,500 | $108,640 | Low hits $108,640 → **FILLED, position closed** |                                                            
                                                                                                                                                  
  ---                                                                                                                                             
  You entered at $100,000 and exited at $108,640 — an 8.64% gain — even though price peaked at $112,000. The trail captured most of the move      
  without needing to predict the exact top.                                                                                                       
                                           
  If price had never reached $105,000, the hard stop at $93,000 would have been the exit instead.  

This is how entering and exiting a long position works. If doing a sell contract everything works in reverse remember limit is always the profitable side and stop is always the lossy side. 

## Product IDs
The product IDs on coinable website are NOT the product IDs you actually are trading on. The US perpetual futures are not actually perpetuals, so for each crypto there are several products, typically 3 with different expirations. Each product ID has to be checked and queried to know what the minimum number of contracts are, the minimum contract increment, and minimum price increment. At the time of writing this, bitcoin is 1 contract min, 1 contract increment, and $5 USD increment. The system will take amounts, and prices and round to the nearest compatible version for that product ID in both back testing and live trading for consistency. However because they contract IDs are constantly changing, for backtesting coinbase provides the PERP-INTX product IDs. Those are read only for us based customers, so the system looks up the root crypto and backtests against the INTX product IDs because they have a long history of candles. This all happens automatically. You should pull up the products and copy your intended product ID. Pick whichever ones has a date the furthest in the futures. All these IDs are validated available to trade by your account in the US
<img alt="Screenshot 2026-05-18 at 11 25 53 PM" src="https://github.com/user-attachments/assets/a466e8f8-29b7-43bb-9d31-d96edf27fd87" />
<img alt="Screenshot 2026-05-18 at 11 36 14 PM" src="https://github.com/user-attachments/assets/304f5dcd-ca28-430e-9662-455e1caacdab" />
<img alt="Screenshot 2026-05-18 at 11 26 40 PM" src="https://github.com/user-attachments/assets/c1bfccd4-d1ce-438b-ae04-f1abc580ffdf" />



