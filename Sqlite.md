[![Download](https://api.bintray.com/packages/diogo0liveira/android/sqlite-common/images/download.svg?version=1.0.0) ](https://bintray.com/diogo0liveira/android/sqlite-common/1.0.0/link)
[![Build Status](https://travis-ci.org/diogo0liveira/Laboratory.svg?branch=master)](https://travis-ci.org/diogo0liveira/Laboratory)
[![Codacy Badge](https://api.codacy.com/project/badge/Grade/946f4e34c8a34682902188c905915353)](https://www.codacy.com/app/diogo0liveira/Laboratory?utm_source=github.com&amp;utm_medium=referral&amp;utm_content=diogo0liveira/Laboratory&amp;utm_campaign=Badge_Grade)

DBHelper para "SQLiteOpenHelper" com algumas operações comuns encapsuladas.
```groovy
dependencies {
    implementation 'com.dao.mobile.artifact:sqlite:1.0.0'
}
```
Para melhor entendimento vamos simular a configuração de um aplicativo com os seguinte modelo `User` no banco.
 
## Conteúdo

* [Cria a classe base para acessar o banco `SQLiteOpenHelper`](#cria-a-classe-base-para-acessar-o-banco-sqliteopenhelper)
* [Classe responsável por manipular o modelo `User` no banco](#classe-responsável-por-manipular-o-modelo-user-no-banco)
* [Criando uma consulta personalizada](#criando-uma-consulta-personalizada)

## Cria a classe base para acessar o banco SQLiteOpenHelper

```kotlin
private const val DB_NAME = "MyUserApp.db"
private const val DB_VERSION = 1

abstract class DBHelper<T>(table: String) : DBConnectionHelper<T>(DB_NAME, DB_VERSION, table)
{
    override fun onCreate(database: SQLiteDatabase)
    {
        database.createTable(TABLE_USER, true, *dumpTableModel())
    }

    override fun onUpgrade(database: SQLiteDatabase, oldVersion: Int, newVersion: Int)
    {
        database.dropTable(TABLE_USER, true)
        onCreate(database)
    }

    private fun dumpTableModel(): Array<Pair<String, SqlType>>
    {
     return  arrayOf(
                COLUMN_ID   to INTEGER + NOT_NULL + PRIMARY_KEY,
                COLUMN_NAME to TEXT)
    }
}
```
## Classe responsável por manipular o modelo `User` no banco
Apenas com essa configuração a classe já possui os seguintes métodos `insert` `update` `delete` `contains` `findAll` `find`

```kotlin
class UserDataSource : DBHelper<User>(TABLE_USER)
{
    fun insert(users: List<User>): ResultDatabase = insert(listOf(user))

    fun update(users: List<User>): ResultDatabase = update(listOf(user))

    fun delete(users: List<User>): ResultDatabase = delete(listOf(user))

    fun insert(user: User): ResultDatabase = insert(user)

    fun update(user: User): ResultDatabase = update(user)

    fun delete(user: User): ResultDatabase = delete(user)

    fun contains(user: User): Boolean  

    fun findAll(): HashSet<User>

    fun find(user: User): User?  
}
```
## Criando uma consulta personalizada

```kotlin
fun getUsers : List<User>
{
        val queryCursor = queryBuilder().select("ID", "NAME")
                .where(Clause().equal("ID" to 1))
                .having("ID = 1")
                .groupBy("ID")
                .sort("NAME")
                .limit(1)
                .exec()
}
```