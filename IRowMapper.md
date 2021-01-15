Row mapper is used to transform a database row to `IGenericBo` and vice versa. `godal` defines row mapper interface as:

```go
type IRowMapper interface {
    // ToRow transforms a IGenericBo to a row data suitable for persisting to database store.
    ToRow(storageId string, bo IGenericBo) (interface{}, error)

    // ToBo transforms a database row to IGenericBo.
    ToBo(storageId string, row interface{}) (IGenericBo, error)

    // ColumnsList returns list of a column names corresponding to a database store.
    ColumnsList(storageId string) []string
}
```

## Related interfaces & implementations

- [IGenericBo](IGenericBo)
- [IGenericDao](IGenericDao)
- [GenericRowMapperCosmosdb](GenericDaoCosmosdb#construct-irowmapper-instances)
- [GenericRowMapperDynamodb](GenericDaoDynamodb#construct-irowmapper-instances)
- [GenericRowMapperMongo](GenericDaoMongo#construct-irowmapper-instances)
- [GenericRowMapperSql](GenericDaoSql#construct-irowmapper-instances)
