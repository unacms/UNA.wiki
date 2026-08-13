# How to deploy a project
Project deployment is driven by the **Deployment** block on the project page. Submitting the deploy form provisions a cloud VM on your own cloud through the deployment jobs API.


## TL;DR

1. Create the project.
2. Add DigitalOcean or AWS under **Server Providers**.
3. Open the project → **Deployment** → **Deploy**.
4. Choose provider, zone, instance (≥ 2 GB for NEO).
5. Pick services (not UNA + NEO together).
6. Fill UNA admin credentials / NEO branding.
7. Wait until status is **Running** (NEO needs longer time).
8. Optionally attach a custom domain; it will switch to HTTPS.
9. Tear down when the instance is no longer needed.


## Prerequisites
Do these before the **Deploy** button appears.

**1. Create a project**  
Create a project as usual. Project name is unique, use only alphanumeric characters, dots and dashes, no more than 16 chars. On create, the system also creates an OAuth **key & secret** (K&S) used as UNA Key / UNA Secret. 

While project isn't deployed, the project is considered as self managed. You can enter Domain where your manually installed UNA is hosted and get UNA Key & UNA Secret for this installation. For automated install proceed with the deployment flow below.

**2. Add a server provider**  
Open **Account dashboard → Server Providers**. Add at least one provider owned by the project author:
| Provider | Credentials |
|---|---|
| **DigitalOcean** | Access token |
| **AWS** | Access key + secret access key |

A **Custom** type is not wired into deploy zones or instance sizes. Use DigitalOcean or AWS.
If none are configured, the block asks you to add one. 


**2.1 Creating DigitalOcean API key**  

[Following this guide on how to create new API Key](https://docs.digitalocean.com/reference/api/create-personal-access-token/). 
Prefer restricted key with all Droplet scopes.

**2.2 Creating AWS API key**  

[Retrieve your access key ID and secret access key](https://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html#access-keys-and-secret-access-keys)


## Start a deployment

On the project profile, the Deployment block shows **Deploy Your Project**. That opens the deploy popup.

### Infrastructure

**Provider**  

Your saved DigitalOcean or AWS account. Changing it reloads zones and instance types.

**Zone** (required)

- AWS: regions such as `us-east-1`, `eu-west-1`, `ap-southeast-1`
- DigitalOcean: `nyc1`, `sfo3`, `ams3`, `fra1`, `syd1`

**Instance type** (required)

- AWS: `t3a` / `t3` from 2 CPU / 2 GiB (`t3a.small`) up to 8 CPU / 32 GiB
- DigitalOcean: live sizes from the DO API — Basic droplets, **≥ 2 GB RAM**, **≤ 4 vCPUs**

NEO needs **at least 2 GB RAM**.

### Services to deploy

Select at least UNA or UNA API + any other combination except UNA + NEO together. When UNA + NEO needs to be deployed together then select UNA API + NEO.

| Service | What it installs |
|---|---|
| **NEO** | NEO frontend at the site root |
| **UNA** | Full UNA at the site root |
| **UNA API** | UNA in `/una/` subfolder (use this with NEO) |
| **phpMyAdmin** | `/phpmyadmin/` for DB manage (only for developers) |
| **Messenger Server** | Jot server |
| **Logs Collector** | Logs collector stack |
| **Metrics Collector** | Metrics collector stack |
| **Logs/Metrics Viewer** | Grafana with Logs and Metrics dashboard at `/grafana/` subfolder |

If you skip UNA / UNA API, the UNA details section is not required. If you skip NEO, the NEO section is not required.

### UNA details

Specify when UNA or UNA API is selected:

| Field | Notes |
|---|---|
| **Site name** | Defaults to the project name |
| **Site email** | Defaults to the owner account email |
| **Admin email** | Operator login email |
| **Admin password** | At least 8 characters. Also used as Grafana password |
| **Starter Kit** | `UNA` or `Spacenook` based images |

The job also generates MySQL passwords, a NEO API key, and a Soketi secret. UNA is downloaded and installed from the matching GitHub release zip.

### NEO details

Specify  when NEO is selected:
| Field | Notes |
|---|---|
| **Accent color** | `rgb(r, g, b)`. Avoid very light/dark values; a color scale is generated from it |
| **NEO logo** | HTML or SVG; height should be 36px. Emoji can be used as well. |
| **NEO splash** | RAW HTML. |


NOTE: You cannot delete a project while a deployment record exists.  
NOTE: NEO needs more time to start, while it's building you will see "Starting..." where NEO is deployed.

---

## After it is running

The success view shows links for the containers you chose:

- **NEO** → site root, use the same credentials as in UNA to login.
- **UNA** → root, or `/una/` if UNA API was used with NEO.
- **phpMyAdmin** → `/phpmyadmin/`, for developer purposes only, you can also start this container temporarily, when needed
- **Jot** → site root; set this in UNA Studio → Messenger → Jot Server URL
- **Grafana** → `/grafana` — login `admin`, password = UNA admin password

### Change domain

1. Point a DNS **A record** at the shown IP.
2. Enter the hostname (no `https://`; the form adds it).
3. The name must resolve to that IP.
4. Submit switches the site to HTTPS.

### Edit

Change instance size, containers, and NEO branding (logo, splash, accent). Submits `edit` without tearing the VM down.

### Tear down

Confirms: *Server will be removed with all data!* Then calls `destroy`. When that job succeeds, the deployment record is deleted and you can deploy again. 

IMPORTANT: don't delete resources manually in cloud provider, it may leave some resources still using your budget. Always use "Tear Down" to remove all related resources completely.

### Log

Raw job output.

---

## Redeploy after error or failure

**Redeploy** is allowed only if the last deploy job is `error` or `failed`. It deletes the local deployment row and reopens the same deploy form. Active (successful) deployments cannot be redeployed this way — tear down first.
On **failed**, you can tear down leftover cloud resources, then deploy again.

---

## Recommended combinations

| Goal | Select |
|---|---|
| Classic UNA site | UNA + Messenger Server + Logs Collector + Metrics Collector |
| NEO site with UNA backend | NEO + UNA API (Messenger as needed) + Logs Collector + Metrics Collector |

Grafana and phpMyAdmin can be run only when needed.

