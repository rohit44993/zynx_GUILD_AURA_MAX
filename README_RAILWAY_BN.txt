ZYNX GLORY - Railway Deployment

1) Railway project e ei ZIP-er file-gulo upload/deploy korun.
2) Railway Variables e ADMIN_PASSWORD set korun (strong, unique password din).
3) Build command: pip install --no-cache-dir -r requirements.txt
4) Start command: python -u app.py
5) Healthcheck path: /health

App PORT environment variable nijey read kore ebong 0.0.0.0 host-e bind kore.
Railway deploy logs-e dependency/install/import error thakle seta dekhun.

Note: Free hosting provider-er resource/sleep/restart limit thakte pare; configuration diye
provider outage ba external API failure 100% prevent kora jay na.
