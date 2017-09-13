**Podium** is the request portal for samples, data and images from biobanks, with the purpose to uniformize the request and review processes for all associated users and organisations.

The application scaffold was generated using JHipster 4.0.0. You can find documentation and help at [https://jhipster.github.io/documentation-archive/v4.0.0](https://jhipster.github.io/documentation-archive/v4.0.0).

This application is configured for Service Discovery and Configuration with the Podium-Registry. On launch, it will refuse to start if it is not able to connect to the Podium-Registry at [http://localhost:8761](http://localhost:8761).

## <a href="development"></a>Development

### Setup database

For development, you can create a Postgres database locally with `psql`:
`sudo -u postgres psql`
```sql
create role "podiumUser" with password 'podiumUser' login;
create database "podiumUaa";
create database "podiumGateway";
grant all on database "podiumUaa" to "podiumUser";
grant all on database "podiumGateway" to "podiumUser";
```

### Dependencies

Before you can build this project, you must install and configure the following dependencies on your machine:
1. [Node.js][]: We use Node to run a development web server and build the project.
   Depending on your system, you can install Node either from source or as a pre-packaged bundle.
2. [Yarn][]: We use Yarn to manage Node dependencies.
   Depending on your system, you can install Yarn either from source or as a pre-packaged bundle.

After installing Node, you should be able to run the following command to install development tools.
You will only need to run this command when dependencies change in `package.json`.

    yarn install

We use npm scripts and [Webpack][] as our build system.



