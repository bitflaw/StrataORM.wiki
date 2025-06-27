# StrataORM

This is ORM built on C++20 that is inspired by Django's ORM, built to support multiple database engines.
**Strata** provides an easy-to-use, intuitive API to interact with databases.
As of now, it only supports PostgreSQL but plans to add support for more database engines are in mind.

## Contents
- [Getting Started](https://github.com/bitflaw/StrataORM/blob/master/README.md)
- [Data Type Classes](Datatypes)
- [Model Definitions](Model Definitions)
- [Migrations and Tracking Changes](Migrations)
- [Insertion of Data](Data Inserts)
- [Querying Data](Querying)

---

>[!Warning]
> - This library is still under ACTIVE development and should not be considered stable!
>
> - This library depends on a feature from libpqxx that is only available on the latest development version(not released yet).
> Options are to build from source or wait for the upcoming [```8.0```](https://github.com/jtv/libpqxx/pull/914) release.
