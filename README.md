# SEC Form ADV Private Equity Investment Advisers 2026

Open source MIT Python CLI and 50 row zero PII CSV sample from the live SpecStream `form-adv-private-funds` catalog, covering **4,618 verified records** in the full dataset.

* **Full downloadable CSV dataset (4,618 rows, $15 to $99 instant CSV export or $49/month Monthly Pro Pass for 5,000 rows/month):** [https://specstream.ai/data/investment-advisers/private-funds/private-equity-funds](https://specstream.ai/data/investment-advisers/private-funds/private-equity-funds)
* **Browse all form adv private funds datasets:** [https://specstream.ai/data/investment-advisers](https://specstream.ai/data/investment-advisers)
* **Live API and MCP server ($2 free credit, no card required):** [https://specstream.ai/app](https://specstream.ai/app)

## Usage

```bash
python3 cli.py --limit 10
python3 cli.py --search cloud --json
SPECSTREAM_API_KEY=your_key python3 cli.py --live-query "SEC Form ADV Private Equity Investment Advisers 2026" --limit 5
```

## Schema

| Column | Description |
| --- | --- |
| `Adviser` | Verified field from the live SpecStream form adv private funds dataset |
| `Legal name` | Verified field from the live SpecStream form adv private funds dataset |
| `CRD number` | Verified field from the live SpecStream form adv private funds dataset |
| `SEC number` | Verified field from the live SpecStream form adv private funds dataset |
| `Registration` | Verified field from the live SpecStream form adv private funds dataset |
| `SEC status` | Verified field from the live SpecStream form adv private funds dataset |
| `SEC status effective` | Verified field from the live SpecStream form adv private funds dataset |
| `Latest Form ADV filing` | Verified field from the live SpecStream form adv private funds dataset |
| `Legal form` | Verified field from the live SpecStream form adv private funds dataset |
| `Street` | Verified field from the live SpecStream form adv private funds dataset |
| `City` | Verified field from the live SpecStream form adv private funds dataset |
| `State` | Verified field from the live SpecStream form adv private funds dataset |
| `ZIP` | Verified field from the live SpecStream form adv private funds dataset |
| `Country` | Verified field from the live SpecStream form adv private funds dataset |
| `Website` | Verified field from the live SpecStream form adv private funds dataset |
| `Regulatory AUM` | Verified field from the live SpecStream form adv private funds dataset |
| `Discretionary AUM` | Verified field from the live SpecStream form adv private funds dataset |
| `Non-discretionary AUM` | Verified field from the live SpecStream form adv private funds dataset |
| `Accounts` | Verified field from the live SpecStream form adv private funds dataset |
| `Employees` | Verified field from the live SpecStream form adv private funds dataset |
| `Advisory employees` | Verified field from the live SpecStream form adv private funds dataset |
| `Client types` | Verified field from the live SpecStream form adv private funds dataset |
| `Fees` | Verified field from the live SpecStream form adv private funds dataset |
| `Private funds` | Verified field from the live SpecStream form adv private funds dataset |
| `Private fund types` | Verified field from the live SpecStream form adv private funds dataset |
| `Private fund gross assets` | Verified field from the live SpecStream form adv private funds dataset |
| `Other offices` | Verified field from the live SpecStream form adv private funds dataset |
| `Relying advisers` | Verified field from the live SpecStream form adv private funds dataset |
| `Item 11 disclosures` | Verified field from the live SpecStream form adv private funds dataset |
| `Source` | Verified field from the live SpecStream form adv private funds dataset |

## License

MIT License. Sample data released under CC BY 4.0 by SpecStream (`https://specstream.ai`).
