# Quotes API

A .NET 10 minimal API that stores quotes in SQLite using EF Core. The app
applies pending database migrations at startup.

## Run locally

From the folder containing `QuotesApi.csproj`:

```powershell
dotnet run
```

Leave the app running. Open a second PowerShell window for the tests below.
If the app prints a different port, update `$baseUrl`.

## Test the four endpoints in Command Prompt

Run `dotnet run` from the folder containing `QuotesApi.csproj`. Leave it
running and open a second **Command Prompt** window for the commands below.

```cmd
set "BASE_URL=http://localhost:5250"
```

If your API prints a different port, update `BASE_URL` to match.

### 1. Create a quote — 201 Created

```cmd
curl.exe -i -X POST "%BASE_URL%/api/quotes" -H "Content-Type: application/json" -d "{\"author\":\"Shreya\",\"text\":\"Start small.\"}"
```

Copy the `id` from the response. Run the next command, type that ID, and press Enter.

```cmd
set /p "QUOTE_ID=Enter the new quote ID: "
```

### 2. List quotes with pagination — 200 OK

```cmd
curl.exe -i "%BASE_URL%/api/quotes?page=1&size=10"
```

### 3. Fetch the quote you just created — 200 OK

```cmd
curl.exe -i "%BASE_URL%/api/quotes/%QUOTE_ID%"
```

### 4. Delete that quote — 204 No Content

```cmd
curl.exe -i -X DELETE "%BASE_URL%/api/quotes/%QUOTE_ID%"
```

Run the fetch command again to confirm it returns `404 Not Found`.