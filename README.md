# Fevio MCP

Connect AI assistants to Fevio company data through the hosted MCP servers. Nothing to install: each Fevio site runs its own server.

| Server | Data | Auth | Tools |
|---|---|---|---|
| `https://www.fevio.co.uk/mcp` | UK companies (Companies House) | API key | 11 |
| `https://www.fevio.ro/mcp` | Romanian companies | API key | 10 |
| `https://www.fevio.co/mcp` | UK, Romania and the other countries `get_countries` lists | API key | 15 |
| `https://www.fevio.co.uk/chatgpt/mcp`, `https://www.fevio.ro/chatgpt/mcp`, `https://www.fevio.co/chatgpt/mcp` | Free company pages only | none | 2 |

## The keyed servers (`/mcp`)

- Transport: Streamable HTTP.
- Auth: your Fevio API key in a header, `Authorization: Bearer hf_...` or `X-API-Key: hf_...`. There is no OAuth and the key cannot go in the URL. Without a key the server answers 401.
- Billing: each tool call costs the same credits as the matching REST endpoint and answers with `cost` and your remaining `credits`. Calls that find nothing are free.
- Get a key in your Fevio account under **Account › API keys**.

### Claude Code

```sh
claude mcp add --transport http fevio-uk https://www.fevio.co.uk/mcp \
  --header "Authorization: Bearer $FEVIO_API_KEY"
```

Use `fevio-ro` / `https://www.fevio.ro/mcp` or `fevio-co` / `https://www.fevio.co/mcp` for the other sites.

### Cursor

