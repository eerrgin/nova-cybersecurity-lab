# Import format

JSON input must be an array of event objects. CSV input must contain a header row.

Supported fields:
- `timestamp`: ISO date/time (optional)
- `type` or `event_type`
- `source_ip`, `src_ip`, or `ip`
- `destination`, `dest`, or `host`
- `message` or `description`
- `port` (optional)

Unknown fields are ignored. Malformed JSON and non-array JSON roots are rejected. CSV parsing in this initial version is intentionally simple and does not support embedded commas/newlines in quoted fields.