# Labor Module

This tracks farm workers and the time spent on different projects, handling the related HTTP/JSON requests for the Farm's API.

## the Endpoints

All routes communicate using HTTP and JSON. `GET` routes read data without changing it, `POST` routes create, update, or delete records, and `:id` is a placeholder for a specific worker or hours entry ID (for example, `/worker/3`).

### Hours
- `GET /hours` — List all logged hour entries.
- `GET /hours/:id` — Get a specific hours entry by ID.
- `POST /hours/new` — Log a new hours entry.
- `POST /hours/:id/update` — Update an existing hours entry.
- `POST /hours/:id/delete` — Delete an hours entry.

### Workers
- `GET /workers` — List all workers.
- `GET /worker/:id` — Get details for one worker.
- `GET /worker/:id/hours` — List all logged hours for a specific worker.
- `POST /worker/new` — Add a new worker.
- `POST /worker/:id/update` — Update an existing worker's details.
- `POST /worker/:id/delete` — Remove a worker record.

## Related Documentation

- [farmapi Overview](../README.md)
- [Harvest Module](../harvest/README.md)
- [Sales Module](../sales/README.md)
- [Util Module](../util/README.md)
