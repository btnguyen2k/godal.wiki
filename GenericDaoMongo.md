Use the following guideline to implement data access layer for [MongoDB](https://www.mongodb.com/).

**Scenario: No custom BO**

_In this scenario application does not create any custom BO. Insteads, it uses [`IGenericBo`](IGenericBo) as generic BO:_

- [Construct a `prom.MongoConnect` instance](#construct-a-prommongoconnect-instance)
- [Construct `IRowMapper` instance(s)](#construct-irowmapper-instances)
- [Define DAO struct](#define-dao-struct-no-custom-bo)

**Scenario: Custom BO**

_In this scenario application uses its own custom BOs intead of using [`IGenericBo`](IGenericBo):_

- [Construct a `prom.MongoConnect` instance](#construct-a-prommongoconnect-instance)
- [Construct `IRowMapper` instance(s)](#construct-irowmapper-instances)
- [Define custom BO structs](#define-custom-bo-structs)
- [Define & Implement DAOs](#define--implement-daos-use-custom-bo)

## Construct a `prom.MongoConnect` instance

A `prom.MongoConnect` instance is needed to provide uderlying access to [MongoDB](https://www.mongodb.com/) database server.

Example:

```go
import (
    "github.com/btnguyen2k/prom"
)

// convenient function to create prom.MongoConnect instance
func createMongoConnect(url, db string) *prom.MongoConnect {
    timeoutMs := 10000
    mgc, err := prom.NewMongoConnect(url, db, timeoutMs)
    if err != nil {
        panic(err)
    }
    return mgc
}

// create new prom.MongoConnect
mgc := createMongoConnect("mongodb://test:test@localhost:27017/test","test")
```

The `prom.MongoConnect` instance can be shared by multiple DAOs.

[Back to top](#top)

## Construct `IRowMapper` instance(s)

`IRowMapper` is used by DAO to transform a database row to `IGenericBo` and vice versa.

>- `godal` provides an out-of-the-box `GenericRowMapperMongo` implementation that can be used.

Example:

```go
import (
    "github.com/btnguyen2k/godal/mongo"
)

rowMapper := &mongo.GenericRowMapperMongo{}
// or rowMapper := mongo.GenericRowMapperMongoInstance
```

[Back to top](#top)

## Define DAO struct (no custom BO)

>- In this scenario application does not create any custom BO. Insteads, it uses [`IGenericBo`](IGenericBo) as generic BO.
>- The DAO struct extends `GenericDaoMongo` and implements function `GdaoCreateFilter`.

Example:

```go
import (
    "github.com/btnguyen2k/consu/reddo"
    "github.com/btnguyen2k/godal"
    "github.com/btnguyen2k/godal/mongo"
    "github.com/btnguyen2k/prom"
)

const (
    collectionUser    = "test_user"
    fieldUserId       = "_id"
    fieldUserUsername = "username"
    fieldUserName     = "name"
    fieldUserVersion  = "version"
    fieldUserActived  = "actived"
)

type MyGenericDaoMongo struct {
    *mongo.GenericDaoMongo
}

// GdaoCreateFilter implements godal.IGenericDao.GdaoCreateFilter
func (dao *MyGenericDaoMongo) GdaoCreateFilter(collectionName string, bo godal.IGenericBo) interface{} {
    if collectionName == collectionUser {
        // should match row id or unique index
        return map[string]interface{}{
            fieldUserId: bo.GboGetAttrUnsafe(fieldUserId, reddo.TypeString),
        }
    }

    // id/unique index filtering for other collections
    // ...

    return nil
}

// convenient function to create MyGenericDaoMongo instance
func createMyGenericDaoMongo(mgc *prom.MongoConnect, rowMapper godal.IRowMapper) godal.IGenericDao {
    dao := &MyGenericDaoMongo{}
    dao.GenericDaoMongo = mongo.NewGenericDaoMongo(mgc, godal.NewAbstractGenericDao(dao))
    dao.SetRowMapper(rowMapper)
    return dao
}

// create new MyGenericDaoMongo instance
myDao := createMyGenericDaoMongo(mgc, rowMapper)

// Create
bo := godal.NewGenericBo()
bo.GboSetAttr(fieldUserId, "1")
bo.GboSetAttr(fieldUserUsername, "btnguyen2k")
bo.GboSetAttr(fieldUserName, "Nguyễn Bá Thành")
bo.GboSetAttr(fieldUserVersion, time.Now().Unix())
bo.GboSetAttr(fieldUserActived, true)
_, err := myDao.GdaoCreate(collectionUser, bo)
fmt.Printf("Creating user [%s]...: %e\n", bo.GboToJsonUnsafe(), err)

// Read
filterBo := godal.NewGenericBo()
filterBo.GboSetAttr(fieldUserId, "1")
readBo, err := myDao.GdaoFetchOne(collectionUser, myDao.GdaoCreateFilter(collectionUser, filterBo))
fmt.Printf("Fetched user [%s]: %e\n", readBo.GboToJsonUnsafe(), err)

// Update
bo.GboSetAttr(fieldUserVersion, nil)
bo.GboSetAttr("new_field", "a value")
bo.GboSetAttr(fieldUserActived, false)
/*
update will create new field "new_field",
and update value of existing field "actived",
and also remove field "version"
*/
_, err := myDao.GdaoUpdate(collectionUser, bo)
fmt.Printf("Updated user [%s]: %e\n", bo.GboToJsonUnsafe(), err)
/*
save will create new field "new_field",
and update value of existing field "actived",
and also remove field "version"
*/
_, err = myDao.GdaoSave(collectionUser, bo)
fmt.Printf("Saved user [%s]: %e\n", bo.GboToJsonUnsafe(), err)

// Delete
_, err := myDao.GdaoDelete(collectionUser, bo)
fmt.Printf("Deleted user [%s]: %e\n", bo.GboToJsonUnsafe(), err)
```

[Back to top](#top)

## Define custom BO structs

Example:

```go
// UserBo is a custom BO that encapsulates an application user object
type UserBo struct {
    Id       string `json:"_id"`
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
    "github.com/btnguyen2k/godal/mongo"
    "github.com/btnguyen2k/prom"
)

const (
    collectionUser    = "test_user"
    fieldUserId       = "_id"
    fieldUserUsername = "username"
    fieldUserName     = "name"
    fieldUserVersion  = "version"
    fieldUserActived  = "actived"
)

// convenient function to create UserDaoMongo instance
func createUserDaoMongo(mgc *prom.MongoConnect, collectionName string, rowMapper godal.IRowMapper) IUserDao {
    dao := &UserDaoMongo{collectionName: collectionName}
    dao.GenericDaoMongo = mongo.NewGenericDaoMongo(mgc, godal.NewAbstractGenericDao(dao))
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

// UserDaoMongo is MongoDB implementation of IUserDao
type UserDaoMongo struct {
	*mongo.GenericDaoMongo
	collectionName string
}

// GdaoCreateFilter implements godal.IGenericDao.GdaoCreateFilter
func (dao *UserDaoMongo) GdaoCreateFilter(_ string, bo godal.IGenericBo) interface{} {
    return map[string]interface{}{
        fieldUserId: bo.GboGetAttrUnsafe(fieldUserId, reddo.TypeString),
    }
}

// toGbo converts a UserBo to godal.IGenericBo
// (*) it is recommended that DAO provides method to convert BO to IGenericBo
func (dao *UserDaoMongo) toGbo(bo *UserBo) godal.IGenericBo {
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
func (dao *UserDaoMongo) toBo(gbo godal.IGenericBo) *UserBo {
    if gbo == nil {
        return nil
    }
    bo := UserBo{}

    bo.Id = gbo.GboGetAttrUnsafe(fieldUserId, reddo.TypeString).(string)             // assume field "_id" is not nil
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
func (dao *UserDaoMongo) Create(bo *UserBo) (bool, error) {
    numRows, err := dao.GdaoCreate(dao.collectionName, dao.toGbo(bo))
    return numRows > 0, err
}

// Get implements IUserDao.Get
func (dao *UserDaoMongo) Get(id string) (*UserBo, error) {
    filterGbo := godal.NewGenericBo()
    filterGbo.GboSetAttr(fieldUserId, id)
    gbo, err := dao.GdaoFetchOne(dao.collectionName, dao.GdaoCreateFilter(dao.collectionName, filterGbo))
    return dao.toBo(gbo), err
}

// Update implements IUserDao.Update
func (dao *UserDaoMongo) Update(bo *UserBo) (bool, error) {
    numRows, err := dao.GdaoUpdate(dao.collectionName, dao.toGbo(bo))
    return numRows > 0, err
}

// Save implements IUserDao.Save
func (dao *UserDaoMongo) Save(bo *UserBo) (bool, error) {
    numRows, err := dao.GdaoSave(dao.collectionName, dao.toGbo(bo))
    return numRows > 0, err
}

// Delete implements IUserDao.Delete
func (dao *UserDaoMongo) Delete(bo *UserBo) (bool, error) {
    numRows, err := dao.GdaoDelete(dao.collectionName, dao.toGbo(bo))
    return numRows > 0, err
}

// create new UserDaoMongo
daoUser := createUserDaoMongo(mgc, collectionUser, rowMapper)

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
