# Bus Tracking Pipeline (Olho Vivo)

Data pipeline that collects live bus positions in São Paulo, Brazil, stores the raw JSON in Azure SQL and turns it into a clean, queryable table with dbt.

**Status: in progress.** Ingestion and the first dbt model work. Analytics models and scheduling are not built yet (see [Roadmap](#roadmap)).

## How it works

```mermaid
flowchart LR
    A[Olho Vivo API<br/>SPTrans] -->|raw.py| B[(bronze<br/>RAW_BUS_POSITIONS)]
    B -->|dbt| C[(silver<br/>STG_BUS_POSITIONS)]
    C -.->|planned| D[(gold)]
```

1. `raw.py` signs in to the [Olho Vivo API](https://www.sptrans.com.br/desenvolvedores/), requests the position of every active bus and saves the full response as one row in the bronze table.
2. The dbt model `STG_BUS_POSITIONS` opens the nested JSON (lines, then vehicles) with two `CROSS APPLY OPENJSON` steps.
3. The result has one row per vehicle per collection.

## Output columns

| Column | Meaning |
|---|---|
| `ID`, `CREATED_DATE`, `API_TIMESTAMP` | Collection the row came from |
| `LINHA_LETREIRO`, `COD_LINHA`, `SENTIDO` | Bus line sign, line code and direction |
| `DESTINO_I`, `DESTINO_II` | Line terminals |
| `PREFIXO` | Vehicle number |
| `ACESSIVEL` | Whether the vehicle is accessible |
| `DATA_POSICAO` | Time of the position |
| `LATITUDE`, `LONGITUDE` | Vehicle location |

## Design decisions

- **Raw data stays untouched.** The bronze layer keeps the API response as received, so the models can be changed and rebuilt without collecting the data again.
- **Structure is applied in dbt, not in Python.** The collector stays small, and the parsing rules live in versioned SQL.
- **Batch, not streaming.** The API returns a snapshot when asked and does not push events, so periodic collection fits the source.

## Run it

You need Python 3, the [ODBC Driver 18 for SQL Server](https://learn.microsoft.com/sql/connect/odbc/download-odbc-driver-for-sql-server), an Azure SQL database and an Olho Vivo API token.

**1. Install the dependencies**

```bash
python -m venv .venv
.venv\Scripts\activate        # Windows
# source .venv/bin/activate   # Linux or macOS
pip install -r requirements.txt
```

**2. Create a `.env` file in the project root** (it is ignored by Git)

```
OLHOVIVO_TOKEN=your-token
AZURE_SERVER=your-server.database.windows.net
AZURE_DATABASE=your-database
AZURE_USER=your-user
AZURE_PASSWORD=your-password
```

**3. Create the schemas and the bronze table**

```sql
CREATE SCHEMA bronze;
GO
CREATE SCHEMA silver;
GO
CREATE TABLE bronze.RAW_BUS_POSITIONS (
    ID            INT IDENTITY(1,1) PRIMARY KEY,
    CREATED_DATE  DATETIME2     NOT NULL DEFAULT SYSUTCDATETIME(),
    API_TIMESTAMP NVARCHAR(20)  NULL,
    [JSON]        NVARCHAR(MAX) NOT NULL
);
```

**4. Check the connections, then collect**

```bash
python test_ingestion.py   # signs in to the API and prints a sample
python test_azure.py       # connects to the database and lists the schemas
python raw.py              # collects once and saves to bronze
```

**5. Build the silver model**

Add a `bus_tracking` profile to `~/.dbt/profiles.yml`:

```yaml
bus_tracking:
  target: dev
  outputs:
    dev:
      type: sqlserver
      driver: "ODBC Driver 18 for SQL Server"
      server: "{{ env_var('AZURE_SERVER') }}"
      port: 1433
      database: "{{ env_var('AZURE_DATABASE') }}"
      schema: silver
      user: "{{ env_var('AZURE_USER') }}"
      password: "{{ env_var('AZURE_PASSWORD') }}"
      encrypt: true
      trust_cert: false
```

dbt does not read `.env` by itself, so load those variables in your terminal first. Then run:

```bash
cd bus_tracking
dbt debug
dbt run
```

## Roadmap

- [x] Collect from the API and save to Azure SQL
- [x] Silver model with one row per vehicle per collection
- [ ] dbt tests for duplicates, coordinates and timestamps
- [ ] Gold model with the latest position of each vehicle
- [ ] Airflow DAG to run the collection and dbt on a schedule (`docker-compose.yaml` already starts a local Airflow, with no project DAG yet)

## Stack

Python, Azure SQL, dbt (`dbt-sqlserver`), Docker Compose

## Author

Gustavo Balbi Queiroz · [LinkedIn](https://www.linkedin.com/in/gustavo-balbi) · [Portfolio](https://gustavobalbi.vercel.app)
