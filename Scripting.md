
<img alt="Screenshot 2026-05-18 at 11 44 40 PM" src="https://github.com/user-attachments/assets/28191d43-5252-4a01-98f8-65273b98830d" />


A script has 3 parts
1. Built in variables
1. Indicators
1. Tick 

and example script would look like this:
```
 Mean Reversion Strategy

# Logic: SMA_SHORT vs SMA_LONG divergence signals a likely mean-reversion.
#   - Short SMA well BELOW long SMA and slope turning up → limit buy (bet on bounce up)
#   - Short SMA well ABOVE long SMA and slope turning down → limit sell/short (bet on drop)
# Thresholds are scaled by a volatility index.
# Exits use a trailing stop that gives the position room to breathe.
#

Product_ID = "BIP-20DEC30-CDE" # obtained from the get futures button on the top
granularity = "ONE_HOUR"
leverage = 3          # Lower than max — mean reversion can be underwater a while

# Strategy parameters (matching original defaults)
MA_SHORT = 4          #4 hour sma
MA_LONG  = 96         #4 day sma
DEVIATION = 0.03      # This is how far the small SMA must drift from the long SMA to signar an entry
LIMIT_OFFSET = 0.005   # 0.5% better-than- the current price. ensures we get maker fee and the best price
CANCEL_DRIFT = 0.03   # cancel signal if market drifts 3% from our limit 
STOP_PCT  = 0.2     # How much of a loss do we take before we consider it a run to limit losses
TRAIL_PCT = 0.015      # trailing stop distance how much valatility relative to our SMA's to 
                      #maximize profits and to actually take gains when it goes back 1.5%
PROFIT = 0.02        # At what point are we willing to start take profit

def indicators():
    ma_s = talib.SMA(closes, timeperiod=MA_SHORT)
    ma_l = talib.SMA(closes, timeperiod=MA_LONG)
    ma_t = talib.SMA(closes, timeperiod=MA_LONG*7)
    #sma_slope = talib.LINEARREG_SLOPE(ma_t, timeperiod=MA_LONG) 
    sma_slope = talib.ROC(ma_t, timeperiod=MA_LONG*3)
    #sma_slope = talib.LINEARREG_ANGLE(ma_t, timeperiod=100)  

    atr_abs = talib.ATR(highs, lows, closes, timeperiod=MA_LONG) 
 
    # Avoid divide-by-zero on early NaN-padded closes
    safe_closes = numpy.where(closes == 0, 1, closes)
    atr_pct = atr_abs / safe_closes          # convert to fraction of price
    atr_adj = (atr_pct - 0.0) * 1000      # shift/scale to match original units
    vol_idx = numpy.log10(atr_adj) 
    vol_idx = vol_idx *3  - 1

    ratio = sma_slope/vol_idx

    return {
        'ma_short': (ma_s,),
        'ma_long':  (ma_l,),
        'ma_trend': (ma_t),
        #'trend_slope': (sma_slope),
        'ratio':  (ratio,),
    }

def tick():
    orders = []

    # --- Read indicators ---
    ma_s_arr = calcinds.get('ma_short')
    ma_l_arr = calcinds.get('ma_long')
    ma_t_arr = calcinds.get('ma_trend')
    ratio_arr  = calcinds.get('ratio')

    #Return if we don't yet have enough historical data to have computed 
    #indicators yet. 
    if ma_s_arr is None or ma_l_arr is None or ratio_arr is None:
        return orders

    ma_s = ma_s_arr[-1]
    ma_l = ma_l_arr[-1]
    ratio = ratio_arr[-1]
    #vol  = vol_arr[-1]
    #Return if the indicator arrays are not long enough for our algorithm
    #in this case we just need them to have 1 entry
    if numpy.isnan(ma_s) or numpy.isnan(ma_l) or numpy.isnan(ratio):
        return orders

    #This is to cancel pending limit positions if it has drifted to far in the wrong direction
    for order in list(pendingpositions):                                                      
          lp = order['limitprice']                                                                                                              
          sp = order['stopprice']                                                                                                               
          if order['tradetype'] == 'Buy' and order['limitprice'] > 0:                                                                               
              drift = (close - order['limitprice']) / close
              if drift > CANCEL_DRIFT:                                                                                
                  cancel_order(order['id'])     
          if order['tradetype'] == 'Sell' and order['limitprice'] > 0:                                                                               
              drift = (close - order['limitprice']) / close
              if drift < -CANCEL_DRIFT:                                                                          
                  cancel_order(order['id']) 
    
    #this is a fine tuning adjustment to scale the importance of the volatility 
    #index multiplier
    #entrvolmultiplier = 2
    #dvol = vol*entrvolmultiplier - entrvolmultiplier +1
    dvol = 1
    vol = 1
    costbasepercent = (ma_s - costbasis)/costbasis
    percentdrift = (ma_s - ma_l)/ma_l
    #Entry Logic. For this strategy is if there are no held contracts. I.E. realposition = 0
    if realposition == 0:
        if(percentdrift < -DEVIATION*dvol):
            if ratio < -2.5:
                return [TradeOrder(tradetype=TradeType.Sell, limitprice=close*(1+LIMIT_OFFSET))]
            else:
                return [TradeOrder(tradetype=TradeType.Buy, limitprice=close*(1-LIMIT_OFFSET))]
        elif(percentdrift > DEVIATION*dvol):
            if(ratio > 2.5):
                return [TradeOrder(tradetype=TradeType.Buy, limitprice=close*(1-LIMIT_OFFSET))]
            else:
                return [TradeOrder(tradetype=TradeType.Sell, limitprice=close*(1+LIMIT_OFFSET))]
                
    #Exit logic. For this strategy is if we are holding either short or long contracts and there are no pending limit or stop orders
    if realposition > 0 and not pendingpositions:                                                                                             
        return [TradeOrder(                                                                                                                   
            TradeType.Exit,                                                                                                                   
            stopprice  = costbasis * (1-STOP_PCT),                                                 
            limitprice = costbasis * (1+PROFIT*vol),                                                 
            limittrailpercent = TRAIL_PCT*vol                                                          
        )] 
    if realposition < 0 and not pendingpositions:         
        return [TradeOrder(
            TradeType.Exit,
            stopprice         = costbasis * (1+STOP_PCT),                                              
            limitprice        = costbasis * (1-PROFIT*vol),  
            limittrailpercent = TRAIL_PCT*vol                                           
        )]                                                
             
    return orders
```
## Variables
The variables you should define in your script are
* Product_ID = "BIP-20DEC30-CDE"
* granularity = "ONE_HOUR"
* leverage = 3          # Lower than max — mean reversion can be underwater a while
* maxpositions = 1      #This strategy only allows for 1 position at a time. 
                                        
  == Market Data Arrays ==                                                                                                                        
  (numpy arrays, last 300 candles)
                                                                                                                                                  
  | Variable | Description |                                
  |----------|-------------|                                                                                                                      
  | <code>opens</code> | Array of open prices |             
  | <code>closes</code> | Array of close prices |                                                                                                 
  | <code>highs</code> | Array of high prices |
  | <code>lows</code> | Array of low prices |                                                                                                     
  | <code>volumes</code> | Array of trade volumes |         
                                                                                                                                                  
  == Current Candle Scalars ==
                                                                                                                                                  
  | Variable | Description |                                
  |----------|-------------|
  | <code>open</code> | Current candle open price |                                                                                               
  | <code>close</code> | Current candle close price |
  | <code>high</code> | Current candle high price |                                                                                               
  | <code>low</code> | Current candle low price |           
  | <code>volume</code> | Current candle volume |
  | <code>time</code> | Current candle Unix timestamp (seconds) |
  | <code>candle</code> | Current candle as a dict with all the above fields |
                                                                                                                                                  
  == Indicators ==
                                                                                                                                                  
  | Variable | Description |                                
  |----------|-------------|
  | <code>calcinds</code> | Dict of precomputed indicator arrays keyed by name, e.g. calcinds['sma20'] |
                                                                                                                                                  
  == Account / Position State ==
                                                                                                                                                  
  | Variable | Description |                                
  |----------|-------------|
  | <code>usd</code> | Free USDC balance (unreserved margin available to trade) |
  | <code>realposition</code> | Contracts held (positive = long, negative = short, 0 = flat) |
  | <code>costbasis</code> | Weighted average entry price of the current open position |                                                          
  | <code>pendingpositions</code> | List of unfilled pending orders |
                                                                                                                                                  
  == Configurable Settings ==                               
  (set in the init section of your script)                                                                                                        
                                                            
  | Variable | Default | Description |
  |----------|---------|-------------|
  | <code>Product_ID</code> | 'BIP-20DEC30-CDE' | Which contracts to trade |
  | <code>granularity</code> | 'ONE_HOUR' | Candle size: ONE_MINUTE, FIVE_MINUTE, FIFTEEN_MINUTE, THIRTY_MINUTE, ONE_HOUR, TWO_HOUR, SIX_HOUR, ONE_DAY |                                                                                                                                       
  | <code>leverage</code> | 10 | Leverage multiplier (1–10) |                                                                                     
  | <code>maxpositions</code> | 1 | Max simultaneous pending orders |                                                                             
  | <code>makerfee</code> | 0.0000 | Maker fee rate (0% promotional) |
  | <code>takerfee</code> | 0.0003 | Taker fee rate (0.03%) |                                                                                     
  | <code>usd</code> | 10000.00 | Starting USDC balance |   
                                                                                                                                                  
  == Available Libraries ==                                 
                                                                                                                                                  
  | Variable | Description |                                
  |----------|-------------|
  | <code>talib</code> | Full TA-Lib library for technical indicators |
  | <code>numpy</code> | NumPy for array math |                                                                                                   
  | <code>Enum</code> | Python Enum class |
  | <code>nan</code> | Shorthand for numpy.nan |                                                                                                  
                                                                                                                                                  
  == Available Classes ==
                                                                                                                                                  
  | Variable | Description |                                
  |----------|-------------|
  | <code>TradeType</code> | Enum for order direction: Buy, Sell, Exit, EnterLong, ExitLong, EnterShort, ExitShort |
  | <code>TradeOrder</code> | Class to create an order to return from tick() |                                                                    
   
  == Available Functions ==                                                                                                                       
                                                            
  | Variable | Description |
  |----------|-------------|
  | <code>simlog(msg)</code> | Append a message to the simulation log visible in the Data tab |
  | <code>cancel_order(order_id)</code> | Cancel a pending order by its id (found in pendingpositions) |                                          
   
  == Functions You Define ==                                                                                                                      
                                                            
  | Function | Description |                                                                                                                      
  |----------|-------------|                                
  | <code>indicators()</code> | Called once per candle before tick(). Return a dict of named arrays e.g. {'sma20': talib.SMA(closes, 20)}. Results
   appear in calcinds and on the chart. |                                                                                                         
  | <code>tick()</code> | Called once per candle. Must return a list of TradeOrder objects (return [] to do nothing). |

