# Welcome to the **Currency Exchange Training Module**!  

In this session, you’ll modify an existing .NET MAUI application to integrate a live exchange rate API.  
This hands-on project will strengthen your understanding of APIs, JSON parsing, and UI integration.  


---

## Pre-Requisites for Training Module:
* Basic Knowledge of C# programming
* Familiarity with object-oriented programming (OOP) concepts
* Installed Visual Studio 2022 with .NET MAUI workload
* Internet access to make API requests

---

## Table of Contents: 
1. Training Module Overview
2. Learning Objectives
3. Introduction to API
4. .NET Maui Starter Code
5. Importing API
6. Interpreting JSON Response
7. Variables for Parsing/Storing Data
8. Displaying API Response in the UI
9. RoboHash (For Fun)
10. Updating the JSON text button
11. Error Handling
12. Solution
13. Extra Credit

---

## Training Module Overview
In this training module, we will introduce REST APIs, teach how to make GET requests, and retrieve JSON-formatted data.  
Students will learn how to initiate user-driven API requests by creating a Currency Converter .NET MAUI application using the ExchangeRate.API.  

We will discuss how to parse the JSON data and store it in variables for further processing.  
This module will give students the opportunity to practice filtering and formatting the response data, utilizing C# methods, to deploy dynamic results in the UI.  

By the end of the module, students will understand how to:
* Ingest API responses
* Apply OOP concepts within a .NET MAUI application
* Interact with a responsive UI for desktop (with potential to extend to other platforms)

--- 

## Learning Objectives
* Import and integrate an API into a .NET Maui application
* Utilize Get requests for APIs, customized by user input, to retrieve data
* Interpret API response data formats with the focus on JSON
* Parse and store API data into C# variables for handling
* Filter and format API response data for presentation on the application UI

---

## Introduction to API: 
An API (Application Programming Interface) allows applications to exchange data. In this training, we’ll use the ExchangeRate API to fetch live currency exchange rates.

When using APIs, there are a few access models you should be aware of:
1. **Open API (No Key Required)**
* Anyone can make requests directly without authentication.
* Great for beginners, testing, and quick prototypes
* Limitation: may have stricter rate limits (e.g., requests per day/hour).
> Example: `https://open.er-api.com/v6/latest/USD`
2. **Free API with Access Key**
* Requires signing up for an API key, which is then included in each request.
* Benefits: higher reliability, better request limits, and sometimes more data options.
* Limitation: usually capped per month.
> Example: `https://v6.exchangerate-api.com/v6/YOUR-API-KEY/latest/USD`
3. **Paid API (Subscription or Pay-as-You-Go)**
* Requires a paid plan with an API provider.
* Provides the highest reliability, enterprise-level support, advanced features (like historical data), and larger request limits.

In this module, we will start with the Open API, so you don’t need to manage keys. Once you’re comfortable, you’ll see how easy it is to update your code to use an API key if your project grows and you need more reliability or higher request limits.

---

