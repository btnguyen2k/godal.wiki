Applications use `GenericDaoCosmosdb` (under package `cosmosdbsql`) as starting point to implement [Azure Cosmos DB](https://docs.microsoft.com/en-us/azure/cosmos-db/) based DAOs in `database/sql`-style.

**Scenario: No custom BO**

_In this scenario application does not create any custom BO. Instead, it uses [`IGenericBo`](IGenericBo) as generic BO:_

- [Construct a `prom.SqlConnect` instance](#construct-a-promsqlconnect-instance)
- [Construct `IRowMapper` instance(s)](#construct-irowmapper-instances)
- [Define DAO struct](#define-dao-struct-no-custom-bo)

**Scenario: Custom BO**

_In this scenario application uses its own custom BOs intead of using [`IGenericBo`](IGenericBo):_

- [Construct a `prom.SqlConnect` instance](#construct-a-promsqlconnect-instance)
- [Construct `IRowMapper` instance(s)](#construct-irowmapper-instances)
- [Define custom BO structs](#define-custom-bo-structs)
- [Define & Implement DAOs](#define--implement-daos-use-custom-bo)

## Construct a `prom.SqlConnect` instance

A `prom.SqlConnect` instance is needed to provide uderlying access to database server. Out of the box, `prom.SqlConnect` supports Azure Cosmos DB's SQL API via [btnguyen2k/gocosmos](https://github.com/btnguyen2k/gocosmos) driver (see https://github.com/btnguyen2k/prom/blob/master/sql.md).

Example:

```go
import (
    "github.com/btnguyen2k/prom"

    _ "github.com/btnguyen2k/gocosmos"
)

// convenient function to create prom.SqlConnect instance (for Azure Cosmos DB)
// it is highly recommended to provide a timezone setting (e.g. "Asia/Ho_Chi_Minh")
func createCosmosdbConnect(url, timezone string) *prom.SqlConnect {
    timeoutMs := 10000
    var poolOptions *prom.SqlPoolOptions = nil
    driver := "gocosmos"
    sqlConnect, err := prom.NewSqlConnect(driver, url, timeoutMs, poolOptions)
    if err != nil {
        panic(err)
    }
    if timezone == "" {
        timezone = "UTC"
    }
    loc, err := time.LoadLocation(timezone)
    if loc != nil && err == nil {
        sqlConnect.SetLocation(loc)
    }
    sqlConnect.SetDbFlavor(prom.FlavorCosmosdb)
    return sqlConnect
}

// create new prom.SqlConnect (for Azure Cosmos DB)
url := "AccountEndpoint=<endpoint-url>;AccountKey=<account-key>"
timezone := "Asia/Ho_Chi_Minh"
sqlc := createCosmosdbConnect(url, timezone)
```

The `prom.SqlConnect` instance can be shared by multiple DAOs.

> See [btnguyen2k/gocosmos](https://github.com/btnguyen2k/gocosmos) for details of Auzre Cosmos DB's connection string.

[Back to top](#top)

## Construct `IRowMapper` instance(s)

`IRowMapper` is used by DAO to transform a database row to `IGenericBo` and vice versa. `godal` provides a ready-to-use `GenericRowMapperCosmosdb` implementation that can be used.

Example:

```go
import (
    "github.com/btnguyen2k/godal/cosmosdbsql"
)

const (
    tableUser = "test_user"

    // BO fields: since CosmosDB is NoSQL, we can use BO fields as column names
    fieldPk           = "id" // the most important field/column is the partition key,
                             // we can just use the "id" field as partition key
    fieldUserId       = "id"
    fieldUserUsername = "username"
    fieldUserName     = "name"
    fieldUserVersion  = "version"
    fieldUserActived  = "actived"
)

rowMapper := &cosmosdbsql.GenericRowMapperCosmosdb{}
```

[Back to top](#top)

## Define DAO struct (no custom BO)

>- In this scenario application does not create any custom BO. Instead, it uses [`IGenericBo`](IGenericBo) as generic BO.
>- The DAO struct extends `IGenericDaoSql` and implements function `GdaoCreateFilter`.

Example:

```go
import (
    "github.com/btnguyen2k/consu/reddo"
    "github.com/btnguyen2k/godal"
    "github.com/btnguyen2k/godal/cosmosdbsql"
    "github.com/btnguyen2k/godal/sql"
    "github.com/btnguyen2k/prom"
)

const (
    tableUser = "test_user"

    // BO fields: since CosmosDB is NoSQL, we can use BO fields as column names
    fieldPk           = "id" // the most important field/column is the partition key,
                             // we can just use the "id" field as partition key
    fieldUserId       = "id"
)

type MyGenericDaoCosmosdb struct {
    sql.IGenericDaoSql
}

// GdaoCreateFilter implements godal.IGenericDao.GdaoCreateFilter
func (dao *fieldUserId) GdaoCreateFilter(tableName string, bo godal.IGenericBo) interface{} {
    if tableName == tableUser {
        // should match the "id" field
        return map[string]interface{}{
            fieldUserId: bo.GboGetAttrUnsafe(fieldUserId, reddo.TypeString),
        }
    }

    // "id" filtering for other database tables
    // ...

    return nil
}

// convenient function to create MyGenericDaoCosmosdb instance
func createMyGenericDaoCosmosdb(sqlc *prom.SqlConnect, rowMapper godal.IRowMapper) *IGenericDao {
    dao := &MyGenericDaoDynamodb{}
    inner := cosmosdbsql.NewGenericDaoCosmosdb(sqlc, godal.NewAbstractGenericDao(dao))
	inner.CosmosSetIdGboMapPath(map[string]string{"*": fieldUserId})
    dao.IGenericDaoSql = inner
    dao.SetRowMapper(rowMapper)
    dao.SetSqlFlavor(prom.FlavorCosmosdb)
    return dao
}

// create new MyGenericDaoCosmosdb
myDao := createMyGenericDaoCosmosdb(sqlc, rowMapper)

// Create
bo := godal.NewGenericBo()
bo.GboSetAttr(fieldUserId, "1")
bo.GboSetAttr(fieldUserUsername, "btnguyen2k")
bo.GboSetAttr(fieldUserName, "Nguyễn Bá Thành")
bo.GboSetAttr(fieldUserVersion, time.Now().Unix())
bo.GboSetAttr(fieldUserActived, 1) // convention: 1=true / 0=false
_, err := myDao.GdaoCreate(tableUser, bo)
fmt.Printf("Creating user [%s]...: %e\n", bo.GboToJsonUnsafe(), err)

// Read
filterBo := godal.NewGenericBo()
filterBo.GboSetAttr(fieldUserId, "1") // use "field" here for filtering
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
    "github.com/btnguyen2k/godal/cosmosdbsql"
    "github.com/btnguyen2k/godal/sql"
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

// convenient function to create UserDaoCosmosdb instance
func createUserDaoCosmosdb(sqlc *prom.SqlConnect, tableName string, rowMapper godal.IRowMapper) IUserDao {
    dao := &UserDaoCosmosdb{tableName: tableName}
    inner := cosmosdbsql.NewGenericDaoCosmosdb(sqlc, godal.NewAbstractGenericDao(dao))
	inner.CosmosSetIdGboMapPath(map[string]string{"*": fieldUserId})
    dao.IGenericDaoSql = inner
    dao.SetRowMapper(rowMapper)
    dao.SetSqlFlavor(prom.FlavorCosmosdb)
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

// UserDaoCosmosdb is Azure Cosmos DB implementation of IUserDao
type UserDaoCosmosdb struct {
	sql.IGenericDaoSql
	tableName string
}

// GdaoCreateFilter implements godal.IGenericDao.GdaoCreateFilter
func (dao *UserDaoCosmosdb) GdaoCreateFilter(_ string, bo godal.IGenericBo) interface{} {
    return map[string]interface{}{
        fieldUserId: bo.GboGetAttrUnsafe(fieldUserId, reddo.TypeString),
    }
}

// toGbo converts a UserBo to godal.IGenericBo
// (*) it is recommended that DAO provides method to convert BO to IGenericBo
func (dao *UserDaoCosmosdb) toGbo(bo *UserBo) godal.IGenericBo {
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
func (dao *UserDaoCosmosdb) toBo(gbo godal.IGenericBo) *UserBo {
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
func (dao *UserDaoCosmosdb) Create(bo *UserBo) (bool, error) {
    numRows, err := dao.GdaoCreate(dao.tableName, dao.toGbo(bo))
    return numRows > 0, err
}

// Get implements IUserDao.Get
func (dao *UserDaoCosmosdb) Get(id string) (*UserBo, error) {
    filterGbo := godal.NewGenericBo()
    filterGbo.GboSetAttr(fieldUserId, id)
    gbo, err := dao.GdaoFetchOne(dao.tableName, dao.GdaoCreateFilter(dao.tableName, filterGbo))
    return dao.toBo(gbo), err
}

// Update implements IUserDao.Update
func (dao *UserDaoCosmosdb) Update(bo *UserBo) (bool, error) {
    numRows, err := dao.GdaoUpdate(dao.tableName, dao.toGbo(bo))
    return numRows > 0, err
}

// Save implements IUserDao.Save
func (dao *UserDaoCosmosdb) Save(bo *UserBo) (bool, error) {
    numRows, err := dao.GdaoSave(dao.tableName, dao.toGbo(bo))
    return numRows > 0, err
}

// Delete implements IUserDao.Delete
func (dao *UserDaoCosmosdb) Delete(bo *UserBo) (bool, error) {
    numRows, err := dao.GdaoDelete(dao.tableName, dao.toGbo(bo))
    return numRows > 0, err
}

// create new UserDaoCosmosdb instance
daoUser := createUserDaoCosmosdb(sqlc, tableUser, rowMapper)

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
- [GenericDaoSql](GenericDaoSql)
