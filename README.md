Automated Stock Monitoring System Setup Guide
1. Create the Virtual Machine (Proxmox)
Platform: Proxmox (community license)
Guest OS: Ubuntu Server 22.04.5 LTS with openssh-server
Specs:- 32GB storage- 6GB RAM- 1 socket / 2 cores- Paravirtualized network adapter
2. Install Prerequisites
sudo apt update
sudo apt install python3 python3-pip -y
pip3 install yfinance pandas matplotlib requests
3. Create check_highs.py Script
import yfinance as yf
import requests
from influxdb import InfluxDBClient
TICKERS = ["VOO", "VTI", "QQQ", "SPY", "VXUS", "QQQM"]
WEBHOOK_URL = "https://discordapp.com/api/webhooks/..."
client = InfluxDBClient(host='localhost', port=8086)
client.switch_database('stocks')
def send_alert(message):
    if WEBHOOK_URL:
        try:
            requests.post(WEBHOOK_URL, json={"content": message})
        except Exception as e:
            print(f"Discord error: {e}")
    print(message)
def write_price(symbol, price):
    json_body = [{
        "measurement": "prices",
        "tags": {"symbol": symbol},
        "fields": {"price": float(price)}
    }]
    try:
        client.write_points(json_body)
    except Exception as e:
        print(f"InfluxDB write error: {e}")
def check_symbol(symbol):
    print(f"Checking {symbol}...")
    data = yf.Ticker(symbol).history(period="1d")
    if not data.empty:
Automated Stock Monitoring System Setup Guide
        price = data["Close"].iloc[-1]
        write_price(symbol, price)
        if price == data["Close"].max():
            send_alert(f"{symbol} hit a new high: ${price:.2f}")
for t in TICKERS:
    check_symbol(t)
4. Install & Configure InfluxDB
sudo apt install influxdb
sudo systemctl enable influxdb
sudo apt install influxdb-client
5. Install Grafana Repository
sudo apt install -y apt-transport-https software-properties-common wget
wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add 
echo "deb https://packages.grafana.com/oss/deb stable main" | sudo tee
/etc/apt/sources.list.d/grafana.list
6. Install & Start Grafana
sudo apt update
sudo apt install grafana
sudo systemctl enable grafana-server
sudo systemctl start grafana-server
7. Backfill Data Script
import yfinance as yf
from influxdb import InfluxDBClient
TICKERS = ["VOO", "VTI", "QQQ", "SPY", "VXUS", "QQQM"]
client = InfluxDBClient(host='localhost', port=8086)
client.switch_database('stocks')
def backfill(symbol):
    print(f"Backfilling {symbol}...")
    data = yf.Ticker(symbol).history(period="1y")
    for index, row in data.iterrows():
        price = float(row["Close"])
        timestamp = index.to_pydatetime()
        json_body = [{
            "measurement": "prices",
            "tags": {"symbol": symbol},
            "time": timestamp,
            "fields": {"price": price}
        }]
        client.write_points(json_body)
Automated Stock Monitoring System Setup Guide
for t in TICKERS:
    backfill(t)
print("Backfill complete.")
8. Configure Grafana Data Source
1. Open Grafana at http://IPADDRESS:3000
2. Go to Connections -> Add new connection -> InfluxDB
3. Use:
   - URL: http://IPADDRESS:8086
   - Database: stocks
4. Save & test.
9. Create Grafana Dashboard
SELECT "price" FROM "prices" WHERE "symbol"='QQQM'
10. Create Discord Webhook
1. Create a new Discord server (e.g., Stock Alerts)
2. Go to #general -> Settings -> Integrations -> Webhooks -> New Webhook
3. Copy the webhook URL
4. Paste it into check_highs.py under WEBHOOK_URL
11. Integrate with Home Assistant
influxdb:
  host: IPADDRESS
  port: 8086
  database: stocks
sensor:
  - platform: influxdb
    host: IPADDRESS
    port: 8086
    database: stocks
    queries:
      - name: QQQM Price
        unit_of_measurement: USD
        value_template: "{{ value | float }}"
        group_function: last
        measurement: prices
        field: price
        where: "symbol = 'QQQM'"
type: custom:apexcharts-card
graph_span: 7d
span:
  start: day
Automated Stock Monitoring System Setup Guide
series:
  - entity: sensor.qqqm_price
    name: QQQM Price
    type: line
    stroke_width: 2
    color: "#4CAF50"
apex_config:
  yaxis:
    - decimalsInFloat: 2
  chart:
    toolbar:
      show: false
12. Automating the Script with Cron
# Make script executable
chmod +x /home/ubuntu/check_highs.py
# Find Python path
which python3  # /usr/bin/python3
# Edit crontab
crontab -e
# Add this line to run every 5 minutes
*/5 * * * * /usr/bin/python3 /home/ubuntu/check_highs.py >> /home/ubuntu/check.log 2>&1
# Confirm cron is running
systemctl status cron
13. Configure a Two-Year Retention Policy in InfluxDB
influx
USE stocks
CREATE RETENTION POLICY "two_years" ON "stocks" DURATION 104w REPLICATION 1 DEFAULT
SHOW RETENTION POLICIES ON stocks
