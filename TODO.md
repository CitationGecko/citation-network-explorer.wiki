This page lists the future development plans.

# TODO - General

- Form an org with multiple repos (importer, web node)
- Support for swappable DB adapters (Dynamo, MongoDB, Redis)
- Continuous Integration set up


# TODO - App infrastructure

- Cloudflare DNS
- Fully scripted deployment with Terraform
- Manage deployed app with PM2 / Keymetrics


# TODO - Data importer (Python)

- CrossRef data dump + import as a reproducible processes
- Throttle the ingest process and allow multi-threading


**Notes:**

Currently the project uses DynamoDB because of the free tier (up to 25GB)
which is sufficient at the moment and will allow for free hosting of the DB
in the near future.
