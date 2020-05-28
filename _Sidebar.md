[Home](Home)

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
