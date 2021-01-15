`godal` defines an interface of a generic DAO as `type IGenericDao interface`. This interface offers CRUD functions to persist/load BO to/from storage.

## Interface functions

**Create/Update**

- `IGenericDao.GdaoCreate(string, IGenericBo) (int, error)`: persist one BO to database store (specified by the 1st parameter) and return the number of saved items.
    - If the BO already existed, this function does not modify the existing one and should return `(0, GdaoErrorDuplicatedEntry)`.
- `IGenericDao.GdaoUpdate(string, IGenericBo) (int, error)`: update one existing BO and return the number of updated items.
    - If the BO does not exist, this function does not create new BO and should return `(0, nil)`.
    - If update causes data integrity violation, this function should return `(0, GdaoErrorDuplicatedEntry)`.
- `IGenericDao.GdaoSave(string, IGenericBo) (int, error)`: persist one BO to database store (specified by the 1st parameter) and return the number of saved items.
    - If the BO already existed, this function replace the existing one; otherwise new BO is created.
    - If data integrity violation occurs, this function should return `(0, GdaoErrorDuplicatedEntry)`.

**Read**

- `IGenericDao.GdaoFetchOne(string, interface{}) (IGenericBo, error)`: fetch one BO from database store (specified by the 1st parameter).
    - The 2nd parameter is a filter object used to match the result BO, it should match _exactly one_ BO.
    - If there are more than one BO matching the filter, only the first one is returned.
- `IGenericDao.GdaoFetchMany(string, interface{}, interface{}, startOffset, numItems int) ([]IGenericBo, error)`: fetch many BOs from database store (specified by the 1st parameter) and return them as a list.
    - The 2nd parameter is a filter object used to match the BOs.
    - The 3rd parameter is a sorting object used to specify order of the result BOs.
    - `startOffset` (`0`-based) and `numItems` are for paging. `numItems <= 0` means no limit. Be noted that some databases do not support `startOffset` nor paging at all.

**Delete**

- `IGenericDao.GdaoDelete(string, IGenericBo) (int, error)`: remove the specified BO from database store (specified by the 1st parameter) and return the number of effected items.
    - Upon successful call, this function returns `1` if the BO is removed, and `0` if the BO does not exist.
- `IGenericDao.GdaoDeleteMany(string, interface{}) (int, error)`: remove many BOs from database store (specified by the 1st parameter) at once and return the number of effected items.
    - The 2nd parameter is a filter object used to match the BOs for removal.
    - Upon successful call, this function may return `0` if no BO matches the filter.

**Filter**

- `IGenericDao.GdaoCreateFilter(string, IGenericBo) interface{}`: create a filter object to match _exactly one_ specific BO.
    - The filter object created by this function an be used as parameter for function `GdaoFetchOne`. 
    - The 1st parameter is the database store id.

## Implementations

`godal` offers several implementations that can be used as starting point to implement data access layer.

- [AbstractGenericDao](AbstractGenericDao): abstract implementation of [IGenericDao](IGenericDao).
- [GenericDaoCosmosdb](GenericDaoCosmosdb): [Azure Cosmos DB](https://docs.microsoft.com/en-us/azure/cosmos-db/) implementation of [IGenericDao](IGenericDao).
- [GenericDaoDynamodb](GenericDaoDynamodb): [AWS DynamoDB](https://aws.amazon.com/dynamodb/) implementation of [IGenericDao](IGenericDao).
- [GenericDaoMongo](GenericDaoMongo): [MongoDB](https://www.mongodb.com/) implementation of [IGenericDao](IGenericDao).
- [GenericDaoSql](GenericDaoSql): [database/sql](https://golang.org/pkg/database/sql/) implementation of [IGenericDao](IGenericDao).

## Related interfaces & implementations

- [IGenericBo](IGenericBo)
- [IRowMapper](IRowMapper)
- [AbstractGenericDao](AbstractGenericDao)
