This documentation is for a few API routes only. Other developers may feel free to document the rest of the API here as well.

### Table of contents:
- [`/api/v1/studies/:study/enrollment`](#apiv1studiesstudyenrollment)
  * [`GET`](#get)
  * [`POST`](#post)
- [`/api/v1/reports`](#apiv1reports)
  * [`GET`](#get-1)
  * [`POST`](#post-1)
- [`/api/v1/reports/:id`](#apiv1reportsid)
  * [`GET`](#get-2)
  * [`PATCH`](#patch)
  * [`DELETE`](#delete)

### `/api/v1/studies/:study/enrollment`
#### `GET`
Get total enrollment for a study.

| Parameter             | Type                      | Description                       | Required |
| --------------------- | ------------------------- | --------------------------------- | -------- |
| `:study`              | URL (Express route param) | The ID of the study/site to query | Yes      |
| `start=YYYY-MM-DD`    | URL                       | Start date for date filtering     | No       |
| `end=YYYY-MM-DD`      | URL                       | End date for date filtering       | No       |

Response:
```js
{
  enrollment: Number    // Total enrollment for study
}
```

#### `POST`
Get enrollment breakdown based on a variable.

| Parameter             | Type                      | Description                            | Required |
| --------------------- | ------------------------- | -------------------------------------- | -------- |
| `:study`              | URL (Express route param) | The ID of the study/site to query      | Yes      |
| `varName`             | `POST` Body               | Name of variable to query              | Yes      |
| `assessment`          | `POST` Body               | Name of assessment containing variable | Yes      |
| `start=YYYY-MM-DD`    | URL                       | Start date for date filtering          | No       |
| `end=YYYY-MM-DD`      | URL                       | End date for date filtering            | No       |

Response:
```js
{
  enrollmentsList: [
    {
      study: String,      // Study ID from query params
      varName: String,    // Variable name from query params
      value: Any,         // Value for variable for a single subject
      date: Date,         // Consent date for subject
    },
  ...
  ]
}
```

### `/api/v1/reports`
#### `GET`
Get all reports the requesting user has access to (i.e. either the user is the owner, or the report is shared to the user).

Response:
```js
{
  reports: [
    {
      _id: String,               // MongoDB ObjectId for the report
      reportName: String,        // Report title
      user: String,              // User ID of the creator
      readers: Array<String>,    // Array of user IDs for sharing
      created: Date,             // Date the report was created
    },
    ...
  ]
}
```

#### `POST`
Add a new report.

| Parameter             | Type        | Description                                | Required |
| --------------------- | ----------- | ------------------------------------------ | -------- |
| `reportName`          | `POST` body | The name of the report to add              | Yes      |
| `charts`              | `POST` body | An array of JS objects representing charts | No       |

Response: No response body, just `HTTP 200` if successful.

### `/api/v1/reports/:id`
#### `GET`
Get a report by ID.

| Parameter | Type                      | Description                            | Required |
| --------- | ------------------------- | -------------------------------------- | -------- |
| `:id`     | URL (Express route param) | The ID of the report to query          | Yes      |

Response:
```js
{
  report: {
    _id: String,               // MongoDB ObjectId for the report
    reportName: String,        // Report title
    user: String,              // User ID of the creator
    readers: Array<String>,    // Array of user IDs for sharing
    created: Date,             // Date the report was created
    charts: [                  // An array of chart objects, which may be empty or contain empty fields
      {
        title: String,                   // The title of the chart
        chartType: String,               // The type of the chart (e.g. "bar")
        variableSingle: String,          // A single variable name (for multi-site charts)
        variableMulti: Array<String>,    // An array of variable names (for single-site charts)
        valueLabels: [                   // An array of value/label mappings
          {
	    value: String,               // A single value/range, or a list of comma-separated values/ranges
	    label: String,               // The label for the value(s)
	  },
          ...
        ]
      },
      ...
    ]
  }
}
```

#### `PATCH`
Update a report by ID.

| Parameter   | Type                      | Description                                | Required |
| ----------- | ------------------------- | ------------------------------------------ | -------- |
| `:id`       | URL (Express route param) | The ID of the report to update             | Yes      |
| `charts`    | `POST` body               | An array of JS objects representing charts | No       |
| `readers`   | `POST` body               | An array of strings (user IDs for sharing) | No       |

Response: No response body, just `HTTP 200` if successful.

#### `DELETE`
Delete a report by ID.

| Parameter   | Type                      | Description                                | Required |
| ----------- | ------------------------- | ------------------------------------------ | -------- |
| `:id`       | URL (Express route param) | The ID of the report to update             | Yes      |

Response: No response body, just `HTTP 200` if successful.