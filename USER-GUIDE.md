# Jira Status Changer — User Guide

This guide covers **v1.3.5**. The extension runs in Chrome and uses your current Jira session and permissions.

## Install and open

1. Extract the extension ZIP. In Chrome, open `chrome://extensions`, turn on **Developer mode**, click **Load unpacked**, and select the folder containing `manifest.json`. To update the same installed folder, replace its files and click **Reload** on the extension card.
2. Sign in to Jira and open a project, issue, or Releases page. Click **Jira Status Changer** in Chrome's Extensions menu while that Jira tab is active.
3. Check **Project key**. The extension fills it from the Jira page when it recognizes the project. Enter a key manually when needed, such as `PROJ`. Keep the original Jira tab open.

## Jira Releases

| Control | What it does |
| --- | --- |
| **Load releases** | Loads the project's unreleased, unarchived versions. If a version page is already open in Jira and that version is eligible, the extension selects it automatically. |
| **Release** | Selects the version and loads its issues by Jira **Fix Version**. |
| **Preview Stage changes** | Lists the proposed `Ready for Stage → Deployed on Stage` changes and shows why other issues would be skipped. |
| **Preview Prod changes** | Lists the proposed `Ready for Prod → Released → Closed` changes. Jira can verify the second transition once the issue reaches `Released`. |
| **Apply changes** | Runs the transitions shown as available in the preview. The extension rechecks the issue's status and release membership before changing it. The result is shown per issue. |
| **Cancel preview** | Dismisses the preview. |
| **Retry failed issues** | Previews incomplete Stage or Prod attempts saved in the same Chrome profile for that Jira site and version. If a previously attempted Prod issue is now `Released`, the preview can resume at `Closed`. Click **Apply changes** to run the retry. |
| **Refresh issues** | Reloads issue statuses and the blocker list from Jira. Use it after editing issues directly in Jira. |
| **Release blockers** | Expands the list of issues that still need to reach `Closed`. Issue keys link to their Jira pages. |
| **Release version** | Becomes available when all loaded issues are `Closed`. After confirmation, the extension rechecks Jira, marks the version as `Released`, and sets the release date to your computer's current local date. The version then leaves the selector. |

### Typical release workflow

1. Select the version. Export any reports you need while the version is still available in the selector.
2. Preview and apply Stage changes when the Stage deployment is ready to record. Preview and apply Prod changes when the Prod deployment is ready to record.
3. Resolve any workflow errors in Jira, then use **Retry failed issues** or **Refresh issues** as appropriate.
4. Review **Release blockers**. Once the remaining issues reach `Closed`, click **Release version** and confirm the date.

## Exports

| Control | What it does |
| --- | --- |
| **Export Stage URLs** | Downloads a CSV of CRM solution links found in **Component 1**, **Component 2**, **Component 3**, and **Solution** for issues currently in `Ready for Stage`. A field can contribute multiple links. The CSV has one row per unique solution link and includes the contributing issue keys and field names. For CRM links containing a solution GUID, equivalent variants such as brace formatting or `fromSave=True` are grouped within the same CRM environment and path. |
| **Export Release Notes** | Downloads a formatted Excel workbook for the selected version. It includes all visible issues regardless of status, with **Issue key**, **Issue id**, **Summary**, **Status**, **Component 1–3**, **Solution**, and the custom **Comments** field. It has filters, frozen headers, and wrapped text. Print settings use A3 landscape, with headings repeated across pages. Check **Print Preview** in Excel before printing. |
| **Export field settings** | Expands the optional **Solution field ID** setting. Leave it blank for automatic detection. When multiple Jira fields are named **Solution**, the extension can pick one if only one of them contains CRM solution links in the release. If detection is ambiguous, enter the correct `customfield_XXXXX`. A successful export saves your explicit choice for that Jira project in your Chrome profile. |

## Update by issue key

1. Expand **Update by issue key**. This section starts collapsed.
2. Enter one or more Jira issue keys separated by commas, spaces, or line breaks. If the project was detected from the original Jira page, you can also enter just the issue numbers for that project.
3. Click **Load statuses** to retrieve the current statuses and available transitions.
4. Select **New status**. Review the per-issue preview, then click **Change statuses**. Jira must offer a unique transition to the selected status for each issue that needs updating.

## Troubleshooting

| Message or symptom | Meaning and what to do |
| --- | --- |
| **Enter a Jira project key** / **Select a release** | Enter the project key and click **Load releases**, then choose a version. |
| **No unreleased versions found** | The selected project has no visible unreleased, unarchived versions. Check the project key and the Releases page in Jira. |
| **Original Jira tab has changed** / **No response from the Jira tab** | Reopen the extension from the Jira page you want to use. Keep that Jira tab open. |
| **The Jira API did not return JSON** | Jira may have returned a sign-in page or another HTML page. Sign in and reopen the extension from the Jira tab. |
| **HTTP 400** | Jira rejected the request. Read the accompanying message for an invalid field, a workflow validation error, or a required transition field. Fill required transition fields in Jira. |
| **HTTP 401 / 403** | Jira requires sign-in or your account lacks access for that action. Check your Jira session or ask the project admin to verify your permissions. |
| **HTTP 404** | Jira could not find the requested issue, version, or endpoint, or it is unavailable to your account. Check the Jira tab, key, and version. |
| **HTTP 429 / 5xx**, timeout, or network failure | Jira may be throttling requests or temporarily unavailable. Refresh and inspect the actual statuses before retrying. |
| **No unique transition is available** / **No available transitions found** | Jira returned no matching transition or several paths to the same target. Check the available action on the issue in Jira. |
| **Issue status changed since the preview** / **Issue is no longer in this release** | Jira no longer matches the preview. Refresh issues, check the issue's current status and Fix Version, then preview again. |
| **Updated / Skipped / Errors** | **Updated** counts completed changes, **Skipped** counts issues that no longer qualify or were already at the target, and **Errors** counts attempts that failed. Check the row details. For Prod, an error can occur after the issue reaches `Released`. |
| **Release version is disabled** / **Jira found issues that must reach Closed before release** | Open **Release blockers** and check the listed statuses. A different final status, including `Canceled`, still fails the exact `Closed` check. |
| **This release is archived** / **This version has already been released** | Someone may have updated the version in Jira after you loaded it. Check the Releases page and reload the selector. |
| **Check the release status and date in Jira** | The extension could not verify both results. Check the version directly in Jira before attempting the action again. |
| **Could not identify one Solution field** / **Multiple fields are named Solution** | There are same-name fields. Open an issue whose Solution value you know, then view `/rest/api/2/issue/PROJ-123?expand=names&fields=%2Aall` on the same Jira site. Find the value under `fields`, confirm its name under `names`, and enter its ID in **Export field settings**. |
| **Solution field ID must match an available Jira field named Solution** | The configured ID does not match a visible Jira field named Solution. Check the ID against the issue JSON or ask a Jira admin. |
| **Jira custom field … was not found** / **Multiple Jira custom fields are named …** | The field may be hidden, renamed, absent, or duplicated. Ask the Jira admin to verify the field. The extension's manual override applies to Solution. |
| **Stage CSV contains only headers or has fewer links than expected** | Check for CRM solution links in the four supported fields while the relevant issues are still `Ready for Stage`. Links on issues in other statuses are excluded in v1.3.5. Duplicate solution links are grouped. |
| **Jira did not return all issues for this release** | Jira did not complete the paginated result. Refresh and retry. If it repeats, check the version in Jira before using the report. |
