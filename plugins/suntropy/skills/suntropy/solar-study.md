# Solar studies

## Creating a study from a customer's data

`POST /v2/solar-form/estimates` calculates a complete study on Suntropy's side: hourly consumption, the best kit of the account's inventory, production, savings, and the price with the account's own margin. It uses the kits, prices and margins configured in the account's SolarForm calculator, so the account needs active kits.

1. **Ask only for what is missing**: the address, the consumption or the spending **per month**, and the type of consumer.
2. **Coordinates**: `GET /v2/reference/geocode` with `address` and `country` (`es`, `pt`, `it`…). If the match is not the address the user gave, ask.
3. **Check that there are kits**: `GET /v2/inventory/kits` with `active: "true"` and a small `limit`. Without kits, see [inventory.md](./inventory.md).
4. **Show the user the input and what saving does, then save** with `call_api_write`, query `{ "save": "true" }`:

```json
{
  "center": { "lat": 37.3891, "lng": -5.9845 },
  "market": "es",
  "locationMode": "locationOnly",
  "consumptionMode": "consumptionPatterns",
  "selectedConsumptionPattern": "Domestic",
  "consumptionQuantityIntroductionMode": "monthlyConsumption",
  "consumptionQuantity": 350,
  "clientDetails": { "identifier": "Ana", "surname": "García" }
}
```

- `selectedConsumptionPattern`: `Balance`, `Nightly`, `Morning`, `Afternoon`, `Domestic` or `Commercial`.
- `consumptionQuantityIntroductionMode`: `monthlyConsumption` (kWh per month) or `monthlySpending` (money per month). Divide an annual consumption by 12.
- `kitCategory: { "idKitCategory": 12 }` limits the choice to one category (`GET /v2/inventory/kit-categories`).

**What saving does:** it creates the study **and a lead**, can start the account's automations and, if configured, emails the account's own team. Adding `email` to the query also sends the results to that address: include it only when the user asks for the customer to be emailed.

The response is large, so it arrives as a link; the preview carries `solarStudyMetadataId`, the **numeric** id. `GET /v2/study-metadata/{id}` with it returns the main figures and `solarStudyId`, the id for everything else (see § Reading a study).

With `"save": "false"` nothing is stored and nobody is notified, but the figures are only in the downloaded file (`solarKit.panelNumber`, `results.totalProduction`, `pricing.finalPrice`).

**A specific kit:** `POST /v2/solar-form/estimates/simple` takes `solarKitId` in the query. It locates the installation at the centre of a subregion: `region` and `subRegion` are the `name` values of `GET /v2/reference/regions` (`country` is required), not the labels. It also takes `roofType` (`flat`, `inclined`, `veryInclined`), and `save` works the same way.

**Errors:** `NO_STUDY_STATE` (the account has no study state to save it in), `LEAD_NOT_SAVED` (it was not saved), `REGION_NOT_FOUND` / `SUBREGION_NOT_FOUND` (check the `name`).

### Studies with the user's own curves

`POST /v2/studies/solar/simple` stores a study document as it is sent and fills in defaults. **It does not calculate** production, consumption or results, so a study created with only a name and a customer has empty result pages. It suits an integration that already has those data, or a draft to finish in the app. It needs `idSolarStudyState`, from `GET /v2/study-states`.

## Finding a study

- `GET /v2/studies/solar`: newest first, with `name`, `clientName`, `state`, `from`, `to` and `limit`.
- `POST /v2/studies/solar/search` (`call_api_query`): more filters in the body, such as `email`, `cups`, `phoneNumber`, `clientTaxId`, or `peakPower: { "value": 10, "operator": "greater" }`. `limit` and `offset` go in the query. The answer is `[studies, matches, total]`.

**A study has two ids.** `solarStudyId` (24 hexadecimal characters) is the one in `/v2/studies/solar/{id}` and in the PDF. `idSolarStudyMetadata` (a number, called `solarStudyMetadataId` in estimates) is the one in `/v2/study-metadata/{id}`.

## Reading a study

From lightest to heaviest:

