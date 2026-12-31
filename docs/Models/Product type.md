# Product types

For the best delivery service, each product must be attributed a type. This allows the product to be correctly identified and categorised.

| Code                          | Title                                                                     |
| ----------------------------- | ------------------------------------------------------------------------- |
| `TYPOLOGY_DANGEROUS`          | Dangerous products                                                        |
| `TYPOLOGY_DANGEROUS_LIMITED_QUANTITY` | Dangerous products in limited quantity (LQ)                               |
| `TYPOLOGY_DANGEROUS_EXCEPTED_QUANTITY` | Dangerous products in excepted quantity (EQ)                              |
| `TYPOLOGY_FRAGILE`            | Fragile products                                                          |
| `TYPOLOGY_FRESH`              | Fresh                                                                     |
| `TYPOLOGY_FROZEN`             | Frozen                                                                    |
| `TYPOLOGY_GENERIC`            | General merchandise                                                       |
| `TYPOLOGY_GROCERY`            | Grocery                                                                   |
| `TYPOLOGY_SMALL_HOUSEHOLD`    | Small Household appliances                                                |
| `TYPOLOGY_HOUSEHOLD`          | Household appliances                                                      |
| `TYPOLOGY_LARGE_HOUSEHOLD`    | Large household appliances (American fridge-freezer, cooking range, etc.) |
| `TYPOLOGY_VOLUMINOUS`         | Bulky product                                                             |
| `TYPOLOGY_VOLUMINOUS_FRAGILE` | Bulky and fragile product                                                 |
| `TYPOLOGY_NON_STANDARD`       | Non-standard product                                                      |
| `TYPOLOGY_PALLET_GENERIC`     | General merchandise pallet                                                |
| `TYPOLOGY_HIGHT_VALUE`        | High value products                                                       |
| `TYPOLOGY_LIVING_ANIMALS`     | Living animals                                                            |
| `TYPOLOGY_MEDICAL_PRODUCTS`   | Medical products                                                          |
| `TYPOLOGY_FURNITURE`          | Furniture                                                                 |
| `TYPOLOGY_FRAGILE_FURNITURE`    | Fragile furniture|
| `TYPOLOGY_SMALL_FURNITURE`         | Small furniture                                                             |
| `TYPOLOGY_LARGE_FURNITURE` | Bulky and large furniture                                                 |
| `TYPOLOGY_ASSEMBLED_FURNITURE`       | Furniture delivered assembled                     

_The configuration of type per product is manual, please contact us._

## Dangerous goods

The product type determines the dangerous goods fields sent in `packages.products`, in the POST/quotes and the POST/deliveries.

| Field               | `TYPOLOGY_DANGEROUS` (ADR) | `TYPOLOGY_DANGEROUS_LIMITED_QUANTITY` (LQ) | `TYPOLOGY_DANGEROUS_EXCEPTED_QUANTITY` (EQ) |
| ------------------- | -------------------------- | ------------------------------------------ | ------------------------------------------- |
| `onuCode`           | Expected                   | Not sent                                   | Not sent                                    |
| `adrClassification` | Expected                   | Not sent                                   | Not sent                                    |
| `packagingCode`     | Expected                   | Not sent                                   | Not sent                                    |
| `packagingCount`    | Expected                   | Not sent                                   | Expected                                    |
| `environmentalRisk` | Expected                   | Expected                                   | Expected                                    |
| `technicalName`     | Expected                   | Not sent                                   | Not sent                                    |
| `quantityCode`      | Expected                   | Not sent                                   | Not sent                                    |
| `packagingType`     | Optional                   | Not sent                                   | Not sent                                    |
| `description`       | Optional                   | Not sent                                   | Not sent                                    |
| `volumeWeight`      | Optional                   | Not sent                                   | Not sent                                    |

- These rules are checked when the order is created with the current version of the API. Orders created another way may not follow them: a field marked "Expected" can be missing, and a field marked "Not sent" can be present.
- Text fields are free text: no format or list of values is enforced.
- The dangerous goods fields were added in April 2025. They are sent to all integrations in version 1.1.0 or later. In version 1.0.0, only the product type is sent.
- In the POST/appointments, the product type is sent without the dangerous goods fields.
- The API does not guarantee whether `weight`, `packagingCount` and `volumeWeight` apply to one unit or to the whole product line, nor which field holds the quantity described by `quantityCode`. Please confirm with Woop before using these values in a dangerous goods declaration.
