## Begin Trading
To begin trading you simply have to select your algorithm and hit play. It will only buffer 300 ticks in the past for compatibility with coinbase. So that is a live limitation to your indicators at first. When you load the live trading page it should automatically connect to coinbase to see your free margin and total equity. If it does not show up then there is an issue with your key or coinbase cross margin futures account approval

Once you hit play it will revert to the tick granularity set in your trading algorithm. 

<img alt="Live Trading Screen" src="https://github.com/user-attachments/assets/5a62a86f-365f-45e9-8e8c-14b9cd7892de" />


## History
The history tab will show you what happened in each tick() event, Just click on it and it will load up all the data for that tick. If you need to have certain debugging information to see why the live trading is behaving a certain way just include anything in your sim log and it will show up here
<img alt="Live History" src="https://github.com/user-attachments/assets/4c10058e-4094-4d57-96c1-8823d1278352" />

<img alt="Tick Details" src="https://github.com/user-attachments/assets/37a24d19-fc88-4cfa-bd28-0da7b11915b1" />


