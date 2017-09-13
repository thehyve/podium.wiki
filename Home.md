**Podium** is the request portal for samples, data, and images from biobanks, with the purpose to uniformize the request and review processes for all associated users and organizations.

**Podium** is built in a microservices architecture which works in following way:

* [Podium Gateway](https://github.com/thehyve/podium/tree/master/podium-gateway), serves the Angular application and also handles web traffic.
* [Podium UAA](https://github.com/thehyve/podium/tree/master/podium-uaa), is a User Account and Authentication server based on Spring Security. This server provides OAuth2 tokens for securing the gateway.
* [Podium-Registry](https://github.com/thehyve/podium-registry), a runtime application on which all applications registers and get their configuration from. It also provides runtime monitoring dashboards.

The application scaffold was generated using JHipster 4.0.0. You can find documentation and help at [https://jhipster.github.io/documentation-archive/v4.0.0](https://jhipster.github.io/documentation-archive/v4.0.0).






