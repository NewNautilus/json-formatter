[JSON Formatter](https://apify.com/moving_beacon-owner1/json-formatter?fpr=data)

# 🧩 JSON Formatter Tool

A versatile JSON processing tool that allows you to **beautify, minify, validate, analyze, query, and convert JSON to CSV** — all in one place.

---

## 🚀 Features

- ✨ Beautify JSON with customizable indentation
- 🗜️ Minify JSON for compact output
- ✅ Validate JSON structure
- 📊 Analyze JSON (keys, depth, size, etc.)
- 🔍 Query JSON using dot-notation paths
- 🔄 Convert JSON to CSV
- 🌐 Fetch JSON directly from a URL
- 🔤 Optional key sorting for consistent output

---

## ⚙️ Input Options

| Field | Description |
| --- | --- |
| `json` | Raw JSON string input |
| `url` | Optional URL to fetch JSON |
| `action` | Operation to perform |
| `indent` | Spaces for formatting (beautify only) |
| `sortKeys` | Sort keys alphabetically |
| `queryPath` | Path for extracting specific data |

---

## 🧠 Supported Actions

- `beautify` → Format JSON with indentation
- `minify` → Remove whitespace
- `validate` → Check JSON validity
- `analyze` → Get structure insights
- `query` → Extract data via path (e.g. `data.users[0].name`)
- `to_csv` → Convert JSON to CSV

---

## 📌 Example

### Input

```
{
  "action": "beautify",
  "json": "{\"name\":\"Umar\",\"age\":22}"
}
```

### Output

```
{
  "name": "Umar",
  "age": 22
}
```

---

## 🏗️ Use Cases

- Developers debugging APIs
- Data cleaning & transformation
- Scraping pipelines (Apify, etc.)
- Backend preprocessing
- JSON → CSV export workflows

---

## ⚡ Notes

- If `url` is provided, it overrides `json` input
- `queryPath` is only used with `query` action
- `indent` is only used with `beautify` action

---

## 🛠️ Tech Stack (Example)

- Python / Node.js backend
- JSON parsing libraries
- Optional: JMESPath / JSONPath for querying

---

## 📄 License

MIT License