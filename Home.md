# Introduction

`godal` is a Go library that can be used as a framework to implement application's data access layer (DAL)
or as an out-of-the-box generic DAL.

## Content

Interfaces:
- [Business object (BO)](#interface-business-object)
- [Data access object (DAO)](#interface-data-access-object)
- [Row mapper](#interface-row-mapper)

Implementations:
- [Generic BO](#implementation-generic-bo)
- Row mappers:
  - //TODO
- Generic DAOs
  - //TODO

## Interface: Business object

`godal` defines an interface of a generic BO as `type IGenericBo interface`. The interface assumes BO's data is stored in a hierarchy structure. A BO's attribute value is at the leaf node, and located via a 'path', for example `options.workhour[0].value`.

`IGenericBo` interface offers functions to get/set BO's attribute values in hierarchy manner as well as functions to export/import BO's data to/from JSON.

See [IGenericBo page](IGenericBo.md) for detail specification.

## Interface: Data access object

A generic DAO interface is defined as `type IGenericDao interface`. This interface offers CRUD functions persist/load BO to/from storage.

## Interface: Row mapper

Row mapper is used to transform a database row to `IGenericBo` and vice versa. `godal` defines row mapper interface as `type IRowMapper interface`.

## Implementation: Generic BO
