# PDF proposal

Generates the same PDF as the Suntropy app: the study rendered with one of the account's templates.

## Steps

1. **The study**: its `solarStudyId` ([solar-study.md](./solar-study.md) § Finding a study). It has to be calculated: a study without results gives empty pages.
2. **The template**: `GET /v2/templates` with `templateIdentifier: "solarStudy"` returns `_id` and `templateName`.
   - If the user named one, use it. With several similar names, ask.
   - If they did not, leave `templateId` out: Suntropy applies the account's conditional template, its default one, or the first. The answer says which in `templateName`: tell the user.
3. **Generate**: `call_api_write` on `POST /v2/pdf-jobs/sync`, query `{ "timeout": 120 }`:

```json
{ "studyId": "<solarStudyId>", "templateId": "<_id of the template>" }
```

   It usually takes 15 to 75 seconds. Read `data.state`:
   - `ready`: go to step 4.
   - `queued`, `running` or `saving`: it is still working. `GET /v2/pdf-jobs/{jobId}` every 15 seconds or so; do not create another job.
   - `failed`: the reason is in `data.error`.
4. **Deliver**: `call_api_read` on `GET /v2/pdf-jobs/{jobId}/file` returns a `download_url`. Give it to the user and say it expires in one hour. The PDF also stays in the account's documents.

## Good to know

- `quality` (`1`, `1.5`, `2`, `2.5`, `3`) only sharpens maps and photos; text and charts are always vector. `1` is enough unless it will be printed large.
- The job expires after 30 minutes (`JOB_EXPIRED`): generate it again.
- An account can have 5 unfinished jobs at a time (`PDF_JOBS_LIMIT`). For several studies, generate them one after another.
- With templates made of HTML pages, `pageDiagnostics` lists the errors of each page. A `ready` PDF can still have a page with errors: mention it.
- After changing the study, generate a new PDF: the previous one does not update.

## A link instead of a file

`POST /v2/studies/solar/{id}/shares`, with `templateId` in the query, creates a web link to the proposal. Check the body with `describe_operation` (`privacy`, `expirationDate`, `password`). With `privacy: "PUBLIC"` anyone with the link can open it, customer data included: confirm that with the user first.
