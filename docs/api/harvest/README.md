# Harvest Module

Manages crop records, wash-station harvest weights, post-harvest processing, and harvest bins.

## Harvest Categories

Harvested produce is weighed and sorted into four categories:

- **To Market:** High-quality produce sold at the student-led organic farm stand.
- **To Student Services:** Visually imperfect items in fair condition donated for free student distribution.
- **Value Added:** Severely bruised but edible produce transformed into items such as apple butter.
- **Cull:** Produce unfit for human consumption sent to compost.

## Endpoints

### Crops
- `GET /crops` — List all crops.
- `GET /crop/:id` — Get details for one crop.
- `GET /crop/:id/harvests` — List harvests for a specific crop.
- `GET /crop/:id/processing` — List processing records for a specific crop.
- `POST /crop/new` — Create a new crop record.
- `POST /crop/:id/update` — Update an existing crop.
- `POST /crop/:id/delete` — Delete a crop record.

### Harvests
- `GET /harvests` — List all harvest records.
- `GET /harvest/:id` — Get details for one harvest record.
- `GET /harvest/:id/processing` — List processing records for a specific harvest.
- `POST /harvest/new` — Log a new harvest.
- `POST /harvest/:id/update` — Update an existing harvest record.
- `POST /harvest/:id/delete` — Delete a harvest record.

### Processing
- `GET /processing` — List all processing records.
- `GET /process/:id` — Get details for one processing record.
- `POST /process/new` — Create a new processing record.
- `POST /process/:id/update` — Update an existing processing record.
- `POST /process/:id/delete` — Delete a processing record.

### Bins
- `GET /bin/:bin/harvest` — Get harvest data associated with a specific bin.

## Related Documentation

- [API Overview](../README.md)
- [Labor Module](../labor/README.md)
- [Sales Module](../sales/README.md)
- [Util Module](../util/README.md)
