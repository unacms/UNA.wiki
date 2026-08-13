# How to deploy a project
Project deployment is driven by the **Deployment** block on the project page. Submitting the deploy form provisions a cloud VM on your own cloud through the deployment jobs API.

## Prerequisites
Do these before the **Deploy** button appears.

### 1. Create a project
Create a project as usual. On create, the system also creates an OAuth **key & secret** (K&S) used as UNA Key / UNA Secret. While project isn't deployed, the project is considered as self managed and you can enter Domain where you manually installed UNA is hosted and get UNA Key & UNA Secret for this installation. For automated install proceed with the deployment below.

### 2. Add a server provider
Open **Account dashboard → Server Providers**. Add at least one provider owned by the project author:
| Provider | Credentials |
|---|---|
| **Digital Ocean** | Access token |
| **AWS** | Access key + secret access key |

A **Custom** type is not wired into deploy zones or instance sizes. Use DigitalOcean or AWS.
If none are configured, the block asks you to add one. 


### 2.1 Creating DigitalOcean API key

[Following this guide on how to create new API Key](https://docs.digitalocean.com/reference/api/create-personal-access-token/). 
Prefer restricted key with all Droplet scopes.

### 2.2 Creating AWS API key

[Retrieve your access key ID and secret access key](https://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html#access-keys-and-secret-access-keys)

---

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
| **phpMyAdmin** | `/phpmyadmin/` for DB manage (only for delvelopers) |
| **Messenger Server** | Jot server |
| **Logs Collector** | Logs collector stack |
| **Metrics Collector** | Metrics collector stack |
| **Logs/Metrics Viewer** | Grafana with Logs and Metrics dashboard at `/grafana/` subfolder |

If you skip UNA / UNA API, the UNA details section is not required. If you skip NEO, the NEO section is not required.

### UNA details

Shown when UNA or UNA API is selected:
| Field | Notes |
|---|---|
| **Site name** | Defaults to the project name |
| **Site email** | Defaults to the owner account email |
| **Admin email** | Operator login email |
| **Admin password** | At least 8 characters. Also used as Grafana password |
| **Starter Kit** | `UNA 15.0.0-RC1` or `Spacenook 15.0.0-RC1` |
The job also generates MySQL passwords, a NEO API key, and a Soketi secret. UNA is downloaded from the matching GitHub release zip.
### NEO details
Shown when NEO is selected:
| Field | Notes |
|---|---|
| **Accent color** | `rgb(r, g, b)`. Avoid very light/dark values; a color scale is generated from it |
| **NEO logo** | HTML or SVG; height should be 36px. Live preview in the form |
| **NEO splash** | HTML with Tailwind classes. Live preview |
---
## What happens after you click Deploy
1. The form POSTs to `/projects/deploy_form/{id}`.
2. Options are sent to `{deployment_api_url}/deploy`.
3. A row is stored in `bx_projects_deployments` with the job id.
4. The popup closes and the block polls every **2 seconds**.
Statuses:
| Status | What you see |
|---|---|
| **inprogress** | Progress text, auto-refresh |
| **success / Running** | Live URLs and actions |
| **error** | Redeploy + log |
| **failed** | Redeploy, Tear down, log |
| **unknown** | Something went wrong… |
You cannot delete a project while a deployment record exists.
---
## After it is running
The success view shows links for the containers you chose:
- **NEO** → site root
- **UNA** → root, or `/una/` if UNA API was used with NEO
- **phpMyAdmin** → `/phpmyadmin/`
- **Jot** → site root; set this in UNA Studio → Messenger → Jot Server URL
- **Grafana** → `/grafana` — login `admin`, password = UNA admin password
### Change domain
Available if UNA, UNA API, or NEO is deployed.
1. Point a DNS **A record** at the shown IP.
2. Enter the hostname (no `https://`; the form adds it).
3. The name must resolve to that IP.
4. Submit runs `enable-ssl` (Let’s Encrypt) and switches the site to HTTPS.
### Edit
Change instance size, containers, and NEO branding (logo, splash, accent). Submits `edit` without tearing the VM down.
### Tear down
Confirms: *Server will be removed with all data!* Then calls `destroy`. When that job succeeds, the deployment record is deleted and you can deploy again.
### Log
Raw job JSON from `/status`, with Pulumi URLs stripped.
---
## Redeploy after error or failure
**Redeploy** is allowed only if the last deploy job is `error` or `failed`. It deletes the local deployment row and reopens the same deploy form. Active (successful) deployments cannot be redeployed this way — tear down first.
On **failed**, you can tear down leftover cloud resources, then deploy again.
---
## Recommended combinations
| Goal | Select |
|---|---|
| Classic UNA site | UNA + phpMyAdmin + Messenger Server |
| NEO site with UNA backend | NEO + UNA API (+ phpMyAdmin, Messenger as needed) |
| Observability | Logs Collector + Metrics Collector + Logs/Metrics Viewer |
Minimum RAM: **2 GB** if NEO is included.
---
## API (mobile / headless)
Same flow via module services:
- `bx_projects/entity_deployment/{id}` — current status
- `bx_projects/get_deploy_form/{id}` — form; pick provider first, then full form
- `bx_projects/get_redeploy_form/{id}`
- `bx_projects/get_deploy_edit/{id}`
- `bx_projects/get_deploy_change_domain/{id}`
- `bx_projects/deploy_teardown/{id}`
---
## Typical end-to-end path
1. Create the project.
2. Add DigitalOcean or AWS under **Server Providers**.
3. Open the project → **Deployment** → **Deploy**.
4. Choose provider, zone, instance (≥ 2 GB for NEO).
5. Pick services (not UNA + NEO together).
6. Fill UNA admin credentials / NEO branding.
7. Wait until status is **Running**.
8. Optionally attach a custom domain and enable SSL.
9. Tear down when the instance is no longer needed.