`godal` is a Go library that offers a framework to implement application's data access layer (DAL) as well as ready-to-use generic DALs.

## Content

Interfaces:
- [Business object (BO)](IGenericBo)
- [Data access object (DAO)](IGenericDao)
- [Row mapper](IRowMapper)

Implementations:
- [Generic BO](GenericBo)
- Row mappers:
  - [GenericRowMapperCosmosdb](GenericDaoCosmosdb#construct-irowmapper-instances)
  - [GenericRowMapperDynamodb](GenericDaoDynamodb#construct-irowmapper-instances)
  - [GenericRowMapperMongo](GenericDaoMongo#construct-irowmapper-instances)
  - [GenericRowMapperSql](GenericDaoSql#construct-irowmapper-instances)
- Generic DAOs:
  - [GenericDaoCosmosdb](GenericDaoCosmosdb)
  - [GenericDaoDynamodb](GenericDaoDynamodb)
  - [GenericDaoMongo](GenericDaoMongo)
  - [GenericDaoSql](GenericDaoSql)