1. **The list or search row** already has `peakPower`, `panelNumber`, `anualProduction`, `anualConsumption`, `totalCost`, `sellingPrice`, `atrTariff` and `currentState`. `GET /v2/studies/solar/{id}/metadata` gives them for one study.
2. **Specific figures**: `POST /v2/studies/solar/{id}/projection` (`call_api_query`), query `{ "mergeProjectionWithSolarStudy": "false" }`, body with the formulas:

```json
[
  { "label": "annualSaving", "property": "&{SAVING_SELLING_EXCESSES}" },
  { "label": "annualSavingWithBattery", "property": "&{SAVING_SELLING_EXCESSES_BATTERIES}" },
  { "label": "consumption", "property": "&{TOTAL_CONSUMPTION}" }
]
```

   - `SAVING_SELLING_EXCESSES` is the yearly saving in euros, payment for surplus energy included. In a study with a battery, the figure to give is `SAVING_SELLING_EXCESSES_BATTERIES`; without one it is `"-"`.
   - `ANNUAL_ECONOMIC_SAVING` does not work here: it only exists in PDF templates, and this operation answers `"-"`. `ANNUAL_ECONOMIC_SAVING_PERCENTAGE` does work, but it leaves surplus energy out, so it does not match the euros above.

   Find other formulas with `GET /v2/templates/catalog/formulas`, `kind: "function"` and `search` (labels are in Spanish: `ahorro`, `producción`, `amortización`). Only `&{…}` formulas are returned here; `${…}` parameters are left out. Numbers come as Spanish text: `"4.250,15"` is 4,250.15. The catalogue is the one of the templates and many of its formulas are not available here: `"-"` means there is no value, not zero.
3. **The battery**: `GET /v2/studies/solar/{id}/batteries`.
4. **The whole document**: `GET /v2/studies/solar/{id}`, always as a download link.

Before presenting a study, look at the figures together: production far above consumption, savings above 100 % or a missing price deserve a comment.

## Adding a battery

The battery goes **inside the solar study**, not in a separate battery study.

1. Compare, without saving anything: `POST /v2/calculations/battery-optimization`

```json
{ "solarStudyId": "<solarStudyId>", "criterion": "annualSavings", "mode": "inventory" }
```

   `mode: "inventory"` ranks the account's batteries; `mode: "capacity"` finds the right capacity and suggests devices. Other criteria: `payback`, `selfConsumptionPercentage`, `selfConsumptionDays`, `excessTotal`. It takes a few seconds per battery.
2. Save the chosen one: `PUT /v2/studies/solar/{id}/batteries`

```json
{ "batteryId": 123, "cost": 4200, "strategy": "selfConsumption" }
```

   - `batteryId` is an inventory battery; one from the catalogue has to be imported first.
   - A modular battery also needs `capacityKwh` or `modules`.
   - `cost` is the total in euros; without it there is no payback.
   - Strategies: `selfConsumption`, `timeOfUse`, `solarTimeOfUse`, `peakShaving`. `optimal` is a theoretical ceiling, not a real operating mode.
3. Answer with `annualSavings`, `kpis.baseline` against `kpis.withBattery`, and every message in `warnings`.

Sending only `{ "strategy": "timeOfUse" }` changes the strategy of the current battery. `DELETE` on the same path (`call_api_delete`) switches the battery off and keeps its configuration.

`KIT_HAS_BATTERY`: the kit already includes a battery, and that is the one of the study. `MISSING_CONSUMPTION` or `MISSING_PRODUCTION`: the study is not calculated yet.

## Changing a study

- A comment: `POST /v2/studies/solar/{id}/comments` with `content`.
- The state: [projects-and-customers.md](./projects-and-customers.md) § Study states.
- Consumption, surfaces or prices: `PUT /v2/studies/solar/{id}` replaces the **whole** document and does not recalculate it, so it does not suit a conversation. Create a new estimate, or point the user to the Suntropy editor.

A study created through the API opens locked in the Suntropy editor: unlocking it there costs one study credit, once. Reading it and generating its PDF work without unlocking. The API has no operation to delete a solar study.