## .NET Maui Starter Code
### Getting the Starter Project
1. Clone the Repository
[https://github.com/MattIRL/CurrencyExchange](https://github.com/MattIRL/CurrencyExchange)
2. Build the solution <br />
(F6, or select Build Solution from the Build menu)

### .NET MAUI Starter Code Overview
The starter project provides a basic framework for a Currency Exchange application. 

#### Files & Structure
`MainPage.xaml` defines the user interface using a Grid inside a ScrollView. Key components include:
* Entry for amount
* From and To currency pickers
* Submit/Convert button
* Labels to display results
* RoboHash image and name for visual feedback
* JSON editor toggle for raw API response

`MainPage.xaml.cs` handles logic for:<br/>
* Parsing user input
* Fetching exchange rates (placeholder logic provided initially)
* Updating UI elements dynamically
* Showing raw JSON response in a toggleable editor

#### Placeholder Logic
The starter code includes placeholder logic, which allows students to run the app without errors before connecting to a real API.

<img width="914" height="711" alt="Placeholder code for OnSubmitCLicked method" src="https://github.com/user-attachments/assets/7079e2d4-3c7d-4154-b93d-1b3f5c8a9550" />



---

## Importing API 
This training module utilizes the [ExchangeRate API](https://www.exchangerate-api.com/) for real-time currency conversion. 
We’ll use `HttpClient` to send a GET request to the API endpoint.  

1. Create an HttpClient variable for interacting with the API. <br />
`private readonly HttpClient httpClient = new HttpClient();`\
This bit of code allows us to use the HttpClient class to connect to a URL and receive a response.<br />
2. Place the API URL into a variable, using the data from the `fromCurrency` picker <br />
`string url = $"https://open.er-api.com/v6/latest/{fromCurrency}";`\
Inserting the `fromCurrency` variable allows the end user to select which currency they are starting with. This variable must go below the picker retrieval, after it checks the user has chosen both `fromCurrency` and `toCurrency` </br>
3. Use the URL to query the API and store the `response` in a new variable. <br />
`var response = await httpClient.GetStringAsync(url);` <br />
4. Because this variable is using an `await` for the `httpClient.GetStringAsync()` method, we will need to make sure the `OnSubmitClicked()` method is async as well. <br />
Update the `OnSubmitClicked` method to be async. (Visual Studio 2022 <em>may</em> automatically add this, but double check.) <br />
`private async void OnSubmitClicked(object sender, EventArgs, e)`<br />


---

## Interpreting JSON Response

**Example response:**<br/>
`{`\
`		"result": "success",`\
`		"provider": "https://www.exchangerate-api.com",`\
`		"documentation": "https://www.exchangerate-api.com/docs",`\
`		"terms_of_use": "https://www.exchangerate-api.com/terms",`\
`		"time_last_update_unix": 1585267200,`\
`		"time_last_update_utc": "Fri, 27 Mar 2020 00:00:00 +0000",`\
`		"time_next_update_unix": 1585353700,`\
`		"time_next_update_utc": "Sat, 28 Mar 2020 00:00:00 +0000",`\
`		"time_eol_unix": 0,`\
`		"base_code": "USD",`\
`		"rates": {`\
`				"USD": 1,`\
`				"AUD": 1.4817,`\
`				"BGN": 1.7741,`\
`				"CAD": 1.3168,`\
`				"...": 7.8536,`\
`				"...": 1.3127,`\
`				"...": 7.4722,`\
`				etc. etc.`\
`		}`\
`}`

**Key Properties:**
* `result` → Indicates whether the request was successful ("success") or if there was an error.
* `provider` → URL to the provider to show source documentation.
* `documentation` → URL to the official API documentation for further reference.
* `terms_of_use` → URL to the API terms of service.
* `time_last_update_unix` / `time_last_update_utc` → The timestamp of the most recent exchange rate update.
* `time_next_update_unix` / `time_next_update_utc` → When the next update is expected.
* `base_code` → The reference currency from which all conversion rates are calculated (USD in this example).
* `rates` → A dictionary containing target currencies as keys and their corresponding exchange rate relative to base_code as values.

---

## Variables for Parsing/Storing Data

We will need to create variables to store our newly acquired API response.

1. Parse the JSON response and save it to a new variable `doc`. <br/>
`using var doc = JsonDocument.Parse(response);` <br />
Putting `using` in front of the variable ensures the disposal of this variable as soon as it is out of scope. <br />
The `JsonDocument.Parse()` method takes the string `response` and transforms it into a format that C# can parse. <br />
2. Create a new variable with the JSON information, allowing access to the root, or top-level, JSON objects/arrays/values.<br />
`var root = doc.RootElement;` <br />
Now we can use the `root` variable to get a response with information containing only data for `provider`, `time_last_update_unix`, etc.

---

## Displaying API Response for UI

Now that we have our API response parsed and stored in accessible variables, we need to create some variables for the data we want to display. <br />
1. Let's update the variable for the exchange rate in relation to our `toCurrency` selection. <br />
`decimal exchangeRate = root.GetProperty("rates").GetProperty(toCurrency).GetDecimal();` <br />
(This creates a decimal variable `exchangeRate` based on the `"rates"` property, selecting the `toCurrency` rate, and converting it to a decimal.) <br />
2. Next, we want to take that exchange rate, multiply it by the user input `amount`, and use that to update the `convertedAmount` variable. <br />
`decimal convertedAmount = amount * exchangeRate;` <br />
(This calculation could be done in the application output, but since we have it displayed in multiple places, it's best practice to create a variable.)<br />
3. We want to display information about where we are getting the exchange rate, so we need access to the `provider` property of our JSON. <br />
`string? provider = root.GetProperty("provider").GetString();` <br />
(This creates a nullable string variable `provider` and assigns the `"provider"` property information from the JSON file, converting it to a string.) <br />
With our information stored and calculated, we can finally update the UI with our API data. <br />
1. Let's update the `CurrencyResult.Text` with the API response data variables. <br />
`CurrencyResult.Text = $"{amount:F2} {fromCurrency} is worth {convertedAmount:F2} {toCurrency}.";` <br />
(Here, we are updating the `CurrencyResult.Text` to show the starting amount, with 2 decimal places of accuracy, starting currency, converted amount, with 2 decimal places of accuracy, and the converted currency.
2. Now we need to update the `AdditionalInfo.Text` with some more information from the API. <br />
`AdditionalInfo.Text = $"\nThis is an Exchange rate of 1 : {exchangeRate:F4}" +` <br /> 
`$"\nThis information is provided by\n{provider}";`<br />

---

## RoboHash (For Fun)

While trying to pick an API for this project, we came across the RoboHash API. It was far too simple to implement for the assignment, but we wanted to share it with you all the same.

The [RoboHash API](https://robohash.org/) allows you to generate a random image of a robot based on the input URL. By requesting `https://www.robohash.org/{variable}.png`. Here is how we implemented it: <br />
1. Update the existing `roboImage.Source` `<Image>` with the `convertedAmount` and `toCurrency` variables. <br />
`roboImage.Source = $"https://www.robohash.org/{convertedAmount}{toCurrency}.png";` <br />
2. Update the existing `roboImage.Text` with the `convertedAmount` and `toCurrency` variables as well. <br />
`roboName.Text = $"This robot is named '{convertedAmount:F2} {toCurrency}'.";` <br />

---

## Updating the JSON text button

We could just dump the contents of `response` into the `apiResponseEditor.Text`, but it's not very pretty. Let's do it so the text is formatted and easy to read.
1. Since we've already parsed the JSON and filtered its `Root.Element`s, we just need to update the `apiResponseEditor.Text` in an organized way. <br />
`apiResponseEditor.Text = JsonSerializer.Serialize(`\
`		root,`\
`		new JsonSerializerOptions { WriteIndented = true }`\
`);` <br />
This serializes the existing `root` variable and applies the `JsonSerializerOptions` to write the text indented. <br />
<br />
Now our `Show/Hide JSON` displays the API response in an easy-to-read manner.

---

## Error Handling

The app is working properly now... but what if the API format changes or the website goes down? We should add some error handling.
1. Wrap the code starting with `string url = $"https://open.er-api.com/v6/latest/{fromCurrency}";` <br />
and ending with `roboName.Text = $"This robot is named '{convertedAmount:F2} {toCurrency}'.";` <br />
in a `try {}` block. <br />
(This will have the app attempt to communicate with the API, and have an option to fall back on if it fails.) <br />
2. Add a catch block with some error messaging. <br />
`catch (Exception ex)`\
`{`\
`		CurrencyResult.Text = $"Error retrieving exchange rate: {ex.Message}";`\
`}` <br/>

---

## Solution

<details>
<summary>View Solution</summary>
<br />
Your final OnSubmitClicked method should look like this:
<img width="1011" height="1391" alt="image" src="https://github.com/user-attachments/assets/4a28b12b-7c94-4023-aa4d-c166d10935ce" />

A link to the final code can be found at [https://github.com/MattIRL/CurrencyExchange_Solution](https://github.com/MattIRL/CurrencyExchange_Solution)

</details>

---

## Assessment Quiz

[Assessment Quiz] (https://forms.gle/T5KrfMsu8J8bVUmA6)

---

## Extra Credit

Take a look at the [RoboHash API](https://robohash.org/) and see if you can make it generate a monster, or a cat instead of the robot!
