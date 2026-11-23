# FruitBasket

**Shop for the household. Track what arrives. Know when to restock.**

FruitBasket connects grocery shopping, household pantry tracking and personalised restock suggestions in one Django web application. Customers can shop individually, pool a group purchase or approve recurring subscriptions. A custom staff panel manages the stock, fulfilment and support behind those purchases.

**Built with:** Python · Django · SQLite · scikit-learn · pandas · Pillow

![FruitBasket homepage](docs/screenshots/readme/homepage.png)

*The FruitBasket homepage introduces the shopping experience and connected household workflow.*

## From shopping basket to household pantry

A customer orders groceries, staff prepare and dispatch the allocated packs, and confirmed delivery makes eligible personal and subscription purchases available in the customer’s pantry.

Customers can record usage, rate purchases and see reminders based on recorded product dates. As personal purchase history develops, FruitBasket estimates when products may be purchased again and surfaces eligible suggestions on the **Restock Shelf**.

Five features connect this journey:

1. **Individual shopping:** Browse and filter products, save items for later, manage a session-based cart and check out with recorded purchase prices.
2. **Group purchases:** Pool quantities with other members to reach configured group-price thresholds.
3. **Flexible subscriptions:** Confirm product quantities, a delivery interval and a spending ceiling.
4. **Pantry tracking:** Track supplied dates, record items as used or discarded, and review delivered purchases.
5. **Personalised restocking:** See eligible products predicted to be due within three days, including overdue suggestions.

Order tracking and order-linked support help customers follow up on their purchases.

![FruitBasket product catalogue](docs/screenshots/readme/catalogue.png)

*The catalogue brings together product photos, pack sizes, prices, ratings and shopping controls.*

## Engineering behind the experience

### Stock integrity across competing actions

**Checkout and staff inventory changes coordinate so the same pack cannot be allocated twice.**

Inventory is tracked as individual packs, with receipt batches providing traceability for newly received stock. Checkout claims sellable packs; corrections and write-offs protect packs already allocated to orders.

Transactions roll back incomplete operations. Conditional pack claims protect against competing allocations, while request deduplication prevents repeated inventory adjustments.

### Traceable fulfilment and cancellation

**Orders follow enforced transitions, and cancellation preserves the evidence behind a purchase.**

The lifecycle is `placed` → `preparing` → `dispatched` → `delivered`. Preparation uses packs reserved at checkout, avoiding another stock deduction.

Placed-order cancellation coordinates stock release, a simulated refund and retained allocation snapshots in one transaction. Recorded prices and batch details remain inspectable after packs return to stock. Eligible personal and subscription packs enter the pantry after delivery; pooled group purchases are excluded.

### Subscriptions that recover from failure

**A failed cycle can be corrected and retried without creating duplicate successful orders for that cycle.**

Due subscriptions reuse checkout’s stock, active-product and spending-ceiling checks. An eligible failed cycle displays its hold reason and retains its due date.

After correcting the issue, staff retry the same cycle. Unique subscription-and-scheduled-date identities, transactions and conditional updates protect processing. Staff screens and management commands share the same service.

### Pooled pricing with retained contributions

**Group members combine quantities to qualify for configured group prices.**

Checkout records purchase-price snapshots on the pooled order’s allocated packs. Membership, individual contribution quantities and the resulting order remain linked for inspection.

Group pricing applies to the group-purchase workflow; ordinary checkout uses regular pricing.

### Staff operations with an audit trail

**Operational changes remain explainable after they happen.**

The custom staff panel covers catalogue and photo management, batches, stock advice, fulfilment, customer support, prediction inspection and review moderation.

Stock adjustments record reasons, quantities, staff and timestamps. Moderation changes visibility without editing the customer’s wording or rating. Protected actions enforce active-staff access and CSRF-protected POST requests.

## Personalised restocking with machine learning

FruitBasket uses a saved **histogram-based gradient boosting regression pipeline** (`HistGradientBoostingRegressor`) to estimate days until the next personal purchase of a product.

Predictions use four inputs: household size, product category, purchased quantity and the previous purchase interval. Linked group and subscription orders are excluded to keep estimates focused on personal on-demand purchasing.

The estimate supports Restock Shelf selection and subscription interval suggestions. Availability and subscription eligibility are checked separately. Insufficient history or failed inference uses clearly labelled training-median initial estimates where possible; otherwise, the result is unavailable.

Staff can capture the inputs, date anchor, result, fallback reason and declared model version. Saved captures preserve the calculation rather than recomputing historical entries.

On the recorded **chronological synthetic test partition of 5,524 examples**:

| Approach | Mean absolute error |
|---|---:|
| Previous purchase interval baseline | 5.375 days |
| Training-only category median baseline | 4.012 days |
| **Gradient boosting model** | **3.776 days** |

Mean absolute error measures the average absolute prediction error in days. The model improves on both baselines in this evaluation. These synthetic results do not establish real-world performance or predict physical depletion or food expiry.

![Personalised Restock Shelf](docs/screenshots/readme/restock.png)

*The Restock Shelf presents suggested products with clearly labelled ML or initial estimates.*

## Run locally

The saved model metadata records **Python 3.13.5**.

Back up an existing database before applying migrations. From the repository root:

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

Install dependencies and start the application:

```bash
python -m pip install -r requirements.txt
cd fruitbasketproj
python manage.py migrate
python manage.py runserver
```

Open **http://127.0.0.1:8000/**. The custom staff login is at **/adminpanel/login** and requires an active staff account.

### Optional demo data

On a disposable local/demo database, run these commands from the folder containing `manage.py`:

```bash
python manage.py seed_catalog
python manage.py seed_demo
```

Seed commands may modify existing demo records or credentials. Use a separate database copy when preserving existing data.

See the [setup notes](fruitbasket/readme.txt) for optional integrations and management commands.

## Project context

Built by **Muhammad Husaini** and **Wu Shirui** as an **NUS IS2108 pair project**, combining customer-facing workflows, custom staff operations and an integrated prediction pipeline.

Payments and delivery updates are simulated. ML training and evaluation use synthetic data. Concurrency checks primarily target SQLite; the project does not claim production-scale validation.
