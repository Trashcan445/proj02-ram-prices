# Project 02 Proposal: Predicting RAM Prices: Buy Now or Wait?

**Team members:** Pano Klironomos

See the [Project 02 instructions](https://data385.github.io/project/proj02_wholegame.html) for what goes in each section. Bullet points are great. Put any images in an `img/` folder.

## 1. Problem statement

I want to help gamers and hobby PC builders decide if they should upgrade their RAM now or hold off for later to potentially save money. I expect to find that DDR5 RAM prices have been increasing overall, while DDR4 RAM prices have been increasing but less so. I want to use these trends to predict prices at least a month into the future. With the price of RAM being tied into complicated and volatile geopolitics and unpredictable AI advancements, a simple mathematical prediction of future pricing should not be taken as completely accurate.


## 2. Research question

How has price per gigabyte changed over time for DDR4 and DDR5 RAM, and how can these trends be used to predict future prices?


## 3. Data acquisition

I got my dataset from [RamList](https://ramlist.com/), a price comparison website that tracks prices from retail listings of computer memory and storage. 

One row in the RamList prices CSV represents a single day and the day's corresponding DDR4 and DDR5 price per GB, as well as median kit prices.

The dataset contains 171 days of price data, which can be made into 342 observations using both DDR4 and DDR5.


### a. Confirm viability

I downloaded the [dataset](https://ramlist.com/ram-price-index.csv), which is free to use with attribution as stated in their [methodology](https://ramlist.com/price-index-methodology). It is collected from public retail listings on Newegg, eBay, Walmart, and Best Buy.


### b. Variables of interest

| Variable | Type | Description |
|---|---|---|
| date | Quantitative (Time) | Date the prices were recorded |
| ram_generation | Categorical | DDR4 or DDR5 |
| ddr5_price_per_gb | Quantitative | DDR5 price per GB (USD) |
| ddr4_price_per_gb | Quantitative | DDR4 price per GB (USD) |
| ddr5_32gb_median | Quantitative | Median price of DDR5 32 GB kits (USD) |
| ddr5_64gb_median | Quantitative | Median price of DDR5 64 GB kits (USD) |
| ddr4_32gb_median | Quantitative | Median price of DDR4 32 GB kits (USD) |
| ddr4_64gb_median | Quantitative | Median price of DDR4 64 GB kits (USD) |

## 4. Data example

[Data example pdf link](data_management.pdf)


## 5. EDA

I plan to use:

- read_csv() and glimpse() (already used in #4 to import and inspect the data)

- is.na() to check for missing values

- pivot_longer() to separate DDR4 and DDR5 observations

- ggplot() and geom_line() to visualize RAM prices over time

- geom_boxplot() to compare the distributions of DDR4 and DDR5 prices


## 6. Modeling

I plan to use simple linear regression for DDR4 and DDR5, with time as the predictor and price per GB as the response. If the R-squared value is low, I will try quadratic regression, which I learned in Stats, to see if it better fits the data and predicts future prices. 


## 7. Communicate

I want to communicate my results and findings using a short slides presentation. 


## 8. LLM disclaimer

I will use my ChatGPT account for help when I get stuck writing R code and possibly for researching. I intend to do the modeling, analysis, and write-up without assistance. Since my dataset contains publicly available retail prices and no personal information, there are few data privacy concerns. I will avoid sharing personal or sensitive information to ChatGPT.

