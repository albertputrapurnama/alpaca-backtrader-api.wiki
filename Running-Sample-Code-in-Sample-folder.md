# Prerequisites

* Python version >3.5
* Installed `backtrader` 
* Alpaca Key ID
* Alpaca Secret Key

# Getting started

* Navigate to the root of the `alpaca-backtrader-api` folder
* Run `python3 -m sample.alpacatest --keyid <your alpaca key id> --secretkey <your alpaca secret key> --data0 <stock ticker symbol> --timeframe Minutes --historical --fromdate 2019-1-1`

You can change the flags to suit your needs. The above code will plot the graph of any valid company's stock price from January 1st 2019 to date. You can see other flags by running python3 -m sample.alpacatest

# Happy Trading!