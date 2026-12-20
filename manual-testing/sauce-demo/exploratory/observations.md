# Exploratory Observation Register

## OBS-001 — Multiple-Unit Product Selection

- Source: EXP-001
- Date: 2026-12-20
- Feature: Inventory
- Classification: Usability concern / requirement question
- Status: Open for requirements clarification

### Actual Observation

The learner observed no available mechanism to add
multiple units of the same product from the inventory
interface.

### Potential Customer Impact

Customers may be unable to purchase more than one
unit of an individual product.

### Requirement Question

Should customers be able to select multiple units
of the same product?

### Disposition

Not classified as a confirmed defect because the
intended quantity-management requirements are unknown.

## OBS-002 — Non-Editable Cart Quantities

- Source: EXP-001
- Date: 2026-12-20
- Feature: Shopping cart
- Classification: Usability concern / requirement question
- Status: Open for requirements clarification

### Actual Observation

The learner observed no available mechanism to
increase or decrease an individual product quantity
within the cart interface.

### Potential Customer Impact

Customers may be unable to adjust the quantity of
an individual product before checkout.

### Requirement Question

Should the cart provide editable product quantities?

### Disposition

Potential enhancement rather than a confirmed defect.

## OBS-003 — Multiple-Unit Pricing Coverage Limitation

- Source: EXP-001
- Date: 2026-12-20
- Feature: Pricing and checkout
- Classification: Testability / coverage limitation
- Status: Recorded

### Actual Observation

The observed inventory and cart interfaces did not
provide a mechanism for selecting multiple units
of an individual product.

### Testing Impact

Pricing calculations for multiple units of the same
product could not be exercised through the observed
user interface.

### Disposition

No pricing calculation defect was demonstrated.

This limitation does not establish that the underlying
application would calculate multiple-unit prices
incorrectly.

## Illustrative Enhancement Proposal

### ENH-001 — Support Editable Product Quantities

As a customer, I want to adjust product quantities
in my shopping cart so that I can purchase multiple
units of the same product.

### Proposed Acceptance Criteria

- Customers can select multiple units of a product.
- Customers can increase or decrease cart quantities.
- Line-item totals reflect unit price multiplied by quantity.
- Subtotals, taxes and order totals recalculate correctly.
- Quantity changes persist throughout checkout.

This is an illustrative enhancement proposal derived
from exploratory findings.

It is not an existing Sauce Demo requirement or a
submitted development ticket.
