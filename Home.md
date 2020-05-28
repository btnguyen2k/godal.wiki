`godal` is a Go library that can be used as a framework to implement application's data access layer (DAL)
or as an out-of-the-box generic DAL.

## Content

Interfaces:
- [Business object (BO)](IGenericBo)
- [Data access object (DAO)](IGenericDao)
- [Row mapper](IRowMapper)

Implementations:
- [Generic BO](GenericBo)
- Row mappers:
  - [GenericRowMapperDynamodb](GenericDaoDynamodb#construct-irowmapper-instances)
  - [GenericRowMapperMongo](GenericDaoMongo#construct-irowmapper-instances)
  - [GenericRowMapperSql](GenericDaoSql#construct-irowmapper-instances)
- Generic DAOs:
  - [GenericDaoDynamodb](GenericDaoDynamodb)
  - [GenericDaoMongo](GenericDaoMongo)
  - [GenericDaoSql](GenericDaoSql)
