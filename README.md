# README #

Cassandra example container for testing

### Websites

#### Cassandra quick starter
https://cassandra.apache.org/_/quickstart.html

#### Multi node setup
https://www.instaclustr.com/blog/running-apache-cassandra-single-and-multi-node-clusters-on-docker-with-docker-compose/

#### cqlsh helper container
https://github.com/nuvo/docker-cqlsh

### Commands

#### Initialize Cassandra db with data

`
docker run --rm -v "./data.cql:/scripts/data.cql" -e CQLSH_HOST=localhost -e CQLVERSION=3.4.7 --net=host nuvo/docker-cqlsh
`

#### Launch interactive bash
`
docker run --rm -it -e CQLSH_HOST=localhost -e CQLSH_PORT=9042 -e CQLVERSION=3.4.7 --net=host nuvo/docker-cqlsh bash
`

#### Launch `cqlsh` session

`
cqlsh
`

#### Read data
`SELECT * FROM store.shopping_cart;`

#### Write Data
` INSERT INTO store.shopping_cart (userid, item_count) VALUES ('4567', 20);`

