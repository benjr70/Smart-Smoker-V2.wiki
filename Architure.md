## Frontend
* react
   * use redux for state management

## backend
* nestjs

   * we can use websockets to send temp data to frontend
   * use typeORM to connect and manage DB
   * will need endpoints for google home - not sure how this works yet

## DataBase
* MongoDB

   * also has nice nestjs integration  

   * pros - all in json would be easy to process data in backend

   * con - has more overhead

* SQLite - I’m now thinking of using this one

   * to use a SQL DB with nest we can use TypeORM to connect and manage   

   * pro - its super lite weight

   * cons 

      *  its a relational DB and all data would need to be process(could be easy with nice nest integration)

      * will likely take more planning and possibly getting data from different tables at once