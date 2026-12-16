# Calendar Counter

An n8n workflow that breaks down my time by Google Calendar colour label, for any week or month.

## How it works

Form (choose week or month) → date range → fetch events and labels → total hours per label → join with label names and colours → bar chart and table.

## Notes

- Uses read-only Calendar access (`calendar.readonly`).
- Calls the Calendar API directly with HTTP Request nodes, to reach Google's new event labels (`eventLabelVersion=1`), which replaced `colorId` in 2026.
- Charts are rendered by [QuickChart](https://quickchart.io).

## Setup

1. Create a Google OAuth client with the Calendar API enabled.
2. In n8n, add a Google OAuth2 credential with the `calendar.readonly` scope.
3. Import `workflow.json`, select the credential, and set your time zone.
