To launch a service's tests, run in its folder:

    mvn clean test

#### <a href="testing-client"></a>Client tests

Unit tests are run by [Karma][] and written with [Jasmine][]. They're located in `src/test/javascript/` 
in each of the service folders and can be run with:

    yarn test

For UI end-to-end tests see the READMEs of the individual components

#### <a href="testing-performance"></a>Performance tests

Performance tests are run by [Gatling][] and written in Scala. They're located in `src/test/gatling` 
in each of the service folders and can be run with:

    mvn gatling:execute

For more information, refer to the [Running tests page][].