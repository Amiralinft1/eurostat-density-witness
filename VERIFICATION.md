# Verification Record

This record summarizes the deployed `EurostatDensityWitness` contract and two observed calls. It is not an independent audit of Eurostat data or the GenLayer protocol.

## Contract deployment

- Contract: `EurostatDensityWitness`
- Contract address: [`0xD3fC2Bf12286B28df70B342157029d98C106AB97`](https://explorer-studio.genlayer.com/address/0xD3fC2Bf12286B28df70B342157029d98C106AB97)
- Deployment transaction: [`0xc9fe032bc5009ad0744dfafca46e72cbfa3265ec7cb06e63f017933ef8d0fa40`](https://explorer-studio.genlayer.com/tx/0xc9fe032bc5009ad0744dfafca46e72cbfa3265ec7cb06e63f017933ef8d0fa40)
- Explorer status: `FINALIZED`; consensus: `Accepted`
- Source file: [`contracts/eurostat_density_witness.py`](contracts/eurostat_density_witness.py)

## Data source

The contract queries Eurostat's Statistics API for dataset `DEMO_R_D3DENS` (Population density by NUTS 3 region), filtered to one geography code and year. The source returns population density in persons per square kilometre and may include an observation quality flag.

Example filtered response used in testing: [Germany (`DE`), 2023](https://ec.europa.eu/eurostat/api/dissemination/statistics/1.0/data/DEMO_R_D3DENS?lang=EN&geo=DE&time=2023&format=JSON). It reports `235.8` persons per square kilometre and marks the observation as a break in time series.

## Test 1 — exact value match

- Query: geography `DE`, year `2023`, claimed value `235.8`
- Transaction: [`0x75be3b4bc2435e73410d2f9a9e2037cc130bd6f95c9e45c1c95ab1a2e4fa8972`](https://explorer-studio.genlayer.com/tx/0x75be3b4bc2435e73410d2f9a9e2037cc130bd6f95c9e45c1c95ab1a2e4fa8972)
- Explorer status: `FINALIZED`; consensus: `Accepted`; execution: `SUCCESS`
- Result: `MATCHES_EUROSTAT`
- Returned source value: `235.8`; unit: `PERSONS_PER_SQUARE_KILOMETRE`
- Quality flag: `BREAK_IN_TIME_SERIES`
- Explorer fee: `0.000095 GEN` paid; `0.000015 GEN` refunded

## Test 2 — differing claim

- Query: geography `DE`, year `2023`, claimed value `999.9`
- Transaction: [`0x42d9ce4525e809f10fe9c1ab3d23d84e884c207bc124b4a9a6ff63cb89b1bde5`](https://explorer-studio.genlayer.com/tx/0x42d9ce4525e809f10fe9c1ab3d23d84e884c207bc124b4a9a6ff63cb89b1bde5)
- Explorer status: `FINALIZED`; consensus: `Accepted`; execution: `SUCCESS`
- Result: `DIFFERS_FROM_EUROSTAT`
- Returned source value: `235.8`; claimed value: `999.9`
- Quality flag: `BREAK_IN_TIME_SERIES`
- Explorer fee: `0.000095 GEN` paid; `0.000015 GEN` refunded

## Interpretation limits

The result compares only the submitted value with the single Eurostat `DEMO_R_D3DENS` observation returned for the requested geography and year. It does not verify other population datasets, explain why values differ, or resolve a break in time series. Users should inspect the source response and its quality flag before interpreting a value. Two example calls do not establish broad accuracy or reliability.
