# Golang Stack

## Database
### [GORM](http://gorm.io/docs/)
ORM (postgres, mysql...)
- "code first"
- Auto-migration

### [SQLBoiler](https://github.com/volatiletech/sqlboiler/)
ORM (postgres, mysql...)
- "database first"
- No Auto-migration
- Better performance than GORM
- Type-safety: firstly needs to generate models from DB

### NoSQL
#### Key Value (usually as cache)
- [Redis](https://redis.io/) - [lib](https://github.com/go-redis/redis)

#### Document
- [DynamoDB](https://aws.amazon.com/dynamodb/) - cloud based from AWS
  - [godynamo](https://github.com/flowup-labs/godynamo) - wrapper around official library
- [Datastore](https://cloud.google.com/datastore/docs/concepts/overview) - cloud based from Google

## HTTP Endpoints
 - [Echo](https://echo.labstack.com/)
 - [GRPC-Gateway](https://github.com/grpc-ecosystem/grpc-gateway)

## Testing
 - [Testify](https://github.com/stretchr/testify)
 - [GoConvey](https://github.com/smartystreets/goconvey)
   - UI
## Tools
- [MMO](https://github.com/flowup/mmo)
  - used for orchestration
  - gRPC service plugin (protobuf)
  - gRPC HTTP gateway plugin
  - Swagger plugin
  - Angular API client plugin