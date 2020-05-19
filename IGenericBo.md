# IGenericBo

`godal` defines an interface of a generic BO as `type IGenericBo interface` that will be used throughout `godal`.

The interface assumes BO's data is stored in a hierarchy structure as in the following example:


```json
{
    "profile": {
        "name": "Thanh Nguyen",
        "dept_id": 103
    },
    "options": {
        "work_hours": [9,10,11,12,13,14,15,16]
    },
    "config": "{\"active\":true, \"level\":1, \"alias\":\"myid\"}"
}
```

A BO's attributes value stored at a leaf node is located via a "path": `options.work_hours[0]`.

`IGenericBo` interface offers functions to get/set BO's attribute values in hierarchy manner as well as functions to export/import BO's data to/from JSON.

**Retrieve an attribute value:**

`GboGetAttr(string, reflect.Type) (interface{}, error)`: read and attribute located at "path" (specified by the first parameter) and return its value converted to specified type.

Example:

```go
import "github.com/btnguyen2k/consu/reddo"

value, err := bo.GboGetAttr("options.work_hours[0]", reddo.TypeInt)
fmt.Printf("Value: %t / Error: %v\n", value, err)
// Value: %!t(int64=9) / Error: <nil>

value, err = bo.GboGetAttr("not_found", reddo.TypeString)
fmt.Printf("Value: %t / Error: %v\n", value, err)
// Value: %!t(<nil>) / Error: <nil>

value, err = bo.GboGetAttr("options.work_hours[i]", reddo.TypeString)
fmt.Printf("Value: %t / Error: %v\n", value, err)
// Value: %!t(<nil>) / Error: strconv.Atoi: parsing "i": invalid syntax

// pass second parameter as nil
value, err = bo.GboGetAttr("profile", nil)
fmt.Printf("Value: %t / Error: %v\n", value, err)
// Value: map[%!t(string=dept_id):%!t(float64=103) %!t(string=name):%!t(string=Thanh Nguyen)] / Error: <nil>
```

`GboGetAttrUnsafe(string, reflect.Type) interface{}`: same as `GboGetAttr` but ignoring error.

Example:

```go
import "github.com/btnguyen2k/consu/reddo"

value := bo.GboGetAttrUnsafe("options.work_hours[0]", reddo.TypeInt)
fmt.Printf("Value: %t\n", value)
// Value: %!t(int64=9)

value = bo.GboGetAttrUnsafe("not_found", reddo.TypeString)
fmt.Printf("Value: %t\n", value)
// Value: %!t(<nil>)

value = bo.GboGetAttrUnsafe("options.work_hours[i]", reddo.TypeString)
fmt.Printf("Value: %t\n", value)
// Value: %!t(<nil>)

// pass second parameter as nil
value, bo.GboGetAttrUnsafe("profile", nil)
fmt.Printf("Value: %t\n", value, err)
// Value: map[%!t(string=dept_id):%!t(float64=103) %!t(string=name):%!t(string=Thanh Nguyen)]
```

`GboGetAttrUnmarshalJson(string) (interface{}, error)`: similar to `GboGetAttr`, treating the BO's attribute value as JSON-encoded

```go
import "github.com/btnguyen2k/consu/reddo"

value, err := bo.GboGetAttrUnmarshalJson("config")
fmt.Printf("Value: %t / Error: %v\n", value, err)
// Value: map[%!t(string=active):true %!t(string=alias):%!t(string=myid) %!t(string=level):%!t(float64=1)] / Error: <nil>
```
