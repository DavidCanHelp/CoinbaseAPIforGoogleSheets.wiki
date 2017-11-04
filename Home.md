Welcome to the CoinbaseAPIforGoogleSheets wiki!

This is where you can learn more about using the Google Sheets add-on in your spreadsheets.

## Usage
Select a cell to display the quote you want, and edit that cell. Type `=BTC()` and save by pressing enter or return. An API request is made to the Coinbase API and a quote in USD is returned as a string. That numeric string is multiplied by 1.0 and returned to your cell. You can format with the $ currency formatter to make it look pretty.