# Clickstream and the e-commerce purchase funnel

[Русская версия](https://github.com/YaraBykova/ecommerce-clickstream-pipeline)

## Project goal

Where do shoppers most often stop, and which product category should the store investigate first? I followed the steps from product view to purchase within a shopping session and compared which categories moved from browsing to the cart.

The project uses Python, PostgreSQL, SQL, Docker Compose, and Matplotlib.

## From product view to purchase

The source archive contains 885,129 events from September 24, 2020 through February 28, 2021. I kept sessions with a recorded ID, one user, and a duration of up to 24 hours. [Dataset on Kaggle](https://www.kaggle.com/datasets/mkechinov/ecommerce-events-history-in-electronics-store)

Within each session, I looked for the first product view, the first add-to-cart event after that view, and the first purchase after the cart event. A session counts once at each step. The products can differ from one step to the next.

![E-commerce funnel showing 477,930 sessions with a view, 38,488 with a later add-to-cart event, and 19,065 with a purchase after the cart event.](docs/images/purchase-funnel.png)

Of all sessions with a product view, **8.05% reached the cart** and **3.99% completed the full sequence through purchase**. Among sessions that reached the cart, **49.53%** ended in a purchase.

## How categories compare

For each category, I checked whether a product from that category was added to the cart after a view. A session where someone viewed both phones and laptops counts in both categories. Across all 107 categories with a recorded name, **9.45%** of session and category pairs with a view reached the cart.

I kept categories with at least 1,000 sessions with a view and an add-to-cart rate below 9.45%. I ranked them by the number of sessions where no product from that category was added to the cart. The chart shows the first five.

![Comparison of five categories. The left panel shows add-to-cart rates and the right panel shows the number of sessions without an add-to-cart event.](docs/images/category-cart-conversion.png)

After session filtering, 27.17% of events had no recorded category name. Those events still count in the overall funnel. For the category comparison, I used the records with a category name. [Methodology and detailed calculations](docs/methodology.md)

## How I checked the data load

Python reads CSV and ZIP files and loads the events into PostgreSQL. The `raw` schema keeps the original records, `core` holds the sessions, and SQL views in `mart` calculate the funnel and category metrics. Matplotlib builds the charts from those views. PostgreSQL runs through Docker Compose.

When I loaded the same batches again, the funnel figures stayed the same. I also checked that a late event is included when its session is recalculated. [Validation report](reports/batch-processing.md) · [How to run the project](docs/setup.md)

## Results and conclusions

**The biggest drop happens right after the product view.** About 92% of sessions with a view ended without an add-to-cart event. Once an item was added, about half of those sessions reached a purchase. I would start by investigating what happens before shoppers add an item.

**I would investigate phones first.** Fewer than 9% of sessions with a phone view reached the cart. Phones had the most sessions without an add-to-cart event among the five shortlisted categories. I would check whether phones were in stock and whether add-to-cart events were recorded consistently. Then I would compare that step on mobile and desktop.

Measuring payment success requires records of payment attempts and their outcomes. The final step in this funnel counts recorded purchases.
