Welcome to the Citation Gecko wiki!

# Starting the app

1. Clone the repo

2. Inside of repo root directory run `npm install`

3. Run `node server.js`

4. The application is running at `http://localhost:3000`


# Config / credentials

You have to provide an API key for Microsoft Academic service.
You can do that by setting an environment variable `API_KEY_MICROSOFT` when running the application.

**Example (Linux/Mac):**
```
API_KEY_MICROSOFT=qwerty1234567890 node server.js
```

**Example (Windows):**
```
set API_KEY_MICROSOFT=qwerty1234567890
node server.js
```

# API

Citation Gecko exposes an API that serves the data used to drive the visualisations.

Currently visible endpoints:

- `/api/v1/getCitedBy?doi=...`

# Data

The data used here is based on a dump from CrossRef.

That data is then inserted into a DynamoDB table with two columns: `citeTo` and `citeFrom`. Importing it into Dynamo makes the data queryable.

`citeFrom` indicates the document that's citing a `citeTo` document.

Note: You will need to have your AWS keys specified in `~/.aws/credentials`.


## Ingest process

The ingest process depends on a tsv file (provided as part of eLife Innovation Sprint 2018).
Going forward this will use a file with incremental changes (to be executed with a cron job).

The ingest process is kicked off by running `node dynamo/ingestData.js`.

The process chunks the data to be imported into batches of 25 in order to send as many data rows at once as AWS will allow.