# Clickstream and the e-commerce purchase funnel

## Project goal

I wanted to find where shoppers most often stop on the way to a purchase and which product categories are worth a closer look. I used store events to build a funnel that follows product views, add-to-cart events, and purchases.

The second part of the project was handling data that arrives in batches. A batch can arrive twice, and an event can turn up after its session has already been processed. The funnel has to stay accurate in both cases.

**Stack** includes Python, PostgreSQL, SQL, Docker Compose, and Matplotlib.

[Русская версия](https://github.com/YaraBykova/ecommerce-clickstream-pipeline)

## Data

The source contains 885,129 events from September 24, 2020 to February 28, 2021. I used the session IDs from the source and kept sessions with an ID, exactly one user, and a duration of at most 24 hours. That left 806,078 events.

Of those events, 27.17% are missing a category name. They still count toward the overall funnel. The category comparison uses events with a recorded category name. [Dataset on Kaggle](https://www.kaggle.com/datasets/mkechinov/ecommerce-events-history-in-electronics-store)

## Overall funnel

Within each session, I looked for the first product view, the first add-to-cart event after that view, and the first purchase after the cart event. Each step has to occur later than the previous one. A session counts once at each step, and the products can differ from one step to the next.

![Overall funnel showing 477,930 sessions with a view, 38,488 with a later add-to-cart event, and 19,065 with a purchase after the cart event.](docs/images/purchase-funnel.png)

Of the 477,930 sessions with a product view, **8.05%** reached the cart and **3.99%** completed the full sequence through purchase. Both percentages in the chart use sessions with a view as the starting point. Among the 38,488 sessions that reached the cart, **49.53%** ended in a purchase.

## Add-to-cart rates by category

For each category, I calculated the share of sessions in which someone viewed a product and then added a product from that same category to the cart. A session with views of both phones and laptops counts in both categories. Across 107 categories, 32,571 of the 344,777 session and category pairs with a view reached the cart. That gives an overall rate of **9.45%** for the category comparison.

I kept categories with at least 1,000 sessions with a view and an add-to-cart rate below 9.45%. I then ranked them by the number of sessions with a view and no later add-to-cart event in the same category. The chart shows the top five.

![Add-to-cart rates by category. The left panel shows conversion rates and the right panel shows the number of sessions without a later add-to-cart event.](docs/images/category-cart-conversion.png)

[Methodology and calculation tables](docs/methodology.md)

## How the data gets from files to charts

Python reads CSV and ZIP files and loads the events into PostgreSQL. The `raw` schema stores the source records, and `core` stores the sessions that passed filtering along with their related data. The SQL views in `mart` calculate the funnel and the category metrics. Matplotlib builds both charts from those views. I run PostgreSQL locally with Docker Compose.

The loader registers each batch, so loading the same batch again adds zero rows. When a late event arrives, the pipeline recalculates only the sessions it affects. For example, a view at 10:00 and a purchase at 10:10 might arrive first. If an add-to-cart event recorded at 10:05 comes in later, the recalculated session reaches the purchase step. A load failure rolls back the database changes. Matching the same event across different batches requires a source event ID.

[Load the data, build the charts, and run the tests](docs/setup.md)

## Results and conclusions

The biggest drop in the funnel was between viewing a product and adding it to the cart. I would start the follow-up with **phones**. Of the 49,264 sessions with a phone view, 4,261 included an add-to-cart event in that category, a rate of 8.65%. TVs had a lower rate of 4.02%. Phones had the most sessions without an add-to-cart event among the categories I selected, with **45,003**. I would start by finding which products account for most of those views and checking whether cart events are being recorded consistently.

To check that batch loading produced the same results, I split the full archive into nine batches and loaded them in order. The results matched a full rebuild across all nine tables and views I checked. Loading all batches again added zero rows. All 21 PostgreSQL integration tests passed, including the case where an add-to-cart event arrives after the purchase event even though it happened earlier. [Pipeline validation report](reports/batch-processing.md)
