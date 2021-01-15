Instead of implementing [`IGenericBo`](IGenericBo), applications are encouraged to use the ready-to-use implementation: `GenericBo` struct.

- [Create a new BO instance](#create-a-new-bo-instance)
- [Set BO's data](#set-bos-data)
- [Get BO's data](#get-bos-data)

## Create a new BO instance

Use `func NewGenericBo() IGenericBo` to construct new generic BO instance.

Example:

```go
bo := godal.NewGenericBo()
```

[Back to top](#top)

## Set BO's data

`IGenericBo.GboFromJson([]byte) error`: import BO's data from a JSON string.

Example:

```go
js := []byte(`{"name":"a name","num":1,"active":true}`)
bo.GboFromJson(js)
// BO's data is now a map, representing as JSON {"active":true,"name":"a name","num":1}
```

`IGenericBo.GboImportViaJson(interface{}) error`: import BO's data from an external source using JSON transformation.

Example:

```go
src := map[string]interface{}{
    "name": map[string]interface{}{
        "first": "Thanh",
        "last":  "Nguyen",
    },
    "active": true,
}
bo.GboImportViaJson(src)
// BO's data is now a map, representing as JSON {"active":true,"name":{"first":"Thanh","last":"Nguyen"}}

type MyStruct struct {
    Profile map[string]interface{}
    Options map[string]interface{} `json:"-"`
}
mystr := MyStruct{
    Profile: map[string]interface{}{
        "name": map[string]interface{}{
            "first": "Thanh",
            "last":  "Nguyen",
        },
        "active": true,
    },
    Options: map[string]interface{}{
        "work_hours": []int{9, 10, 11, 12, 13, 14, 15, 16},
    },
}
bo.GboImportViaJson(mystr)
// BO's data is now a map, representing as JSON {"Profile":{"active":true,"name":{"first":"Thanh","last":"Nguyen"}}}
```

`IGenericBo.GboSetAttr(string, interface{}) error`: write a value (specified by the second parameter) to an attribute located at "path" (specified by the first parameter).

Example:

```go
js := []byte(`{
    "profile": {
        "name": "Thanh Nguyen",
        "dept_id": 103,
        "start_date": "Tuesday, 19 May 2020, 3:34:05 PM GMT"
    },
    "options": {
        "work_hours": [9,10,11,12,13,14,15,16]
    },
    "config": "{\"active\":true, \"level\":1, \"alias\":\"myid\"}"
}`)
bo.GboImportViaJson(js)

bo.GboSetAttr("profile.dept_id", "123")
// profile.dept_id's value is now "123" (type also changes from number to string)

bo.GboSetAttr("options.ot_allowed", true)
// new leaf node is created at options.ot_allowed

bo.GboSetAttr("profile", nil)
// if the supplied value is nil, the specified node is deleted

bo.GboSetAttr("a.b[0].c", "a value")
// the whole branch is created as {a:{b:[{c:"a value"}]}}

bo.GboSetAttr("options.work_hours[]", "a value")
// options.work_hours is appended with "a value", becomes [9, 10, 11, 12, 13, 14, 15, 16, "a value"]
```

> `GenericBo` uses `consu/semita` package internally and the "path" follows `consu/semita` syntax. Learn more on [`consu/semita` web site](https://github.com/btnguyen2k/consu/tree/master/semita).

[Back to top](#top)

## Get BO's data

Assuming BO's data is represented as the following JSON:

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
    "config": "{\"active\":true, \"level\":1, \"alias\":\"myid\"}"
}
```

`IGenericBo.GboGetAttr(string, reflect.Type) (interface{}, error)`: read an attribute located at "path" (specified by the first parameter) and return its value converted to specified type.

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

`IGenericBo.GboGetAttrUnsafe(string, reflect.Type) interface{}`: same as `GboGetAttr` but ignoring error.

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

`IGenericBo.GboGetAttrUnmarshalJson(string) (interface{}, error)`: similar to `GboGetAttr`, treating the BO's attribute value as JSON-encoded

```go
value, err := bo.GboGetAttrUnmarshalJson("config")
fmt.Printf("Value: %t / Error: %v\n", value, err)
// Value: map[%!t(string=active):true %!t(string=alias):%!t(string=myid) %!t(string=level):%!t(float64=1)] / Error: <nil>
```

`IGenericBo.GboGetTimeWithLayout(path, layout string) (time.Time, error)`: read an attribute located at "path" and return its value converted to `time.Time` using the specified "layout".

Example:

```go
layout := "Monday, 02 Jan 2006, 3:04:05 PM MST"
value, err := bo.GboGetTimeWithLayout("profile.start_date", layout)
fmt.Printf("Value: %v / Error: %v\n", value, err)
// Value: 2020-05-19 15:34:05 +0000 GMT / Error: <nil>

value, err := bo.GboGetTimeWithLayout("profile.name", layout)
fmt.Printf("Value: %v / Error: %v\n", value, err)
// Value: 0001-01-01 00:00:00 +0000 UTC / Error: parsing time "Thanh Nguyen" as "Monday, 02 Jan 2006, 3:04:05 PM MST": cannot parse "Thanh Nguyen" as "Monday"
```

`GboToJson() ([]byte, error)`: serialize BO's data to JSON string.

Example:

```go
js, err := bo.GboToJson()
fmt.Printf("Value: %s / Error: %v\n", js, err)
// Value: {"options":{"work_hours":[9,10,11,12,13,14,15,16]}...} / Error: <nil>
```

`GboToJsonUnsafe() []byte`: same as `GboToJson` but ignoring error

Example:

```go
js := bo.GboToJsonUnsafe()
fmt.Printf("Value: %s\n", js)
// Value: {"options":{"work_hours":[9,10,11,12,13,14,15,16]}...}
```

`GboTransferViaJson(interface{}) error`: copy BO's data to the supplied parameter using JSON transformation. The parameter must be passed as pointer.

Example:

```go
var dest interface{} // or map[string]interface{}
bo.GboTransferViaJson(&dest)
fmt.Printf("Value: %v\n", dest)
// Value: map[config:{"active":true, "level":1, ...

type MyStruct struct {
    Opts map[string]interface{} `json:"options"`
}
var mystr MyStruct
bo.GboTransferViaJson(&mystr)
fmt.Printf("Value: %#v\n", dest)
// Value: main.MyStruct{Opts:map[string]interface {}{"work_hours":[]interface {}{9, 10, 11, 12, 13, 14, 15, 16}}}
```

> `GenericBo` uses `consu/semita` package internally and the "path" follows `consu/semita` syntax. Learn more on [`consu/semita` web site](https://github.com/btnguyen2k/consu/tree/master/semita).

[Back to top](#top)

## Related interfaces & implementations

- [IGenericBo](IGenericBo)
