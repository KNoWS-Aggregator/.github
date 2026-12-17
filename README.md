# KNoWS Aggregator

An aggregator is a user- or tenant-scoped instance where clients can deploy and manage services that transform data and expose datasets. The Aggregator Protocol defines how clients discover aggregator deployments, create instances, and manage these services, using OpenID Connect and UMA-style authorization.

## Repositories

- [aggregator-spec](https://github.com/KNoWS-Aggregator/aggregator-spec) contains the Bikeshed source and generated outputs for the Aggregator Protocol specification.
- [aggregator](https://github.com/KNoWS-Aggregator/aggregator) is the reference implementation. It uses UMA as its authorization server and includes the aggregator server, a cleaner for actor namespaces, and dynamically created actors.

The project is maintained by Ghent University (UGent) and imec. For inquiries, contact [Pol Nachtergaele](mailto:Pol.Nachtergaele@UGent.be).
