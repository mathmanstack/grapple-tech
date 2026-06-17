# Data Format

Grapple Tech data should be easy to inspect, share, and process with common tools. CSV is the starting format because it works well with spreadsheets, Python, R, and simple command-line workflows.

## Sample CSV Columns

| Column | Type | Description |
| --- | --- | --- |
| `timestamp` | ISO 8601 datetime | Sample time in UTC or documented local time |
| `round_id` | integer | Current round number or session segment |
| `accel_x` | float | X-axis acceleration, preferably in g |
| `accel_y` | float | Y-axis acceleration, preferably in g |
| `accel_z` | float | Z-axis acceleration, preferably in g |
| `gyro_x` | float | X-axis angular velocity, preferably in degrees per second |
| `gyro_y` | float | Y-axis angular velocity, preferably in degrees per second |
| `gyro_z` | float | Z-axis angular velocity, preferably in degrees per second |
| `heart_rate_bpm` | integer | Heart rate in beats per minute |
| `battery_percent` | integer | Estimated device battery percentage |
| `activity_label` | string | Human or model-assigned activity label |

## Activity Labels

Initial labels:

- `rest`
- `drilling`
- `live_roll`
- `scramble`
- `recovery`

Additional labels may be added later for wrestling shots, guard passing, takedown entries, positional sparring, or coach-defined drills.

## Example Row

```csv
timestamp,round_id,accel_x,accel_y,accel_z,gyro_x,gyro_y,gyro_z,heart_rate_bpm,battery_percent,activity_label
2026-06-17T18:00:00Z,1,0.02,-0.01,1.01,0.4,-0.2,0.1,92,98,rest
```

## Data Quality Notes

- Document sensor placement for each dataset.
- Include sample rate, firmware version, and hardware version when possible.
- Mark missing values consistently.
- Avoid mixing data from different athletes unless anonymized and documented.
- Do not publish private health data without explicit consent.

## Future Formats

Future versions may include JSON metadata files, binary logs for embedded storage, or columnar formats such as Parquet for larger datasets.
