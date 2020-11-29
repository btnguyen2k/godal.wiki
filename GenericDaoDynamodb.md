Use the following guideline to implement data access layer for [AWS DynamoDB](https://aws.amazon.com/dynamodb/).

**Scenario: No custom BO**

_In this scenario application does not create any custom BO. Insteads, it uses [`IGenericBo`](IGenericBo) as generic BO:_

- [Construct a `prom.AwsDynamodbConnect` instance](#construct-a-promawsdynamodbconnect-instance)
- [Construct `IRowMapper` instance(s)](#construct-irowmapper-instances)
- [Define DAO struct](#define-dao-struct-no-custom-bo)

**Scenario: Custom BO**

_In this scenario application uses its own custom BOs intead of using [`IGenericBo`](IGenericBo):_

- [Construct a `prom.AwsDynamodbConnect` instance](#construct-a-promawsdynamodbconnect-instance)
- [Construct `IRowMapper` instance(s)](#construct-irowmapper-instances)
- [Define custom BO structs](#define-custom-bo-structs)
- [Define & Implement DAOs](#define--implement-daos-use-custom-bo)

## Construct a `prom.AwsDynamodbConnect` instance

A `prom.AwsDynamodbConnect` instance is needed to provide uderlying access to [AWS DynamoDB](https://aws.amazon.com/dynamodb/) APIs.

Example:

```go
import (
    "github.com/aws/aws-sdk-go/aws"
    "github.com/aws/aws-sdk-go/aws/credentials"
    "github.com/btnguyen2k/prom"
)

// convenient function to create prom.AwsDynamodbConnect instance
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

>- `IRowMapper.ColumnsList(tableName string) []string` must return a list containing all primary keys of the specific DynamoDB table.
>- A shared `IRowMapper` instance can be used as long as `IRowMapper.ColumnsList` returns primary keys for the table name supplied via parameter.
>- `godal` provides an out-of-the-box `GenericRowMapperDynamodb` implementation that can be used.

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

## Define DAO struct (no custom BO)

>- In this scenario application does not create any custom BO. Insteads, it uses [`IGenericBo`](IGenericBo) as generic BO.
>- The DAO struct extends `GenericDaoDynamodb` and implements function `GdaoCreateFilter`.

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
        // should match all primary keys
        return map[string]interface{}{
            fieldUserId: bo.GboGetAttrUnsafe(fieldUserId, reddo.TypeString),
        }
    }

    // primary key filtering for other database tables
    // ...

    return nil
}

// convenient function to create MyGenericDaoDynamodb instance
func createMyGenericDaoDynamodb(adc *prom.AwsDynamodbConnect, rowMapper godal.IRowMapper) *IGenericDao {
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
_, err := myDao.GdaoCreate(tableUser, bo)
fmt.Printf("Creating user [%s]...: %e\n", bo.GboToJsonUnsafe(), err)

// Read
filterBo := godal.NewGenericBo()
filterBo.GboSetAttr(fieldUserId, "1")
readBo, err := myDao.GdaoFetchOne(tableUser, myDao.GdaoCreateFilter(tableUser, filterBo))
fmt.Printf("Fetched user [%s]: %e\n", readBo.GboToJsonUnsafe(), err)

// Update
bo.GboSetAttr(fieldUserVersion, nil)
bo.GboSetAttr("new_field", "a value")
bo.GboSetAttr(fieldUserActived, false)
/*
update will create new field "new_field",
and update value of existing field "actived",
but value of field "version" is intact
*/
_, err := myDao.GdaoUpdate(tableUser, bo)
fmt.Printf("Updated user [%s]: %e\n", bo.GboToJsonUnsafe(), err)
/*
save will create new field "new_field",
and update value of existing field "actived",
and also remove field "version"
*/
_, err = myDao.GdaoSave(tableUser, bo)
fmt.Printf("Saved user [%s]: %e\n", bo.GboToJsonUnsafe(), err)

// Delete
_, err := myDao.GdaoDelete(tableUser, bo)
fmt.Printf("Deleted user [%s]: %e\n", bo.GboToJsonUnsafe(), err)
```

[Back to top](#top)

## Define custom BO structs

Example:

```go
// UserBo is a custom BO that encapsulates an application user object
type UserBo struct {
    Id       string `json:"id"`
    Username string `json:"username"`
    Name     string `json:"name"`
    Version  int    `json:"version"`
    Actived  bool   `json:"actived"`
}

// other BO structs
```

[Back to top](#top)

## Define & Implement DAOs (use custom BO)

>- In this scenario application defines its own custom BOs intead of using [`IGenericBo`](IGenericBo).
>- DAO usually works with only one BO. Hence there will be multiple DAOs within an application.
>- (*) It is recommended that DAO has methods to convert BO to IGenericBo and vice versa.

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

// convenient function to create UserDaoDynamodb instance
func createUserDaoDynamodb(adc *prom.AwsDynamodbConnect, tableName string, rowMapper godal.IRowMapper) IUserDao {
    dao := &UserDaoDynamodb{tableName: tableName}
    dao.GenericDaoDynamodb = dynamodb.NewGenericDaoDynamodb(adc, godal.NewAbstractGenericDao(dao))
    dao.SetRowMapper(rowMapper)
    return dao
}

// IUserDao defines interface to access user storage
type IUserDao interface {
    Create(bo *UserBo) (bool, error)
    Get(id string) (*UserBo, error)
    Update(bo *UserBo) (bool, error)
    Save(bo *UserBo) (bool, error)
    Delete(bo *UserBo) (bool, error)
}

// UserDaoDynamodb is AWS DynamoDB implementation of IUserDao
type UserDaoDynamodb struct {
    *dynamodb.GenericDaoDynamodb
    tableName string
}

// GdaoCreateFilter implements godal.IGenericDao.GdaoCreateFilter
func (dao *UserDaoDynamodb) GdaoCreateFilter(_ string, bo godal.IGenericBo) interface{} {
    return map[string]interface{}{
        fieldUserId: bo.GboGetAttrUnsafe(fieldUserId, reddo.TypeString),
    }
}

// toGbo converts a UserBo to godal.IGenericBo
// (*) it is recommended that DAO provides method to convert BO to IGenericBo
func (dao *UserDaoDynamodb) toGbo(bo *UserBo) godal.IGenericBo {
    if bo == nil {
        return nil
    }
    gbo := godal.NewGenericBo()

    gbo.GboSetAttr(fieldUserId, bo.Id)
    gbo.GboSetAttr(fieldUserUsername, bo.Username)
    gbo.GboSetAttr(fieldUserName, bo.Name)
    gbo.GboSetAttr(fieldUserVersion, bo.Version)
    gbo.GboSetAttr(fieldUserActived, bo.Actived)

    // another way
    // js, _ := json.Marshal(bo)
    // gbo.GboFromJson(js)

    return gbo
}

// toBo converts a godal.IGenericBo to UserBo
// (*) it is recommended that DAO provides method to convert IGenericBo to BO
func (dao *UserDaoDynamodb) toBo(gbo godal.IGenericBo) *UserBo {
    if gbo == nil {
        return nil
    }
    bo := UserBo{}

    bo.Id = gbo.GboGetAttrUnsafe(fieldUserId, reddo.TypeString).(string)             // assume field "id" is not nil
    bo.Username = gbo.GboGetAttrUnsafe(fieldUserUsername, reddo.TypeString).(string) // assume field "username" is not nil
    bo.Name = gbo.GboGetAttrUnsafe(fieldUserName, reddo.TypeString).(string)         // assume field "name" is not nil
    bo.Version = int(gbo.GboGetAttrUnsafe(fieldUserVersion, reddo.TypeInt).(int64))  // assume field "version" is not nil
    bo.Actived = gbo.GboGetAttrUnsafe(fieldUserActived, reddo.TypeBool).(bool)       // assume field "actived" is not nil

    // another way
    // if err := json.Unmarshal(gbo.GboToJsonUnsafe(), &bo); err != nil {
    // 	panic(err)
    // }

    return &bo
}

// Create implements IUserDao.Create
func (dao *UserDaoDynamodb) Create(bo *UserBo) (bool, error) {
    numRows, err := dao.GdaoCreate(dao.tableName, dao.toGbo(bo))
    return numRows > 0, err
}

// Get implements IUserDao.Get
func (dao *UserDaoDynamodb) Get(id string) (*UserBo, error) {
    filterGbo := godal.NewGenericBo()
    filterGbo.GboSetAttr(fieldUserId, id)
    gbo, err := dao.GdaoFetchOne(dao.tableName, dao.GdaoCreateFilter(dao.tableName, filterGbo))
    return dao.toBo(gbo), err
}

// Update implements IUserDao.Update
func (dao *UserDaoDynamodb) Update(bo *UserBo) (bool, error) {
    numRows, err := dao.GdaoUpdate(dao.tableName, dao.toGbo(bo))
    return numRows > 0, err
}

// Save implements IUserDao.Save
func (dao *UserDaoDynamodb) Save(bo *UserBo) (bool, error) {
    numRows, err := dao.GdaoSave(dao.tableName, dao.toGbo(bo))
    return numRows > 0, err
}

// Delete implements IUserDao.Delete
func (dao *UserDaoDynamodb) Delete(bo *UserBo) (bool, error) {
    numRows, err := dao.GdaoDelete(dao.tableName, dao.toGbo(bo))
    return numRows > 0, err
}

// create new UserDaoDynamodb instance
daoUser := createUserDaoDynamodb(adc, tableUser, rowMapper)

// Create
bo := &UserBo{
    Id:       "1",
    Username: "btnguyen2k",
    Name:     "Thành Nguyễn",
    Version:  int(time.Now().Unix()),
    Actived:  true,
}
ok, err := daoUser.Create(bo)
fmt.Printf("Creating user [%v]...: %e\n", bo, err)

// Read
user, err := daoUser.Get("1")
fmt.Printf("Fetched user [%v]: %e\n", user, err)

// Update
bo.Version = 103
bo.Actived = false
ok, err := daoUser.Update(bo)
fmt.Printf("Updated user [%v]: %e\n", bo, err)
bo.Version = 301
bo.Username = "thanhn"
ok, err = daoUser.Save(bo)
fmt.Printf("Saved user [%v]: %e\n", bo, err)

// Delete
ok, err := daoUser.Delete(bo)
fmt.Printf("Deleted user [%v]: %e\n", bo, err)
```

[Back to top](#top)

## Related interfaces & implementations

- [IGenericDao](IGenericDao)
- [IRowMapper](IRowMapper)
