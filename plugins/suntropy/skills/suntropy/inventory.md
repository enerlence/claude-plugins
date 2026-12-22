# Inventory

Panels, inverters, batteries and kits belong to the account. The **catalogue** is Suntropy's library of manufacturers' devices with their datasheets: importing from it is better than typing a device by hand.

## Looking at the inventory

`GET /v2/inventory/panels`, `/inverters`, `/batteries` and `/kits` take `name`, `active: "true"`, `limit` (up to 100) and `offset`. `POST /v2/inventory/{resource}/search` (`call_api_query`) accepts more fields in the body.

Ids by type: `solarPanelId`, `idInverter`, `batteryId`, `idSolarKit`.

## Adding a device from the catalogue

1. **Search**: `GET /v2/inventory/catalog/panels`, `/inverters` or `/batteries`, with at least one of `brand`, `model`, `minPower`, `maxPower`. Panels in **W**, inverters in **kW**, batteries in **kWh**. `limit` goes up to 50, and `offset` must be a multiple of `limit`.
2. **Choose**: there are many variants of each model. Prefer `availableInCountry: true` and `hasDatasheet: true`, set `country` when the account is not in Spain, and show the candidates if there is doubt. `inInventory: true` means the account already has it, with `inventoryId`.
3. **Import**: `POST /v2/inventory/catalog/{type}/{catalogId}/import`, with no body.
   - `added: false` means it was already there; it is not an error.
   - `validation.verdict: "warning"` imports it anyway: tell the user the `validation.issues`.
4. **Set the cost**: the catalogue has no prices. `PATCH /v2/inventory/panels/{id}` with `{ "costPerUnit": 95 }`. In an imported device only `costPerUnit`, `active` and, for batteries, `price` can change (`CATALOG_ITEM_READ_ONLY`).

`CATALOG_UNAVAILABLE`: the catalogue is not answering. Try later, or ask the user before creating the device by hand.

**By hand**, only if it is not in the catalogue: `POST /v2/inventory/panels` (or `/inverters`, `/batteries`) with `name`, the main figure (`peakPower`, `nominalPower` or `capacity`) and `manufacturerId` from `GET /v2/inventory/manufacturers`. Take the values from the datasheet or from the user; leave out what is unknown.

## Creating a solar kit

A kit joins panels, an inverter and optionally a battery with a price. Studies choose among the active kits. The panel and the inverter of a kit are **separate records** from the inventory ones, with their own ids:

1. Panel: `POST /v2/inventory/catalog/panels/{catalogId}/import-kit` → `idKitSolarPanel`.
2. Inverter: `POST /v2/inventory/catalog/inverters/{catalogId}/import-kit` → `idKitInverter`.
   If they already exist: `GET /v2/inventory/kit-panels` and `/kit-inverters`.
3. Battery, optional: a normal inventory battery (`batteryId`).
4. `POST /v2/inventory/kits`:

```json
{
  "identifier": "Residential 5 kWp",
  "kitSolarPanelId": 101,
  "kitInverterId": 202,
  "panelNumber": 10,
  "inverterNumber": 1,
  "peakPower": 5,
  "phaseNumber": "single_phase",
  "coplanar": true,
  "price": 5200,
  "active": true
}
```

- `peakPower` is the total in **kW**: `panelNumber` × panel W / 1000. Check that it matches.
- `phaseNumber`: `single_phase` or `three_phase`. `coplanar: true` for panels flush with the roof, `false` for a tilted structure.
- With a battery, `batteryId` and `batteriesNumber`.
- `kitCategoryIds` places it in categories (`GET /v2/inventory/kit-categories`).
- Ask the user for the price: it goes straight into the proposals.

## Changing prices

`PATCH /v2/inventory/{resource}/{id}` with only the fields that change. For a change over many items, show a table with the current and the new value, and apply it once the user agrees. `customAssets` in a kit replaces the whole list.

Studies already created keep their price.

## Removing

From reversible to permanent:

1. **Archive a kit**: `POST /v2/inventory/kits/{id}/archive`. It comes back with `PATCH` and `{ "active": true }`.
2. **Deactivate a device**: `PATCH` with `{ "active": false }`.
3. **Delete**: `DELETE /v2/inventory/{resource}/{id}`, or `POST /v2/inventory/{resource}/batch-delete` with `{ "ids": [1, 2] }`, both with `call_api_delete`. The batch is all or nothing. **There is no undo**: show the exact list and confirm it. For the panel or the inverter of a kit, look first at who uses it: `GET /v2/inventory/kit-panels/{id}/kits` or `/kit-inverters/{id}/kits`.
