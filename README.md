# sitemap_checker_and_submit

One-off Python script from 2025 that reads a sitemap index, asks the Google Search Console API for the state of each child sitemap, resubmits those with errors or still pending, and writes a CSV report.

Page: https://sitemap-checker.azcode.tech

## Input and output

Input: four constants at the top of `sitemap_checker.py`.

- `SERVICE_ACCOUNT_FILE`: path to a Google service account JSON key
- `SITE_URL`: the Search Console property, for example `sc-domain:example.com`
- `SITEMAP_INDEX_URL`: URL of the sitemap index (XML)
- `CSV_OUTPUT`: report path, default `sitemap_report.csv`

Output: one CSV row per child sitemap, and a log of each check on the console.

## Stack and requirements

- Python 3 (checked with 3.9)
- `requests`, `google-api-python-client`, `google-auth`
- Google Search Console API, scope `https://www.googleapis.com/auth/webmasters`
- A service account added as a user of the Search Console property

## Run

```bash
pip install -r requirements.txt
# set the four constants in sitemap_checker.py, then
python sitemap_checker.py
```

## Result

Columns of the report, with one example row:

```
sitemap_url,last_submitted,last_downloaded,errors,warnings,is_pending,discovered_urls,ping_attempted,ping_status,sitemap_status
https://example.com/sitemap/pages-1.xml,2025-03-28T11:30:22.524Z,2025-03-28T11:30:24.009Z,0,0,False,19,No,Not needed,OK
```

`discovered_urls` is the number of web URLs submitted in the sitemap, as Search Console reports it. `sitemap_status` is `OK`, `Submitted`, `Submission error` or `API error`.

## Limits

- No command-line arguments: the key path, the property and the sitemap index are hard-coded and still hold the values of the original run. Change them before running.
- The script reads one level of sitemap index. It does not open the child sitemaps or check their URLs.
- Search Console API quotas apply to the service account's project.

## Licence

MIT, see `LICENSE`.
