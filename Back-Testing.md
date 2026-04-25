![Alt text](https://github.com/user-attachments/assets/e8411090-68bb-4af7-89f6-062f671ad403)
![Alt text](https://github.com/user-attachments/assets/5f5dec2f-af8c-416e-a59e-8da51ce14cfe)

Back Testing is the fun part. Just set you start and stop. The first time the program may run for a while, as it has to pull any historical data from coinbase. Any data it has pulled before will not have to be re-pulled as it stores it locally in a database. There are 2 tabs there is the chart and the data tab. The chart behaves intuitively allowing you to move around and zoom in. 
### Events
There are four kinds of events you can toggle
1. User Events: these are any time you returned a Trade Order in your simulation, allows you to carefully map your algorithm's behavior
1. Create Events: Any time the system has decided the criteria are satisfied to create an event. For example if the max position's is 1 and you already have a pending order all other orders will be ignores. Also Margin requirements. 
1. Fill Events: Anytime the simulation has filled a pending order, or any time your actual position has changed.
1. Cancel Events: any time you or the system have to initiate a cancel 
### Chart
The system will automatically decide if an indicator belongs overlayed on the candles or if it belongs on its own axis. There is only one additional axis allows so all other not on the candles will be below on the second axis. You can track your real time total equity of open positions as you move your mouse over the chart. Any candle you highlight will show you all events that occurred and their data. If you carefully move your mouse off the chart on that candle that candle's data will remain. A bit clunky but not sure how else to do it. 
### Data
There is a detailed simlog that is a complete debugging of everything that happened. Additionally you can call simlog('mytext') to insert additional debugging information for yourself. Final trading stats are on the right. 