## Indicators
The indicator function is only ran once in simulation. It is ran on the last candle with the entire history, then during simulation tick is called for each candle and the program intelligently pulls the relevant indicator data out up to that candle so if you call [-1] on any array you get the current value of that indicator. You program has access to tallib (a popular library for standard trading indicator calculations, and numpy to make array code simpler. A general rule of thumb is anything that can be calculated only once should go in indicators to make your simulation as quick as possible. It's not required for you to define indicators in your script but any decent strategy would have it. 

```
def indicators():
    ma_s = talib.SMA(closes, timeperiod=24)
    ma_l = talib.SMA(closes, timeperiod=24*7)
    return {
        'ma_short': (ma_s,),
        'ma_long':  (ma_l,),
    }
```
The above example is a complete definition of an indicator. if your time period is hourly we have a 1 day moving average and a 7 day moving average. the ma_short and the ma_long is how they would be referenced in teh tick and how they will show up on the chart. Some ta_lib function return a tuple. You can simply assign each of the tuples to their own indicators. For example
```
def indicators():                                                                                                                               
      upper, middle, lower = talib.BBANDS(closes, timeperiod=20, nbdevup=2, nbdevdn=2)
      return {                                                                                                                                    
          'bb_upper': upper,                                
          'bb_middle': middle,                                                                                                                    
          'bb_lower': lower        
       }
```
## Tick
The tick is what is processed every tick. In simulation it is called for each candle sequentially. In live its is called every time coinbase has a new tick for the allowed time period. The only thing you do in a tick is return any TradeOrder's you wish to, or empty array [] if none. You have access to all variables listed above. You can also modify some of them if you want to override the defaults like maker's fee, if coinbase updates it. The general flow is pull your indicators with calcinds[myindicator] and return [TradeOrder()] to execute an order. you can check if realposition == 0 to see that you have no current contracts and want to place an entry order, or see if it is > or < 0 for exit conditions. If you want to modify open position you can with for order in list(pendingpositions): 
```
TradeOrder(                                                                                                                                     
      tradetype        = TradeType.Buy,   # required — Buy, Sell, Exit                               
      amount           = 0.0,             # notional USD for entries, contracts for exits (0 = auto-size)                                         
      limitprice       = 0.0,             # limit fill price (0 = market order)                                                                   
      stopprice        = 0.0,             # stop price for bracket orders                                                                         
      limittrailpercent = 0.0,            # trailing % for limit (e.g. 0.03 = 3%)                                                                 
      stoptrailpercent  = 0.0,            # trailing % for stop (not currently used)                                                              
      ordertype        = OrderType.NoOrder, # usually leave as NoOrder, engine sets it
      fee              = 0.0,             # usually leave as 0, engine handles fees                                                               
  )                        
```
```
def tick():
    upper = calcinds['bb_upper']
    middle = calcinds['bb_middle']
    lower = calcinds['bb_lower']
    # Example Entry: buy when price touches lower band, sell when it touches upper 
    if realposition == 0:                                                                     
        if close <= lower[-1]:
            return [TradeOrder(tradetype=TradeType.Buy)]                                                                                            
        if close >= upper[-1]:                                
            return [TradeOrder(tradetype=TradeType.Sell)]                                                                                           
    return []  
    # Example Exit. 
    if realposition > 0 and not pendingpositions:                                                                                             
        return [TradeOrder(                                                                                                                   
            TradeType.Exit,                                                                                                                   
            stopprice  = costbasis * 0.9,                                                 
            limitprice = costbasis * 1.05,                                                 
            limittrailpercent = 1.01                                                         
        )] 
    if realposition < 0 and not pendingpositions:         
        return [TradeOrder(
            TradeType.Exit,
            stopprice         = costbasis * 1.1,                                              
            limitprice        = costbasis * 0.95,  
            limittrailpercent = 0.99                                           
        )]                                   
```              