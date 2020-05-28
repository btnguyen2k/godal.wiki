Use the following guideline to implement data access layer for [AWS DynamoDB](https://aws.amazon.com/dynamodb/).

**No custom BO, use [`IGenericBo`](IGenericBo) as generic interface**

- [Construct a `prom.AwsDynamodbConnect` instance](#construct-a-promawsdynamodbconnect-instance)
- [Construct `IRowMapper` instance(s)](#construct-irowmapper-instances)
- Define a DAO struct extending `GenericDaoDynamodb`, implement `IGenericDao.GdaoCreateFilter(tableName string, bo godal.IGenericBo) interface{}`

**Custom BO**

- Construct a `prom.AwsDynamodbConnect`
- Construct [`IRowMapper`](IRowMapper) instance(s) to transform database row to `IGenericBo`
- Define BO structs
- Define a DAO struct extending `GenericDaoDynamodb`, implement `IGenericDao.GdaoCreateFilter(tableName string, bo godal.IGenericBo) interface{}`

## Construct a `prom.AwsDynamodbConnect` instance

A `prom.AwsDynamodbConnect` instance is needed to provide uderlying access to [AWS DynamoDB](https://aws.amazon.com/dynamodb/) APIs.

Example:

```go
import (
    "github.com/aws/aws-sdk-go/aws"
    "github.com/aws/aws-sdk-go/aws/credentials"
    "github.com/btnguyen2k/prom"
)

func createAwsDynamodbConnect(region string) *prom.AwsDynamodbConnect {
    // AWS credentials are provided via environment variables
    cfg := &aws.Config{
        Region:      aws.String(region),
        Credentials: credentials.NewEnvCredentials(),
    }
    timeoutMs := 10000
    adc, err := prom.NewAwsDynamodbConnect(cfg, nil, nil, timeoutMs)
    if err != nil {
        panic(err)
    }
    return adc
}

// create new prom.AwsDynamodbConnect connecting to SouthEast region
adc := createAwsDynamodbConnect("ap-southeast-1")
```

The `prom.AwsDynamodbConnect` instance can be shared by multiple DAOs.

[Back to top](#top)

## Construct `IRowMapper` instance(s)

`IRowMapper` is used by DAO to transform a database row to `IGenericBo` and vice versa.

>- `IRowMapper.ColumnsList(tableName string) []string` must return a list containing all primary keys of the specific table.
>- A shared `IRowMapper` instance can be used.

Example:

```go
import (
    "github.com/btnguyen2k/godal/dynamodb"
)

const tableUser = "test_user"
const fieldUserId = "id"

rowMapper := &dynamodb.GenericRowMapperDynamodb{
    ColumnsListMap: map[string][]string{
        tableUser: {fieldUserId}, // primary keys of tableUser
        // column lists for other database tables
    },
}
```

[Back to top](#top)

## Define DAO struct

(Use `IGenericBo`, no custom BO) The DAO struct extends `GenericDaoDynamodb` and implements function `GdaoCreateFilter`.

Example:

```go
import (
    "github.com/btnguyen2k/consu/reddo"
    "github.com/btnguyen2k/godal"
    "github.com/btnguyen2k/godal/dynamodb"
    "github.com/btnguyen2k/prom"
)

const (
    tableUser         = "test_user"
    fieldUserId       = "id"
    fieldUserUsername = "username"
    fieldUserName     = "name"
    fieldUserVersion  = "version"
    fieldUserActived  = "actived"
)

type MyGenericDaoDynamodb struct {
    *dynamodb.GenericDaoDynamodb
}

// GdaoCreateFilter implements godal.IGenericDao.GdaoCreateFilter
func (dao *MyGenericDaoDynamodb) GdaoCreateFilter(tableName string, bo godal.IGenericBo) interface{} {
    if tableName == tableUser {
        return map[string]interface{}{
            fieldUserId: bo.GboGetAttrUnsafe(fieldUserId, reddo.TypeString),
        }
    }

    // primary key filtering for other database tables
    // ...

    return nil
}

func createMyGenericDaoDynamodb(adc *prom.AwsDynamodbConnect, rowMapper godal.IRowMapper) *MyGenericDaoDynamodb {
    dao := &MyGenericDaoDynamodb{}
    dao.GenericDaoDynamodb = dynamodb.NewGenericDaoDynamodb(adc, godal.NewAbstractGenericDao(dao))
    dao.SetRowMapper(rowMapper)
    return dao
}

// create new MyGenericDaoDynamodb instance
myDao := createMyGenericDaoDynamodb(adc, rowMapper)

// Create
bo := godal.NewGenericBo()
bo.GboSetAttr(fieldUserId, "1")
bo.GboSetAttr(fieldUserUsername, "btnguyen2k")
bo.GboSetAttr(fieldUserName, "Nguyễn Bá Thành")
bo.GboSetAttr(fieldUserVersion, time.Now().Unix())
bo.GboSetAttr(fieldUserActived, true)
numRows, err := myDao.GdaoCreate(tableUser, bo)
fmt.Printf("Creating user [%s]...: %e\n", bo.GboToJsonUnsafe(), err)

// Read
filterBo := godal.NewGenericBo()
filterBo.GboSetAttr(fieldUserId, "1")
readBo, err := myDao.GdaoFetchOne(tableUser, myDao.GdaoCreateFilter(tableUser, filterBo))
fmt.Printf("Fetched user [%s]: %e\n", readBo.GboToJsonUnsafe(), err)

// Update
bo.GboSetAttr(fieldUserVersion, nil)   // update operation does _not_ remove field, e.g. field "version" unchanged
bo.GboSetAttr("new_field", "a value")  // field "new_field" is added
bo.GboSetAttr(fieldUserActived, false) // existing field "actived" is updated
_, err := myDao.GdaoUpdate(tableUser, bo)
fmt.Printf("Updated user [%s]: %e\n", bo.GboToJsonUnsafe(), err)

// Delete
_, err := myDao.GdaoDelete(tableUser, bo)
fmt.Printf("Deleted user [%s]: %e\n", bo.GboToJsonUnsafe(), err)
```

## (Use custom BOs) Define BO structs

Example:

```go
type UserBo struct {
    Id       string `json:"id"`
    Username string `json:"username"`
    Name     string `json:"name"`
    Version  int    `json:"version"`
    Actived  bool   `json:"actived"`
}

// other BO structs
```
