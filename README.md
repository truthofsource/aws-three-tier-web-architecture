# Three-Tier Web Application Architecture on AWS

![Request path from the load balancer through either Nginx server to the shared API and database](architecture.svg)

[Editable draw.io diagram](architecture.drawio)

## Business problem

A successful deployment can still leave users looking at an empty application page. The team needed to verify that a browser could retrieve the expected records after a release, after a rollback and after losing a web server.

## What was built

Terraform provisioned a load balancer and four private EC2 instances. Two Nginx servers in different Availability Zones passed requests to one Flask API backed by one PostgreSQL server. Jenkins stored versioned releases and checksums in private S3 and used Systems Manager to install them.

## Tools used and what they do

| Tool | Purpose |
| --- | --- |
| Terraform and EC2 | Build the network and the four servers that run the application. |
| Application Load Balancer | Send requests to healthy web servers and track each target independently. |
| Jenkins, S3 and Systems Manager | Package a release, retain the exact archive and install it on private instances. |
| Nginx, Flask and PostgreSQL | Serve the web page, handle API requests and retrieve the underlying records. |

## Prerequisites

Use a sandbox with two Availability Zones, a Jenkins runner, a private artifact bucket and instance roles for Systems Manager. Allow private instances to reach their required services and wait for guest initialization before starting a release.

## Build your own

1. **Prepare the network.** Use public subnets for the load balancer and private subnets for the servers. Restrict the lab listener to your test workstation and allow each application tier to reach only its required downstream port.
2. **Bring up the data and API tiers.** Use synthetic order records for the example. Store the database password as a SecureString in Systems Manager Parameter Store and restrict access to that parameter. Check the API response directly from an authorized private host before configuring the web servers.
3. **Connect the web tier.** Configure two Nginx targets in different zones to serve the page and forward API requests. Check target health, then open the page and verify the returned records.
4. **Release a change.** Have Jenkins publish a uniquely labeled archive and checksum in S3. Deploy the API first, update the web targets one at a time and verify the release label and returned records.
5. **Exercise rollback and web failure.** Reinstall the earlier archive by its label and confirm both web targets serve the earlier version. In an isolated test, stop one web service, wait for the load balancer to mark it unhealthy, test the full request path and restore the service.

## Proof it worked

In the bundle-backed Jenkins job, build 3 deployed v2 and build 4 restored the retained v1 artifact. Both web instances returned to v1 and the API still returned the same six records. After the load balancer detected one failed web target, all five test requests returned all six records through the other server. Both targets became healthy after service recovery. A separate, manually triggered GitHub-backed job later deployed its own release from a read-only checkout. Its downloaded archive matched the published SHA-256.

## Troubleshooting

A release timed out while the second web server was installing packages. Before retrying, check the Systems Manager invocation and cloud-init progress, then verify that both the release archive and checksum exist. The load balancer probes Nginx at `/healthz`. To check the whole path, request `/api/orders` through the load balancer and compare the release and six synthetic rows. Sample the `X-Orders-Web` response header to identify the responding web server.

## Tradeoffs, scaling and production use

The API, database and outbound NAT gateway each had one instance. The lab used source-restricted HTTP at the load balancer, and the database lived on a root volume configured for deletion at termination. For production, evaluate HTTPS, verified database TLS, redundant API capacity, durable database storage, tested restores and target draining during release. The API briefly refused a connection during restart, then passed its readiness retry. The five successful requests were sampled after web failure detection. They establish neither uninterrupted service during detection nor a measured recovery time.

## Cleanup

Confirm which database and release artifacts need retention before destroying the application stack. Review load balancer, NAT gateway, volume and instance inventory afterward, and account separately for the shared Jenkins and artifact resources.
