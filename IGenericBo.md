`godal` defines an interface of a generic BO as `type IGenericBo interface` that will be used throughout `godal`.

The interface assumes BO's data is stored in a hierarchy structure as in the following example:

```json
{
    "profile": {
        "name": "Thanh Nguyen",
        "dept_id": 103,
        "start_date": "Tuesday, 19 May 2020, 3:34:05 PM GMT"
    },
    "options": {
        "work_hours": [9,10,11,12,13,14,15,16]
    },
    "config": {
        "active": true, 
        "level": 1,
        "alias": "myid"
    }
}
```

A BO's attributes value stored at a leaf node is located via a "path", e.g. leaf `options.work_hours[0]` has value `9`

`IGenericBo` interface offers functions to get/set BO's attribute values in hierarchy manner as well as functions to export/import BO's data to/from JSON.

Application is encouraged to use out-of-the-box [implementation](GenericBo) of `IGenericBo`.

## Related interfaces & implementations

- [IGenericDao](IGenericDao)
- [IRowMapper](IRowMapper)
- [GenericBo](GenericBo)
