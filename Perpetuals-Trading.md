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
* (5k+3k+500)*10 = $85,000 in notional exposure or the max you position you could have