`.cursor/mcp.json` (or `~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "fevio-uk": {
      "url": "https://www.fevio.co.uk/mcp",
      "headers": { "Authorization": "Bearer hf_..." }
    }
  }
}
```

### Claude Desktop

The config file of Claude Desktop runs local (stdio) servers. To reach the remote server with your key, bridge it with [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) (needs Node.js). In `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "fevio-uk": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://www.fevio.co.uk/mcp", "--header", "Authorization:Bearer ${FEVIO_API_KEY}"],
      "env": { "FEVIO_API_KEY": "hf_..." }
    }
  }
}
```

Restart Claude Desktop after editing the file.

### claude.ai (web and app connectors)

The keyed servers need the API key in a header and do not offer OAuth. Custom connectors in claude.ai are set up with a URL and optional OAuth details, so use Claude Code, Claude Desktop or Cursor for these servers. (Written in December 2026 and not re-checked against the current connector form: if it now accepts a custom header, use the same `Authorization: Bearer` value as above.)

## The free servers (`/chatgpt/mcp`)

Built for ChatGPT apps, which connect without a key. They show only what the free company page shows: no officer or owner names, no contact details, no Fevio score. There is a daily quota per user.

| Site | Tools |
|---|---|
| fevio.co.uk | `search_companies(query)` (up to 5 results), `get_company(company_number)` (register details and key figures of the last three filed accounts) |
| fevio.ro | `search_companies(query)`, `get_company(cui)` |
| fevio.co | `search_companies(query, country)`, `get_company(company, country)` |

### ChatGPT

In ChatGPT, with developer mode on, create a custom connector with the URL of one of the `/chatgpt/mcp` servers and **No authentication**. Each site also has a setup page at `/chatgpt` (for example https://www.fevio.co.uk/chatgpt).

ChatGPT connectors cannot send an API key, so the keyed `/mcp` servers do not work in ChatGPT.

## Tools of the keyed servers

### fevio.co.uk/mcp

| Tool | Arguments | What it returns |
|---|---|---|
| `search_companies` | `query`, `status` (active, dissolved), `page`, `per_page` | Companies by name or number |
| `resolve_company` | `name`, `company_number`, `domain`, `postcode` | The company behind a name, website or number, with a confidence 0-100 |
| `get_company_profile` | `company_number` | Status, type, registered office, SIC codes, filing deadlines |
| `get_company_financials` | `company_number`, `years` ("2025,2024") | Turnover, profit, assets, liabilities, cash, staff from filed accounts |
| `get_company_score` | `company_number` | Fevio score, grade, risk band and five pillars |
| `get_company_officers` | `company_number` | Active directors and secretaries |
| `get_company_owners` | `company_number` | Persons with significant control |
| `get_beneficial_owners` | `company_number` | Shareholders and beneficial owners down to 0.01% (Pro or bought credits) |
| `screen_company` | `company_number` | UK, EU, UN and US sanctions and disqualified directors, for the company, officers and owners |
| `get_company_filings` | `company_number` | The 20 latest Companies House filings |
| `get_api_credits` | | Credit balance and packages |

### fevio.ro/mcp

| Tool | Arguments | What it returns |
|---|---|---|
| `search_companies` | `query`, `county`, `status` (activ, radiat, insolvent), `page`, `per_page` | Companies by name or CUI |
| `resolve_company` | `name`, `cui`, `domain`, `town` | The company behind a name, website or CUI, with a confidence 0-100 |
| `get_company_profile` | `cui` | Identity, legal status, address, main CAEN activity |
| `get_company_financials` | `cui`, `years` | Yearly financial statements |
| `get_company_fiscal_status` | `cui` | ANAF fiscal, VAT and e-Factura status |
| `get_company_anaf_debts` | `cui` | Latest ANAF public tax-debt list |
| `get_company_administrators` | `cui` | Administrators and legal representatives |
| `get_company_activities` | `cui` | Authorised CAEN activities |
| `get_company_monitor_events` | `cui`, `limit` (1-100) | ANAF status-change history |
| `get_api_credits` | | Credit balance and packages |

### fevio.co/mcp

Give a company as `cc:id` (`gb:00445790`, `ro:1590082`) or pass `country`. A bare number is a UK company number.

| Tool | Arguments | What it returns |
|---|---|---|
| `get_countries` | | Countries served and what each answers |
| `search_companies` | `query`, `status`, `page`, `per_page`, `country` | Companies by name or number |
| `resolve_company` | `name`, `company_number`, `domain`, `postcode` | UK only: the company behind a name, website or number |
| `get_company_profile` | `company_number`, `country` | Register profile |
| `get_company_financials` | `company_number`, `years`, `country` | Filed accounts where the register publishes them |
| `get_company_officers` | `company_number`, `country` | Officers where the register publishes them |
| `get_company_location` | `company_number`, `country` | Registered office with a map link |
| `get_company_contacts` | `company_number`, `country` | Website, general emails, phones, social pages (Pro) |
| `screen_company` | `company_number`, `country` | Sanctions screening; UK also disqualified directors |
| `get_company_changes` | `company_number`, `days` (1-365), `country` | Register, status and court changes |
| `get_company_score` | `company_number` | Fevio score |
| `get_company_owners` | `company_number` | UK persons with significant control |
| `get_beneficial_owners` | `company_number` | UK shareholders and beneficial owners (Pro or bought credits) |
| `get_company_filings` | `company_number` | UK Companies House filings |
| `get_api_credits` | | Credit balance and packages |

Sanctions screening is not PEP screening or adverse media, and no match is not a clearance.

## Example prompts

- "Is Tesco PLC (00445790) financially healthy? Use the Fevio score and the last three years of accounts."
- "Who are the directors and owners of company 00445790? Screen them for sanctions."
- "Find the company behind tesco.com and show its registered office."
- "Compare turnover and net profit of OMV Petrom over the last three years." (fevio.ro)
- "Does CUI 1590082 owe anything to ANAF, and has its VAT status changed?" (fevio.ro)
- "What changed at ro:1590082 in the last 90 days?" (fevio.co)
- "Which countries can you look up, and what does each one cover?" (fevio.co)

## Licence

MIT
