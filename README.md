# cde-capstone
Capstone project to conclude the CDE bootcamp.

Create catalogs/schemas and load the 9 CSVs into marketing_dev.bronze (strings, no type inference).
Run sql/grants.sql after replacing <SP_APPLICATION_ID> and <YOUR_EMAIL>.

Local:
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # fill in, then: source .env
dbt deps && dbt build --target dev

Service Principal: Settings > Identity and access > Service principals > Add; generate an OAuth secret; give it "Can use" on the SQL warehouse.
GitHub repository secrets: DATABRICKS_HOST, DATABRICKS_HTTP_PATH, DATABRICKS_CI_TOKEN (CI), DATABRICKS_CLIENT_ID, DATABRICKS_CLIENT_SECRET (production Service Principal).
Branch protection on main: require a pull request and the dbt-ci status check.
