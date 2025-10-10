Welcome to Horreum `0.19`! This release introduces powerful bulk operations, performance enhancements, and upgraded dependencies.

This guide outlines the breaking changes and new features to help you upgrade smoothly.

## Action Required

To migrate to the new version you need to take some actions **if and only if** you are relying on the API endpoints
that have been updated with this release, see [API Breaking Changes ](#api-breaking-changes) section for more details.

If you are not using such endpoints, no actions are expected on your side.

## API Breaking Changes 

Here a table summarizing the endpoint URLs that have changed with the new release.

| **Description**             | **Old Version**          | **New Version**                 |
|-----------------------------|--------------------------|---------------------------------|
| List datasets by test ID    | `/dataset/list/{testId}` | `/dataset/list/byTest/{testId}` |
| List datasets by run ID     | n/a                      | `/dataset/list/byRun/{runId}`   |
| List datasets by schema URI | `/dataset/bySchema`      | `/dataset/list/bySchema`        |

Here a table summarizing the endpoint that have changed their input/output parameters

| **Endpoint**                     | **Param changes**                                             | **Result changes**                     |
|----------------------------------|---------------------------------------------------------------|----------------------------------------|
| POST `/schema/{schemaId}/labels` | The request body must be a JSON array of `Label` objects.     | Returns a list of the newly created label IDs. |
| PUT `/schema/{schemaId}/labels`  | The request body must be a JSON array of `Label` objects.     | Returns a list of the updated label IDs.   |


## New Features

* **Bulk labels management**: You can now add or update multiple schema labels in a single API call to the `POST /api/schema/{schemaId}/labels` and `PUT /api/schema/{schemaId}/labels` endpoints, respectively. This significantly reduces the number of required API requests for managing complex schemas.
* **Datasets comparison as CSV**: You can now export datasets comparison as CSV file for further analysis.
* **Datasets computed action event**: A new Action event has been added so that you can get notified when all label values for a dataset are persisted

## Performance Enhancements
* The asynchronous process for recalculating datasets and datapoints has been optimized. This results in faster updates when you modify schema labels or trigger a recalculation, providing quicker feedback on your changes.

## Dependency Upgrades

Horreum's core dependencies have been updated to their latest stable versions:

* Upgrade React to `19.2.0`
* Upgrade Patternfly to `6.3.1`
* Upgrade Quarkus to `3.28.2`
