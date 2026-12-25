# EurostatDensityWitness

`EurostatDensityWitness` compares a caller's claimed population-density value with the filtered Eurostat observation for a specified geography and year.

It queries the fixed Eurostat dataset `DEMO_R_D3DENS` (Population density by NUTS 3 region) through Eurostat's Statistics API. The contract extracts the single filtered observation and its quality flag, then performs the decimal comparison in contract code.

## Deployment

- Contract: `EurostatDensityWitness`
- Address: [`0xD3fC2Bf12286B28df70B342157029d98C106AB97`](https://explorer-studio.genlayer.com/address/0xD3fC2Bf12286B28df70B342157029d98C106AB97)
- Deployment receipt: [`0xc9fe032bc5009ad0744dfafca46e72cbfa3265ec7cb06e63f017933ef8d0fa40`](https://explorer-studio.genlayer.com/tx/0xc9fe032bc5009ad0744dfafca46e72cbfa3265ec7cb06e63f017933ef8d0fa40) — Explorer status `FINALIZED`, consensus `Accepted`
- Source file: [`contracts/eurostat_density_witness.py`](contracts/eurostat_density_witness.py)

## How it works

1. A caller submits a Eurostat geography code, a four-digit year, and a claimed decimal value.
2. The contract constructs a filtered request to the Eurostat API for dataset `DEMO_R_D3DENS`.
3. GenLayer's non-deterministic execution extracts the returned dataset, geography, year, value, unit, and any visible quality flag. The extraction is checked using the equivalence principle.
4. Contract code compares the normalized decimal values exactly, up to six decimal places, and stores the report and history.

The contract does not accept a caller-supplied URL; it queries only the fixed Eurostat API endpoint and dataset.

## Result statuses

- `MATCHES_EUROSTAT` — the claimed value equals the filtered Eurostat value.
- `DIFFERS_FROM_EUROSTAT` — the returned Eurostat value differs from the claim.
- `NO_DATA` — the source explicitly indicates no observation for the query.
- `INSUFFICIENT_EVIDENCE` — the dataset, geography, year, unit, or single observation could not be confirmed.
- `SOURCE_UNAVAILABLE` — the API could not be retrieved or its response could not be extracted.

## Contract interface

Write method:

```text
witness_density(geo_code, year, claimed_value)
```

View methods:

```text
get_state()
get_last_report()
get_history_entry(index)
```

Example query used in testing:

```text
geo_code      = DE
year          = 2023
claimed_value = 235.8
```

[Filtered Eurostat API response](https://ec.europa.eu/eurostat/api/dissemination/statistics/1.0/data/DEMO_R_D3DENS?lang=EN&geo=DE&time=2023&format=JSON) reports `235.8` persons per square kilometre. Eurostat marks this observation as a break in time series; the contract includes that flag in its report rather than hiding it.

## Recorded tests

- Claim `235.8` for `DE`, 2023 → `MATCHES_EUROSTAT`: [Explorer receipt](https://explorer-studio.genlayer.com/tx/0x75be3b4bc2435e73410d2f9a9e2037cc130bd6f95c9e45c1c95ab1a2e4fa8972)
- Claim `999.9` for `DE`, 2023 → `DIFFERS_FROM_EUROSTAT`: [Explorer receipt](https://explorer-studio.genlayer.com/tx/0x42d9ce4525e809f10fe9c1ab3d23d84e884c207bc124b4a9a6ff63cb89b1bde5)

Both receipts show `FINALIZED`, consensus `Accepted`, and execution `SUCCESS`. See [`VERIFICATION.md`](VERIFICATION.md) for the extracted evidence, fees, and limitations.

## Limitations

A result applies only to the single `DEMO_R_D3DENS` observation returned for the submitted geography and year. It does not verify other population datasets, explain differences between sources, or resolve quality flags. In particular, a `BREAK_IN_TIME_SERIES` flag should be considered before interpreting the value. Two example calls do not establish broad accuracy or reliability.

## License

This project is licensed under the MIT License. See [`LICENSE`](LICENSE).
