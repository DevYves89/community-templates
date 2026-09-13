# Cisco Unified Communications Manager 15 cluster by API

## What this template does

This optional template monitors one CUCM cluster from a dedicated virtual
Zabbix host. It combines Publisher AXL topology with the existing CUCM node
template and provides an operations overview for node health, failover
topology, source freshness and cluster-wide registered hardware phones.

It does not query individual phones, use `listPhone`, or issue RISPort70 phone
queries. It therefore does not provide per-phone or per-Device-Pool
registration counts.

![CUCM Cluster operations overview mockup](cluster-operations-overview-mockup.svg)

The screenshot uses neutral mockup data (`example.test`, 1,248 phones, three
nodes). It is an illustration of the dashboard layout, not a measurement from
any particular environment.

## Prerequisites

Before linking this template, verify all of the following:

- Zabbix Server/Proxy 7.0 or newer can reach the CUCM Publisher AXL endpoint
  and each discovered node's ControlCenter HTTPS endpoint on port 8443.
- Cisco AXL Web Service and the ControlCenter Serviceability API are enabled.
- A dedicated read-only CUCM application user exists with **Standard CCM
  Server Monitoring**, **Standard AXL API Users**, and **Standard AXL Read Only
  API Access** (or an equivalent least-privilege custom role).
- The core template **Cisco Unified Communications Manager 15 by API**
  version `7.0-9` or newer is linked to every Publisher and Subscriber host.
- A dedicated Zabbix host group contains exactly those node hosts. Do not add
  the virtual cluster host or unrelated CUCM hosts to this group.
- Each source host's technical Zabbix host name matches the normalized AXL
  process-node identity exactly, for example `cucm-pub.example.test`.
- The cluster host is a separate virtual host without an agent interface.

## Installation

1. Import the YAML export into Zabbix 7.0.
2. Create a virtual host, for example `CUCM Cluster - Production`, and link
   **Cisco Unified Communications Manager 15 cluster by API** only to this
   host.
3. Link **Cisco Unified Communications Manager 15 by API** to every real
   CUCM node host and place those hosts in one dedicated source host group.
4. On the virtual cluster host, set `{$CUCM.CLUSTER.SOURCE.HOSTGROUP}` to the
   exact host-group name.
5. Configure the Publisher URL, API username, password and API version. Keep
   the password in a protected secret macro; credentials are not included in
   the export.
6. Test one normal topology poll. The dashboard should show the discovered
   node count, source count and topology health before enabling alerts.
7. Optionally enable contextual alerts for expected nodes and groups using the
   macros shown below.

## Complete mockup configuration

The following example is safe documentation data only. Replace every value
with values from your own installation:

```text
Host: CUCM Cluster - Example
Source host group: CUCM production nodes
Publisher AXL URL: https://cucm-pub.example.test:8443/axl/
API version: 15.0
API user: zbx_cucm_ro
API password: <secret macro value>
HTTP proxy: <empty>
Node URL mapping: {}

Expected nodes:
{$CUCM.CLUSTER.NODE.EXPECTED:"cucm-pub.example.test"}=1
{$CUCM.CLUSTER.NODE.EXPECTED:"cucm-sub1.example.test"}=1
{$CUCM.CLUSTER.NODE.EXPECTED:"cucm-sub2.example.test"}=1

Expected CallManager Group:
{$CUCM.CLUSTER.CMG.EXPECTED:"CMG-Primary"}=1
```

If the Zabbix Server/Proxy cannot resolve CUCM process-node names, use an
exact HTTPS mapping instead of changing the discovered identity:

```json
{"cucm-pub.example.test":"https://192.0.2.10:8443","cucm-sub1.example.test":"https://192.0.2.11:8443"}
```

The mapping keys must exactly match AXL identities. Non-HTTPS URLs, malformed
JSON, duplicate endpoints and unknown nodes are rejected.

## Host macros

| Macro | Example/default | Function |
|---|---|---|
| `{$CUCM.AXL.URL}` | `https://cucm-pub.example.test:8443/axl/` | Publisher AXL endpoint |
| `{$CUCM.API.USER}` | `zbx_cucm_ro` | Read-only CUCM user |
| `{$CUCM.API.PASSWORD}` | secret | Password, store protected |
| `{$CUCM.API.VERSION}` | `15.0` | AXL API version |
| `{$CUCM.CLUSTER.SOURCE.HOSTGROUP}` | `CUCM production nodes` | Exact source host-group name |
| `{$CUCM.CLUSTER.NODE.URLS}` | `{}` | Optional exact node-to-HTTPS mapping |
| `{$CUCM.HTTP.PROXY}` | empty | Optional proxy |
| `{$CUCM.CLUSTER.TOPOLOGY.INTERVAL}` | `1h` | AXL topology refresh |
| `{$CUCM.CLUSTER.NODE.RUNTIME.INTERVAL}` | `5m` | ControlCenter node check |
| `{$CUCM.CLUSTER.MAX.NODES}` | `12` | Fail-closed node limit |
| `{$CUCM.CLUSTER.MAX.CMGROUPS}` | `12` | Fail-closed group limit |
| `{$CUCM.CLUSTER.SOURCE.FRESHNESS}` | `6m` | Maximum source age |
| `{$CUCM.CLUSTER.PHONE.BASELINE.WINDOW}` | `7d` | Rolling registration baseline |
| `{$CUCM.CLUSTER.PHONE.BASELINE.MIN.SAMPLES}` | `720` | Samples before impact alerts arm |
| `{$CUCM.CLUSTER.PHONE.HIGH.PCT}` | `90` | High threshold, inclusive |
| `{$CUCM.CLUSTER.PHONE.DISASTER.PCT}` | `50` | Disaster threshold, inclusive |

Expected-node and expected-group macros are contextual and default to `0`, so
newly discovered objects do not alarm until an administrator explicitly opts
in.

## Validation checklist

After setup, confirm in Latest data and the dashboard:

- topology health is `1` and discovered nodes equals the configured cluster;
- source nodes and fresh source nodes equal the topology node count;
- both source hosts expose the core-template registered-hardware item;
- CallManager state is `Started` for expected nodes;
- the registration baseline remains unarmed until the minimum sample count;
- no item is unsupported and no credentials appear in history or exports.

The template reads topology hourly and performs bounded node checks every five
minutes. It adds no phone inventory or RISPort70 load.

## Alerts and limitations

Disaster is raised at or below 50% of the seven-day registration baseline;
High is above 50% and at or below 90%, both sustained for three five-minute
samples. Expected node outages and undersized CallManager Groups have separate
alerts. A stale or incomplete source blocks impact alerts instead of creating
a false disaster.

Device Pools and CallManager Groups are shown as failover context. The
template does not claim that every endpoint in a pool has failed over.

## License

MIT License. By contributing this template, the maintainer agrees that this
file and the associated export are distributed under the MIT License.
