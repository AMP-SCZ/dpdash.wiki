This documentation is for a few API routes only. Other developers may feel free to document the rest of the API here as well.

## Table of contents
- [Configurations](#configurations)
  * [`/api/v1/users/:uid/configs`](#apiv1usersuidconfigs) ([`GET`](#get), [`POST`](#post))
  * [`/api/v1/users/:uid/configs/:config_id`](#apiv1usersuidconfigsconfig_id) ([`GET`](#get-1))
  * [`/api/v1/users/:uid/config/file`](#apiv1usersuidconfigfile) ([`POST`](#post-1))
- [Reports](#reports)
  * [`/api/v1/studies/:study/enrollment`](#apiv1studiesstudyenrollment) ([`GET`](#get-2), [`POST`](#post-2))
  * [`/api/v1/reports`](#apiv1reports) ([`GET`](#get-3), [`POST`](#post-3))
  * [`/api/v1/reports/:id`](#apiv1reportsid) ([`GET`](#get-4), [`PATCH`](#patch), [`DELETE`](#delete))

## Configurations
### `/api/v1/users/:uid/configs`
#### `GET`
Get a list of configurations that this user can access (i.e. this user is in the `readers` array for each config).

| Parameter             | Type                      | Description                    | Required |
| --------------------- | ------------------------- | ------------------------------ | -------- |
| `:uid`                | URL (Express route param) | The ID of the requesting user  | Yes      |

#### `POST`
Add, update, delete, share, or disable<sup>§</sup> a configuration.

| Parameter             | Type                      | Description                                                      | Required |
| --------------------- | ------------------------- | ---------------------------------------------------------------- | -------- |
| `:uid`                | URL (Express route param) | The ID of the requesting user                                    | Yes      |
| `add`                 | `POST` body               | The configuration object to add                                  | No*      |
| `edit`                | `POST` body               | An object of keys/values to update in the configuration object†  | No*      |
| `remove`              | `POST` body               | The MongoDB ObjectId of the configuration to delete              | No*      |
| `share`               | `POST` body               | The MongoDB ObjectId of the configuration to share               | No*      |
| `shared`‡             | `POST` body               | An array of user IDs to whom the configuration is shared         | No‡      |
| `disable`<sup>§</sup> | `POST` body               | The MongoDB ObjectId of the configuration to disable<sup>§</sup> | No*      |

*At least one of these is required for any action to occur. <br />
†This object must include the keys `_id`, `readers`, `config`, `name`, and `type`. <br />
‡This is required if `share` is also in the `POST` body. <br />
<sup>§</sup>"Disable" in this context means to remove the user specified by `:uid` from the `readers` array, in other words, to unshare the configuration from that user.

Response:
- `add` action: `HTTP 201` with body
```js
{
  uri: String    // The URI of the added configuration
}
```
- All other actions: `HTTP 201` with body
```js
{
  message: 'success'
}
```

### `/api/v1/users/:uid/configs/:config_id`
#### `GET`
Get a configuration from the database.

| Parameter    | Type                      | Description                                        | Required |
| ------------ | ------------------------- | -------------------------------------------------- | -------- |
| `:uid`       | URL (Express route param) | The ID of the requesting user                      | Yes      |
| `:config_id` | URL (Express route param) | The MongoDB ObjectId of the configuration to query | Yes      |

Response:
```js
{
  _id: String,               // MongoDB ObjectId of configuration
  owner: String,             // User ID of configuration owner
  name: String,              // Name of configuration
  type: String,              // Type of configuration
  readers: Array<String>,    // Array of user IDs for sharing
  config: Object,            // Object whose first key's value is an array of objects*
  created: Date,             // Date configuration was created
}
```

*This array of objects will match [the schema specified here](https://github.com/PREDICT-DPACC/dpdash/wiki/Configuration-schema).

### `/api/v1/users/:uid/config/file`
#### `POST`
Create a configuration from JSON following [this schema](https://github.com/PREDICT-DPACC/dpdash/wiki/Configuration-schema). The below `name` and `config` params correspond to those same keys in the schema.

| Parameter             | Type                      | Description                                  | Required |
| --------------------- | ------------------------- | -------------------------------------------- | -------- |
| `:uid`                | URL (Express route param) | The ID of the user uploading the config file | Yes      |
| `name`                | `POST` body               | The name of the configuration                | No       |
| `config`              | `POST` body               | An array of configuration objects            | Yes      |

Response: No response body, just `HTTP 200` if successful.

## Reports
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
  enrollment: Number    // Total enrollment for study, based on applied filter(s)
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