# ExpenseTrace

<div align="center">
  <img src="https://raw.githubusercontent.com/GustavoCaso/expensetrace/refs/heads/main/images/logo.png" alt="ExpenseTrace Logo" width="400">
</div>

ExpenseTrace is a privacy-focused expense tracking tool that helps you manage your finances without sharing your banking details with third-party services. Built in Go, it provides a simple yet powerful way to track your expenses, categorize them, and generate insightful reports.

[![Go Report Card](https://goreportcard.com/badge/github.com/GustavoCaso/expensetrace)](https://goreportcard.com/report/github.com/GustavoCaso/expensetrace)
[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Go Version](https://img.shields.io/github/go-mod/go-version/GustavoCaso/expensetrace)](https://golang.org/)


## Why ExpenseTrace?

In an era where financial data privacy is increasingly important, ExpenseTrace offers a secure alternative to traditional expense tracking apps. Instead of connecting to your bank accounts or sharing sensitive financial information, ExpenseTrace allows you to:

- Import your expenses from CSV or JSON files through the web interface
- Automatically categorize transactions based on customizable regex patterns
- Generate detailed reports and insights
- Access your data through a user-friendly web interface
- Keep all your financial data local and private
- Multi-user support with authentication

## Features

- 🌐 Web interface for visual data exploration with import functionality
- 📈 Detailed financial reports and insights
- 🔒 Local data storage with SQLite
- 👥 Multi-user support with authentication
- 📝 Import expenses via web interface (CSV, JSON) with automatic or interactive mapping
- 🏷️ Automatic expense categorization using regex patterns
- 💰 Investment categories, to see how much of your income you invest
- 🤖 Read-only MCP endpoint so AI agents can query your expenses (opt-in, per-user tokens)

## Data Privacy

ExpenseTrace is designed with privacy in mind:

- All data is stored locally in a SQLite database
- No external API calls or data sharing (unless you connect an AI agent over MCP, see below)
- No bank account connections required
- Full control over your financial data

## AI Agent Access (MCP)

ExpenseTrace exposes a read-only [Model Context Protocol](https://modelcontextprotocol.io) endpoint at `/mcp`
(Streamable HTTP), so agents can answer questions like "how much did I spend on groceries last month?".

1. Sign in and open **Profile → Agent Access (MCP)**.
2. Create a token. It is shown once; ExpenseTrace stores only a SHA-256 hash.
3. Point your agent at `http(s)://<host>/mcp` with the header `Authorization: Bearer <token>`.

For example, with Claude Code:

```bash
claude mcp add --transport http expensetrace https://expenses.example.com/mcp \
  --header "Authorization: Bearer et_..."
```

Available tools: `list_expenses`, `list_categories`, `get_monthly_report`, `get_range_report`,
`get_budget_status`, `get_spending_trend`, `list_uncategorized`. All are read-only and scoped to the token's owner. Each call is
logged with the user and token ID; revoke a token from the profile page to cut off access immediately.

**Privacy note:** anything an agent reads is sent to the model provider powering that agent. Use a local model
if your data must not leave your machine. No tokens exist until you create one, so the endpoint is inert by default.

## Security

#### Trusted Origins

If you need to allow cross-origin requests from specific domains (e.g., when running ExpenseTrace behind a reverse proxy or accessing it from multiple domains), you can configure trusted origins using the `EXPENSETRACE_TRUSTED_ORIGINS` environment variable:

```yaml
services:
  expensetrace:
    image: gustavocaso/expensetrace:latest
    environment:
      EXPENSETRACE_TRUSTED_ORIGINS: "https://example.com,https://app.example.com"
```

**Note**: Only add trusted origins if you control those domains. Adding untrusted origins could expose your application to CSRF attacks.

### Additional Security Headers

- **X-Frame-Options**: Set to `DENY` by default to prevent clickjacking attacks. Can be disabled by setting `EXPENSETRACE_ALLOW_EMBEDDING=true` if you need to embed the interface in an iframe.

## Installation

### Building from Source

1. Clone the repository:

```bash
git clone https://github.com/GustavoCaso/expensetrace.git
cd expensetrace
```

2. Build the project:

```bash
CGO_ENABLED=1 go build
```

3. Start the web server:

```bash
./expensetrace
```

### Using Docker Compose (Recommended)

ExpenseTrace can be run using Docker. The simplest way is to use Docker Compose:

1. Create a `docker-compose.yml` file:

```yaml
services:
  expensetrace:
    image: gustavocaso/expensetrace:latest
    environment:
      EXPENSETRACE_DB: /data/expenses.db               # Path to the SQLite database file inside the container
      EXPENSETRACE_PORT: 8081                          # Port the application will listen on inside the container
      EXPENSETRACE_LOG_LEVEL: info                     # Log level: debug, info, warn, error
      EXPENSETRACE_LOG_FORMAT: text                    # Log format: text or json
      EXPENSETRACE_LOG_OUTPUT: stdout                  # Log output: stdout, stderr, or file path
    ports:
      - "8082:8081"                                    # Maps container port 8081 to host port 8082
    volumes:
      - ./:/data                                        # Mounts the current directory to /data in the container.
```

2. Start the service:

```bash
docker compose up
```

The service will be available at `http://localhost:8082`. The configuration file and database will be persisted on the host machine.

## Environment Variables

ExpenseTrace can be configured entirely through environment variables. This makes it ideal for containerized deployments.

### Configuration

### DB File path

- `EXPENSETRACE_DB`: Path to SQLite database file (default: `expensetrace.db`)

### Web Server Configuration

- `EXPENSETRACE_PORT`: Web server port (default: `8080`)
- `EXPENSETRACE_TIMEOUT`: Server timeout duration (default: `5s`)
- `EXPENSETRACE_ALLOW_EMBEDDING`: Allow iframe embedding - set to `true` to enable (default: `false`)

### Security Configuration

- `EXPENSETRACE_TRUSTED_ORIGINS`: Comma-separated list of trusted origins for CSRF protection (e.g., `https://example.com,https://app.example.com`). Only needed if accessing the application from multiple domains.
- `EXPENSETRACE_SECURE_COOKIES`: Set to `true` to mark session cookies as `Secure` (HTTPS-only). Enable this when running behind HTTPS. Leave unset or `false` for plain HTTP deployments (e.g., local network or Raspberry Pi). (default: `false`)

### Logging Configuration

- `EXPENSETRACE_LOG_LEVEL`: Log level - `debug`, `info`, `warn`, `error` (default: `info`)
- `EXPENSETRACE_LOG_FORMAT`: Log format - `text` or `json` (default: `text`)
- `EXPENSETRACE_LOG_OUTPUT`: Log output - `stdout`, `stderr`, or file path (default: `stdout`)


### Importing Expenses

ExpenseTrace provides a flexible import system through the web interface that supports both automatic and interactive workflows:

#### Automatic Import

##### CSV

For supported banking providers, ExpenseTrace automatically handles field mapping. Simply name your CSV file with the provider prefix:

- **EVO**: `evo_transactions.csv`
- **Revolut**: `revolut_transactions.csv`
- **Bankinter**: `bankinter_transactions.csv`

The system will automatically detect the provider and parse the CSV correctly.

#### JSON
Uploading a json file that containts an array with objects containing `source`, `date`, `description`, `amount`, and `currency` fields

Example JSON format:
```json
[
  {
    "source": "MyBank",
    "date": "2024-01-15T10:30:00Z",
    "description": "grocery store",
    "amount": -5000,
    "currency": "EUR"
  }
]
```

#### Interactive Import

For custom CSV or JSON files, ExpenseTrace provides an interactive 3-step import process:

1. **Upload & Preview**: Upload your file and see a preview of the data
2. **Field Mapping**: Map your file's columns to expense fields:
   - Date column
   - Description column
   - Amount column
   - Currency column
   - Source (custom name for your data source)
3. **Review & Confirm**: Preview the parsed expenses and confirm the import

#### Category Pattern Matching

ExpenseTrace uses regular expressions (regex) to automatically categorize your expenses based on transaction descriptions. Here's how to effectively use pattern matching:

```yaml
  - "Groceries" -> "supermarket|grocery|food market"  # Matches any of these terms
  - "Transportation" -> "uber|taxi|metro|bus|train"        # Matches various transport services
  - "Entertainment" -> "netflix|spotify|cinema|theater"   # Matches entertainment services
  - "Utilities" -> "electricity|water|gas|internet"   # Matches utility bills
```

Pattern matching tips:

- Use `|` (pipe) to match multiple patterns: `"pattern1|pattern2"`
- Use `.*` for wildcard matching: `"amazon.*"` matches any `amazon` transaction
- Use `^` for start of string: `"^starbucks"` matches only if `starbucks` is at the start
- Use `$` for end of string: `"subscription$"` matches only if `subscription` is at the end
- Use `\d` for digits: `"payment-\d+"` matches `payement-` followed by any number

Note: Transaction descriptions are automatically converted to lowercase before matching against patterns. Therefore, patterns should be written in lowercase to match correctly.

Example with complex patterns:

```yaml
  - "Online Shopping" -> "amazon.*|ebay.*|walmart.*"  # Matches any transaction from these retailers
  - "Dining Out" -> "^restaurant|^cafe|^bar|^pizza"  # Matches only if these terms appear at the start
  - "Subscriptions" -> ".*subscription$|.*membership$"  # Matches if these terms appear at the end
  - "Healthcare" -> "pharmacy|doctor|hospital|medical"  # Matches healthcare-related expenses
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

### Developing locally

When working on the web interface you can use `make run_web` to run the web server.

## License

This project is licensed under the MIT License - see the LICENSE file for details.
