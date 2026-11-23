# FruitBasket

**Shop for the household. Track what arrives. Know when to restock.**

FruitBasket is a Django grocery web app that connects shopping, household pantry tracking and personalised restock suggestions. Customers can buy individually, pool a group purchase or approve a recurring subscription, while staff manage the operations behind each order.

![FruitBasket homepage](docs/screenshots/readme/homepage.png)
*FruitBasket storefront homepage showcasing the integrated grocery shopping and pantry tracking workflow.*

## A connected grocery experience

- **Shop your way.** Browse products, save items for later, check out or pool quantities with a group to unlock configured group prices.
- **Follow the delivery.** Track orders from placed to preparing, dispatched and delivered. Delivered personal and subscription purchases become available in the customer’s pantry.
- **Keep the household organised.** Track pantry items, record usage and ratings, and see reminders based on recorded product dates.
- **Plan the next purchase.** Discover products on the Restock Shelf or confirm a suggested subscription interval and spending ceiling. Suggestions support the customer’s decision; they do not authorise a purchase.

Verified-purchase reviews and order-linked support connect feedback to the shopping journey.

![FruitBasket product catalogue](docs/screenshots/readme/catalogue.png)
*Server-rendered product catalogue with category filtering, real-time stock validation, and direct cart actions.*

## Restocking with machine learning

A saved **histogram-based gradient boosting regression pipeline** estimates the days until a customer’s next personal purchase of a product. It uses household size, product category, purchased quantity and the previous purchase interval. Group and subscription purchases are excluded from that personal purchase history.

The estimate helps select products due within three days for the Restock Shelf and suggests a subscription interval. Product availability and subscription rules still apply. When history or the model is unavailable, labelled median-based initial estimates provide a fallback where possible.

Staff can capture and inspect the inputs, date anchor, result, fallback reason and declared model version. Saved captures retain their original values. The model predicts repeat purchasing, rather than food expiry or physical depletion; its training and evaluation data are synthetic.

![Personalised Restock Shelf](docs/screenshots/readme/restock.png)
*Personalised Restock Shelf surfacing due items with explicit provenance labels (ML estimate vs. initial fallback).*

## Behind the storefront

A custom staff panel brings together catalogue and photo management, batch receipts, stock corrections, reasoned write-offs, stock advice, fulfilment, customer support, review moderation and due-subscription processing. Held subscription cycles can be retried after correction without creating another successful order for the same cycle.

The engineering focuses on keeping those workflows consistent:

- **Stock integrity:** transactional allocation and conditional updates coordinate checkout, fulfilment, cancellation and inventory changes.
- **Traceable history:** recorded purchase prices, cancellation snapshots and adjustment/moderation audits preserve the evidence behind operations.
- **Protected actions:** active-staff checks, customer ownership checks and CSRF-protected POST requests guard changes.
- **Clear separation:** server-rendered Django pages handle the application; a reusable scikit-learn pipeline supplies estimates.

## Run locally

Use Python 3.13; the saved model metadata records Python 3.13.5. From the repository root:

```bash
cd fruitbasket
python -m venv venv
```

Activate the environment:

```powershell
# Windows PowerShell
.\venv\Scripts\Activate.ps1
```

```bash
# macOS / Linux
source venv/bin/activate
```

Then install and start the app:

```bash
python -m pip install -r requirements.txt
cd fruitbasketproj
python manage.py migrate
python manage.py runserver
```

Open **http://127.0.0.1:8000/**. The custom staff login is at **/adminpanel/login** and requires an active staff account. Back up an existing database before applying migrations.

See the [setup notes](fruitbasket/readme.txt) for optional integrations and management commands.

**Built with:** Python · Django · SQLite · HTML/CSS · scikit-learn · pandas · Pillow

## Project context

Developed as an NUS IS2108 pair project. Payments and delivery updates are simulated. The application is an academic prototype; synthetic model results do not establish real-world prediction accuracy.
