Below are the supported enpoints, actions and response codes.  All payloads are encoded using msgpack.

Only https://github.com/Comcast/xmidt/wiki/Wrp.CRUD messages are accepted/responded to.

## /aker/schedule

CRUD | WRP Status Code | Description
----|-----|-----
`Create` | 201 | A new schedule has been created
`Create` | 409 | An existing schedule is present - there may be only one.  Either: update the schedule -or- delete then create a new one
`Create` | 533 | Aker ran into an internal error (possibly due to the formatting of the schedule).
`Retrieve` | 200 | The payload contains the existing schedule
`Retrieve` | 404 | There is no existing schedule
`Update` | 201 | The schedule has been updated
`Update` | 534 | Aker ran into an internal error (possibly due to the formatting of the schedule).
`Delete` | 200 | Any existing schedule has been deleted
`Delete` | 535 | Aker ran into a problem deleting the schedule


## /aker/now

CRUD | WRP Status Code | Description
----|-----|-----
`Create` | 405 | Action not supported
`Retrieve` | 200 | The presently blocked devices
`Update` | 405 | Action not supported
`Delete` | 405 | Action not supported