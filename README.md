# store-wx

Wales extras for the Community map in the care tech evaluation kit. Two sets of files.

## Can speak Welsh, ws-PRE-CODE.json

- `z` for each area, the number of residents aged 3 and over who can speak Welsh, then all usual residents aged 3 and over.
- Council and region files by neighbourhood (ws-wa, ws-wb) carry the Office for National Statistics count for each 2021 Lower layer Super Output Area.
- Whole of Wales and region files by council (ws-na) carry each council as its neighbourhoods added up.

Counts only. The kit works out each share as the count over the total, added up.

Source: Office for National Statistics, Census 2021, table TS033, Welsh language skills (speaking), from Nomis. Contains public sector information licensed under the Open Government Licence v3.0.

## Primary care clusters, pk-PRE-CODE.json

- `k` cluster names in English, `kc` cluster codes, `kw` names in Welsh, `kz` the cluster each neighbourhood sits in.
- `kl` lines for the plain map and `ks` lines for the street map.
- A name ends in (part) where the cluster also holds neighbourhoods outside the place.

Each 2021 neighbourhood is placed in the one cluster its ground lies in. The publisher built the cluster shapes from whole neighbourhoods, each placed where most of its residents are registered, and says a cluster is not an exact area.

The Welsh names of five clusters are not as published. In the published file the Welsh names of Newport East, Newport West, Torfaen North, Torfaen South and Mid Powys sit against the wrong rows. The first four are the publisher's own Welsh names moved to the right row. Mid Powys is given here as Canolbarth Powys.

Source: Welsh Government, DataMapWales, Primary Care Clusters (primary_care_clusters_2024_hwm), data as at October 2024, downloaded 16 December 2026. Contains public sector information licensed under the Open Government Licence v3.0.
