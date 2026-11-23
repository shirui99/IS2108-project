# FruitBasket

**Shop for the household. Track what arrives. Know when to restock.**

FruitBasket connects grocery shopping, household pantry tracking and personalised restock suggestions in one Django web application. Customers can shop individually, pool a group purchase or approve recurring subscriptions. A custom staff panel manages the stock, fulfilment and support behind those purchases.

**Built with:** Python · Django · SQLite · scikit-learn · pandas · Pillow

![FruitBasket homepage](docs/screenshots/readme/homepage.png)
*FruitBasket storefront homepage showing the brand introduction, featured groceries, and full six-step workflow overview.*

## From shopping basket to household pantry

A customer orders groceries, staff prepare and dispatch the allocated packs, and confirmed delivery makes eligible items available in the customer’s pantry. Customers can record usage, rate purchases and see reminders based on supplied product dates.

As personal purchase history develops, FruitBasket estimates when products may be needed again and surfaces eligible suggestions on the Restock Shelf. Customers can reorder directly or use the suggested interval when setting up a subscription.

The surrounding features support the same connected journey:
- **Shopping:** Product browsing, category filtering, saved lists, uncommitted session carts and recorded checkout prices.
- **Group purchases:** Members pool quantities towards configured group-price thresholds to unlock bulk savings.
- **Subscriptions:** Customers confirm delivery quantities, a replenishment interval and a spending ceiling.
- **After delivery:** Pantry tracking, perishable date countdowns, verified-purchase reviews and order-linked support.

![FruitBasket product catalogue](docs/screenshots/readme/catalogue.png)
*Server-rendered product catalogue with category filtering, real-time stock validation, pack sizes and direct cart actions.*

## Technical highlights

### Stock handling across competing actions
Inventory is tracked as individual packs linked to receipt batches. Checkout allocates sellable packs, while staff corrections and write-offs protect packs already allocated to orders.

Transactions and conditional database updates coordinate these operations. If an allocation or release fails, changes roll back together. Idempotency checks prevent duplicate stock deductions across concurrent checkouts and adjustments.

### An enforced order lifecycle
Orders advance through `placed` &rarr; `preparing` &rarr; `dispatched` &rarr; `delivered`. Fulfilment uses the packs reserved at checkout, avoiding duplicate deductions during preparation.

Placed-order cancellation coordinates stock release, a simulated refund and retained allocation snapshots in one transaction. Recorded purchase prices and batch details remain inspectable after packs return to stock. Personal and subscription purchases enter the pantry after delivery; pooled group purchases are excluded.

### Subscriptions that can recover from failure
Due subscriptions reuse the core checkout service and apply stock, active product and spending-ceiling checks. A failed eligible cycle displays a specific hold reason and retains its due date.

After inventory replenishment or correction, staff can retry that same cycle. A unique subscription-and-scheduled-date identity, transactional processing and conditional updates prevent duplicate orders. Staff views and management commands share the same processing service.

### Group purchasing with pooled pricing
Group members contribute product quantities to a shared purchase. The combined quantity determines whether a configured group-price threshold applies, and checkout records the resulting purchase prices for each participant.

Membership, individual contributions and the resulting order remain linked for inspection. Group pricing applies strictly to the group-purchase workflow; ordinary checkout uses regular pricing.

### Operational changes with an audit trail
The custom staff panel (`/adminpanel/`) handles catalogue items, batches, stock advice, fulfilment, customer support, prediction inspection and review moderation without exposing Django's default admin.

Stock adjustments record reasons, affected quantities, staff identity and timestamps. Cancellation snapshots preserve purchase evidence, while moderation retains the customer’s original wording and rating alongside visibility-change history. Protected actions enforce active staff permissions and CSRF-protected POST requests.

### Personalised restocking with machine learning
FruitBasket uses a saved histogram-based gradient boosting regression pipeline (`HistGradientBoostingRegressor`) serialized with `joblib` to estimate days until the next personal purchase of a product.

Inputs comprise household size, product category, purchased quantity and previous purchase interval. Group and subscription orders are excluded from personal purchase history to avoid distorting routine consumption cycles.

The estimate supports Restock Shelf selection and subscription interval suggestions. Availability and subscription eligibility are checked separately. When history is insufficient or inference fails, labelled training-median estimates provide a deterministic fallback where possible.

Staff can capture and inspect the calculation’s inputs, date anchor, result, fallback reason and declared model version. Saved captures preserve historical records rather than recomputing them.

On the verified chronological synthetic test partition of 5,524 examples (recorded in model metadata with an evaluation cutoff date):

| Approach | Mean absolute error |
| --- | --- |
| Previous purchase interval baseline | 5.375 days |
| Training-only category median baseline | 4.012 days |
| Adopted gradient boosting model | 3.776 days |

The model improves estimated purchase timing over both baselines. These results measure synthetic repeat-purchase behaviour; they do not establish real-world accuracy or predict physical depletion or food expiry.

![Personalised Restock Shelf](docs/screenshots/readme/restock.png)
*Personalised Restock Shelf surfacing due items with explicit provenance labels (`MODEL` estimate vs. `INITIAL` fallback).*

## Run locally

The saved model metadata records Python 3.13.5. From the repository root:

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

Open **http://127.0.0.1:8000/**. Custom staff access is available at **/adminpanel/login** and requires an active staff account.

Back up an existing database before applying migrations. See the [setup notes](fruitbasket/readme.txt) for optional integrations and management commands.

## Project context

Built as an NUS IS2108 pair project by **Muhammad Husaini** and **Wu Shirui**, combining customer-facing storefront workflows with custom staff operations and an integrated prediction pipeline.

Payments and delivery updates are simulated. ML training and evaluation use synthetic data. Concurrency checks primarily target SQLite; the project does not claim production-scale validation.
