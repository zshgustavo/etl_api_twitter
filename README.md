# etl_api_twitter

Python extract that queries the Twitter API v2 recent-search endpoint for tweets about `data science` in the last 24 hours and prints each page of JSON.

The script is `src/get_data_from_twitter.py`. It already reads the bearer token from the `BEARER_TOKEN` environment variable and follows `next_token` pagination until the API stops returning a next page.

The `airflow_pipeline/` directory holds a local Apache Airflow home (configuration and runtime files) that was used while experimenting with DAGs around this extract.

## Requirements

- Python 3
- `requests`
- A Twitter API v2 bearer token with access to recent search

```bash
pip install -r requirements.txt
```

If you do not yet have a requirements file in your checkout, `requests` is the only extra package used by the extract script:

```bash
pip install requests
```

## How to run

```bash
export BEARER_TOKEN="your-twitter-bearer-token"
python src/get_data_from_twitter.py
```

The script writes pretty-printed JSON to standard output. Redirect it if you want to save a snapshot:

```bash
python src/get_data_from_twitter.py > tweets.json
```

## Notes

- Change the `query`, `start_time`, or `end_time` values in the script if you need a different search window or topic.
- A local `venv/` directory may already be present in the repository history; create a fresh virtualenv if you want an isolated environment.
- Airflow runtime artifacts (logs, PID files, local metadata database) are listed in `.gitignore` so they are not added in future commits. Existing tracked files are left untouched.
