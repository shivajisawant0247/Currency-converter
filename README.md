# Currency Converter

A simple currency converter web application that fetches real-time exchange rates using the Fawaz Ahmed Currency API.

## Features

- Convert between 160+ currencies
- Real-time exchange rates from [Fawaz Ahmed Currency API](https://github.com/fawazahmed0/currency-api)
- Country flags displayed for selected currencies (via flagsapi.com)
- Default conversion: USD to INR
- Swap currencies with the swap button
- Responsive design

## Features

- **Currency Selection**: Dropdown menus with 160+ currency codes mapped to country flags
- **Real-time Rates**: Fetches live exchange rates from `cdn.jsdelivr.net/npm/@fawazahmed0/currency-api`
- **Flag Display**: Country flags displayed next to currency selectors using flagsapi.com
- **Default Values**: Defaults to USD (From) and INR (To)
- **Swap Button**: Swap from/to currencies with the swap icon
- **Default Amount**: Defaults to 1 unit
- **Auto-fetch on Load**: Fetches exchange rate on page load

## Project Structure

```
Currency-converter/
├── index.html      # Main HTML structure
├── style.css       # Styling
├── app.js          # Main application logic
├── codes.js        # Currency code to country code mapping (160+ currencies)
└── README.md       # This file
```

## Files

### `index.html`
Main HTML structure with:
- Amount input field
- From/To currency dropdowns with flag images
- Swap button (arrow icon)
- Exchange rate display message
- Convert button

### `style.css`
- Centered container with card design
- Responsive layout using flexbox
- Styled form elements (inputs, selects, button)
- Flag images in select containers

### `codes.js`
Currency code to country code mapping (160+ currencies) for flag display via flagsapi.com

### `app.js`
Main application logic:
- Populates currency dropdowns from `countryList`
- Fetches exchange rates from Fawaz Ahmed Currency API
- Updates flag images on currency change
- Calculates and displays converted amount
- Auto-fetches rate on page load

## API Used

- **Exchange Rates**: `https://cdn.jsdelivr.net/npm/@fawazahmed0/currency-api@latest/v1/currencies/{currency}.json`
- **Flags**: `https://flagsapi.com/{countryCode}/flat/64.png`

## Usage

1. Open `index.html` in a browser
2. Enter an amount
3. Select "From" and "To" currencies
4. Click "Get Exchange Rate" or wait for auto-fetch on load

## Default Values

- **From**: USD (United States Dollar)
- **To**: INR (Indian Rupee)
- **Amount**: 1