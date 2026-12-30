# Python Practice: Rooms & Students Analytics


## Dependencies
- Python 3.9+
- PostgreSQL
- `psycopg2-binary`

Install dependencies:
```bash
pip install psycopg2-binary
```

## Preparation:
1. Create a PostgreSQL database.
2. Set environment variables for the DB:

    **Windows (PowerShell):**
    ```powershell
    $env:DB_HOST="localhost"
    $env:DB_PORT="5432"
    $env:DB_NAME="pagila"
    $env:DB_USER="postgres"
    $env:DB_PASSWORD="your_password"
    ```    
    **Linux / macOS:**
    ```bash
    export DB_HOST=localhost
    export DB_PORT=5432
    export DB_NAME=pagila
    export DB_USER=postgres
    export DB_PASSWORD=your_password
    ```
## Launch
```bash
python task.py --rooms rooms.json --students students.json --format json
```

- **Formats:** `json`, `xml`
- **Result:** `results.json`, `results.xml`