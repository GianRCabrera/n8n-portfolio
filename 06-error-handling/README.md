# 06 – Error Handling

Two workflows that show how to handle failures instead of letting automations break silently.

## 1. Error Handling Demo: catching an error inside a workflow

Manual test → Get weather ─┬→ Success: (continue normally)
                           └→ Error → Log error

- **Get weather** calls the Open-Meteo API. Its **On Error** setting is **Continue (using error output)**, which gives the node two outputs: Success and Error.
- **Log error** (Edit Fields) records:
  - `failedNode`: `{{ $prevNode.name }}` (the node's real name, not hard-coded)
  - `errorMessage`: `{{ $json.error.message }}`
  - `failedAt`: `{{ $now.toFormat('yyyy-MM-dd HH:mm') }}`

### Tests
| URL | Result |
|---|---|
| `/v1/forcast` (deliberate typo) | 404 → **Error** branch → Log error records the failure |
| `/v1/forecast` (correct) | **Success** branch gets the weather. Log error doesn't run |

## 2. Error Alert: a safety net for all workflows
- **Get weather** calls the Open-Meteo API. Its **On Error** setting is **Continue (using error output)**, which gives the node two outputs: Success and Error.
- **Log error** (Edit Fields) records:
  - `failedNode`: `{{ $prevNode.name }}` (the node's real name, not hard-coded)
  - `errorMessage`: `{{ $json.error.message }}`
  - `failedAt`: `{{ $now.toFormat('yyyy-MM-dd HH:mm') }}`

### Tests
| URL | Result |
|---|---|
| `/v1/forcast` (deliberate typo) | 404 → **Error** branch → Log error records the failure |
| `/v1/forecast` (correct) | **Success** branch gets the weather. Log error doesn't run |

## 2. Error Alert: a safety net for all workflows

Error Trigger → Email me the error

- Set as the **Error Workflow** (Workflow Settings) for my published workflows:
  Daily Davao Weather Email, Contact Form to Sheets and Task Deadline Checker.
- When any of them fails on an automatic run, I get an email with the workflow name, failed node, error message, time and a link to the execution.
- Must be **published** to work. It only fires on automatic runs, not manual tests.

## What I learned
- **Stop Workflow** (the default) stops everything at the first failure.
- **Continue** (plain) hides the error and passes it on as a normal item, so later nodes treat a failure as success. Avoid it.
- **Continue (using error output)** is the safe choice: separate Success and Error paths.
- Log `error.message`, not `error.stack`. The stack trace is long and reveals internal server paths.
- Test both paths: the failure and the success.

## Files
- `Error Handling Demo.json`
- `Error Alert.json`: replace `your-email@example.com` with your address and connect your own Gmail credential.
