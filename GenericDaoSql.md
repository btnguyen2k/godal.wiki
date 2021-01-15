Applications use `GenericDaoSql` starting point to implement SQL-based DAOs. Use the following guideline to implement [database/sql](https://golang.org/pkg/database/sql/)-based data access layer.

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

A `prom.SqlConnect` instance is needed to provide uderlying access to database server. Out of the box, `prom.SqlConnect` supports SQLite3, MySQL, MSSQL, PostgreSQL and Oracle databases (see https://github.com/btnguyen2k/prom/blob/master/sql.md).

Example:

```go
import (
    "github.com/btnguyen2k/prom"

    _ "github.com/jackc/pgx/v4/stdlib"
)

// convenient function to create prom.SqlConnect instance (for PostgreSQL)
// it is highly recommended to provide a timezone setting (e.g. "Asia/Ho_Chi_Minh")
func createPgsqlConnect(url, timezone string) *prom.SqlConnect {
    timeoutMs := 10000
    var poolOptions *prom.SqlPoolOptions = nil
    driver := "pgx"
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
    sqlConnect.SetDbFlavor(prom.FlavorPgSql)
    return sqlConnect
}

// create new prom.SqlConnect (for PostgreSQL)
url := "postgres://test:test@localhost:5432/test?sslmode=disable&client_encoding=UTF-8&application_name=godal"
timezone := "Asia/Ho_Chi_Minh"
sqlc := createPgsqlConnect(url, timezone)
```

The `prom.SqlConnect` instance can be shared by multiple DAOs.

[Back to top](#top)

## Construct `IRowMapper` instance(s)

`IRowMapper` is used by DAO to transform a database row to `IGenericBo` and vice versa. `godal` provides a ready-to-use `GenericRowMapperSql` implementation that can be used.

Example:

```sql
-- Sample database table for PostgreSQL
CREATE TABLE test_user (
    uid             VARCHAR(32),
    uusername       VARCHAR(64),
    uname           VARCHAR(96),
    uversion        INT,
    uactived        INT,
    PRIMARY KEY (uid)
)
```

```go
import (
    "github.com/btnguyen2k/godal/sql"
)

const (
    tableUser = "test_user"

    // table columns
    colUserId       = "uid"
    colUserUsername = "uusername"
    colUserName     = "uname"
    colUserVersion  = "uversion"
    colUserActived  = "uactived"

    // BO fields
    fieldUserId       = "id"
    fieldUserUsername = "username"
    fieldUserName     = "name"
    fieldUserVersion  = "version"
    fieldUserActived  = "actived"
)

rowMapper := &sql.GenericRowMapperSql{
    // it is a good idea to normalize table column names and BO field names
    // in this case, we use "lower case transformation" rule to normalize table column and BO field names
    NameTransformation: sql.NameTransfLowerCase,
    GboFieldToColNameTranslator: map[string]map[string]interface{}{
        // {generic bo field -> database table column} mapping for tableUser
        tableUser: {
            fieldUserId:       colUserId,
            fieldUserUsername: colUserUsername,
            fieldUserName:     colUserName,
            fieldUserVersion:  colUserVersion,
            fieldUserActived:  colUserActived,
        },
        // mapping for other tables
    },
    ColNameToGboFieldTranslator: map[string]map[string]interface{}{
        // {database table column -> generic bo field} mapping for tableUser
        tableUser: {
            colUserId:       fieldUserId,
            colUserUsername: fieldUserUsername,
            colUserName:     fieldUserName,
            colUserVersion:  fieldUserVersion,
            colUserActived:  fieldUserActived,
        },
        // mapping for other tables
    },
    ColumnsListMap: map[string][]string{
        // all database table columns of tableUser
        tableUser: {colUserId, colUserUsername, colUserName, colUserVersion, colUserActived},

        // ...other tables
    },
}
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
    "github.com/btnguyen2k/godal/sql"
    "github.com/btnguyen2k/prom"
)

const (
    tableUser   = "test_user"
    colUserId   = "uid"
    fieldUserId = "id"
)

type MyGenericDaoSql struct {
    sql.IGenericDaoSql
}

// GdaoCreateFilter implements godal.IGenericDao.GdaoCreateFilter
func (dao *MyGenericDaoSql) GdaoCreateFilter(tableName string, bo godal.IGenericBo) interface{} {
    if tableName == tableUser {
        // should match all primary keys
        return map[string]interface{}{
            colUserId: bo.GboGetAttrUnsafe(fieldUserId, reddo.TypeString),
        }
    }

    // primary key filtering for other database tables
    // ...

    return nil
}

// convenient function to create MyGenericDaoSql instance
func createMyGenericDaoSql(sqlc *prom.SqlConnect, rowMapper godal.IRowMapper) godal.IGenericDao {
    dao := &MyGenericDaoSql{}
    dao.IGenericDaoSql = sql.NewGenericDaoSql(sqlc, godal.NewAbstractGenericDao(dao))
    dao.SetRowMapper(rowMapper)
    dao.SetSqlFlavor(sqlc.GetDbFlavor()) // DAO's database flavor must sync with SqlConnect
    return dao
}

// create new MyGenericDaoSql
myDao := createMyGenericDaoSql(sqlc, rowMapper)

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
// bo.GboSetAttr("new_field", "a value") // database table structure is pre-defined, adding new field will cause error!
bo.GboSetAttr(fieldUserActived, 0) // convention: 1=true / 0=false
_, err := myDao.GdaoUpdate(tableUser, bo)
fmt.Printf("Updated user [%s]: %e\n", bo.GboToJsonUnsafe(), err)
_, err = myDao.GdaoSave(tableUser, bo)
fmt.Printf("Saved user [%s]: %e\n", bo.GboToJsonUnsafe(), err)
/*
update or save will not set value of "version" column to nil
*/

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
    "github.com/btnguyen2k/godal/sql"
    "github.com/btnguyen2k/prom"
)

const (
    collectionUser    = "test_user"
    fieldUserId       = "id"
    fieldUserUsername = "username"
    fieldUserName     = "name"
    fieldUserVersion  = "version"
    fieldUserActived  = "actived"
)

// convenient function to create UserDaoSql instance
func createUserDaoSql(sqlc *prom.SqlConnect, tableName string, rowMapper godal.IRowMapper) IUserDao {
    dao := &UserDaoSql{tableName: tableName}
    dao.IGenericDaoSql = sql.NewGenericDaoSql(sqlc, godal.NewAbstractGenericDao(dao))
    dao.SetRowMapper(rowMapper)
    dao.SetSqlFlavor(sqlc.GetDbFlavor()) // DAO's database flavor must sync with SqlConnect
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

// UserDaoSql is SQL-implementation of IUserDao
type UserDaoSql struct {
	sql.IGenericDaoSql
	tableName string
}

// GdaoCreateFilter implements godal.IGenericDao.GdaoCreateFilter
func (dao *UserDaoSql) GdaoCreateFilter(_ string, bo godal.IGenericBo) interface{} {
    return map[string]interface{}{
        colUserId: bo.GboGetAttrUnsafe(fieldUserId, reddo.TypeString),
    }
}

// toGbo converts a UserBo to godal.IGenericBo
// (*) it is recommended that DAO provides method to convert BO to IGenericBo
func (dao *UserDaoSql) toGbo(bo *UserBo) godal.IGenericBo {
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
func (dao *UserDaoSql) toBo(gbo godal.IGenericBo) *UserBo {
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
    numRows, err := dao.GdaoCreate(dao.collectionName, dao.toGbo(bo))
    return numRows > 0, err
}

// Get implements IUserDao.Get
func (dao *UserDaoCosmosdb) Get(id string) (*UserBo, error) {
    filterGbo := godal.NewGenericBo()
    filterGbo.GboSetAttr(fieldUserId, id)
    gbo, err := dao.GdaoFetchOne(dao.collectionName, dao.GdaoCreateFilter(dao.collectionName, filterGbo))
    return dao.toBo(gbo), err
}

// Update implements IUserDao.Update
func (dao *UserDaoCosmosdb) Update(bo *UserBo) (bool, error) {
    numRows, err := dao.GdaoUpdate(dao.collectionName, dao.toGbo(bo))
    return numRows > 0, err
}

// Save implements IUserDao.Save
func (dao *UserDaoCosmosdb) Save(bo *UserBo) (bool, error) {
    numRows, err := dao.GdaoSave(dao.collectionName, dao.toGbo(bo))
    return numRows > 0, err
}

// Delete implements IUserDao.Delete
func (dao *UserDaoCosmosdb) Delete(bo *UserBo) (bool, error) {
    numRows, err := dao.GdaoDelete(dao.collectionName, dao.toGbo(bo))
    return numRows > 0, err
}

// create new UserDaoSql
daoUser := createUserSql(sqlc, tableUser, rowMapper)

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
- [GenericDaoCosmosdb](GenericDaoCosmosdb)
