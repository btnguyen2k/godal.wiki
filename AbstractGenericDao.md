Abstract implementation of [`IGenericDao`](IGenericDao).

Application may wish to use one of more concrete implementations as starting point instead of using `AbstractGenericDao`:

- [GenericDaoCosmosdb](GenericDaoCosmosdb): [Azure Cosmos DB](https://docs.microsoft.com/en-us/azure/cosmos-db/) implementation of [IGenericDao](IGenericDao).
- [GenericDaoDynamodb](GenericDaoDynamodb): [AWS DynamoDB](https://aws.amazon.com/dynamodb/) implementation of [IGenericDao](IGenericDao).
- [GenericDaoMongo](GenericDaoMongo): [MongoDB](https://www.mongodb.com/) implementation of [IGenericDao](IGenericDao).
- [GenericDaoSql](GenericDaoSql): [database/sql](https://golang.org/pkg/database/sql/) implementation of [IGenericDao](IGenericDao).
