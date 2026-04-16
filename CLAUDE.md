# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Project Is

Confluent is a **plugin-based systems management platform** for data-center infrastructure. It provides remote hardware management (IPMI/Redfish), console multiplexing, OS deployment across multiple Linux distributions, network discovery, and hierarchical configuration management with inheritance and encryption.

## Build Commands

**Python packages (RPM):**
```bash
# In confluent_server/ or confluent_client/
./makesetup   # generates setup.py from .tmpl files
./buildrpm    # builds RPM via rpmbuild
```

**C binary — virtual terminal buffer daemon:**
```bash
cd confluent_vtbufferd && make
# gcc -O3 --std=gnu11 -o vtbufferd vtbufferd.c tmt.c
```

**C binaries — OS deployment utilities:**
```bash
cd confluent_osdeploy/utils && make
# Produces: copernicus, autocons, start_root, confluent_imginfo, clortho, urlmount
```

**Run the server directly (development):**
```bash
python confluent_server/bin/confluent
```

## Testing

There is **no automated test suite**. Testing is manual and integration-based — there are no pytest/unittest files or test directories. Validate changes by running the server and exercising the relevant CLI tools or API endpoints.

## Architecture

### Request Flow

```
Client (CLI / HTTP / socket)
  → HTTP/WSGI (httpapi.py) or TLS socket TLV (sockapi.py)
  → Core dispatcher (core.py: nested_lookup)
  → Plugin (confluent/plugins/<category>/<plugin>.py)
  → Config manager (config/configmanager.py) for persistence
  → Message objects (confluent/messages.py) serialized back to caller
```

### Key Server Modules (`confluent_server/confluent/`)

| File | Role |
|---|---|
| `main.py` | Entry point, daemonization, socket/HTTP setup |
| `core.py` | Resource tree, plugin loader, request dispatcher (~1335 lines) |
| `httpapi.py` | HTTP/WSGI RESTful interface with comet/multi-request support |
| `sockapi.py` | Unix/TLS socket, custom TLV binary protocol |
| `consoleserver.py` | Console session multiplexing |
| `config/configmanager.py` | Node/group attribute persistence with encryption (~3000+ lines) |

### Plugin System

Plugins live in `confluent_server/confluent/plugins/<category>/`. Each plugin exposes CRUD methods with this signature:

```python
def create(nodes, element, configmanager, inputdata): ...
def retrieve(nodes, element, configmanager, inputdata): ...
def update(nodes, element, configmanager, inputdata): ...
def delete(nodes, element, configmanager, inputdata): ...
```

Plugin categories include: `hardwaremanagement` (IPMI, Redfish, PDU), `console`, `deployment`, `configuration`, `info`, `networking`, `shell`.

Plugins are loaded lazily at runtime by the core dispatcher via `core.py`.

### Client Library (`confluent_client/confluent/`)

- `client.py` — TLS/socket communication, resource tree navigation
- `tlvdata.py` — TLV encoding/decoding (type 0 = string, type 1 = JSON; 4-byte TL header)

The ~40 CLI tools in `confluent_client/bin/` (e.g., `nodeattrib`, `nodeconsole`, `nodedeploy`, `nodepower`) all use `client.py` to talk to the server over TLS sockets.

### Configuration System

- Hierarchical: nodes inherit attributes from groups
- Attribute namespace: `category.name` (e.g., `hardwaremanagement.manager`, `secret.hardwaremanagementpassword`)
- `secret.*` attributes are encrypted at rest
- Expressions can derive attribute values dynamically
- Backend: DBM database

### OS Deployment (`confluent_osdeploy/`)

Multi-distro support: EL7, EL8, EL9, Ubuntu 18.04/20.04/22.04, SUSE 15, CoreOS, ESXi7, RHVH4. Both standard and diskless profiles. Ansible used for post-deployment configuration.

### Collective Mode

`confluent_server/confluent/collective/` — multi-node clustering/HA. Manager node coordinates worker nodes.

### Async I/O

All concurrency uses **Eventlet greenlets** (not threads/asyncio). Socket and HTTP handling are both greenlet-based.

## Conventions

**Naming:** CLI tools follow `node<action>` convention (`nodepower`, `nodeattrib`, `nodeconsole`). Resource tree paths follow `/nodes/`, `/nodegroups/`, `/networks/`, `/discovery/`.

**Python compatibility:** Code targets both Python 2 and 3. Use try/except for stdlib differences (e.g., `anydbm` vs `dbm`). Vi modelines set tabstop/shiftwidth/softtabstop=4.

**License headers:** All source files carry Apache 2.0 license headers.

**Message objects:** Plugins return iterables or objects from `confluent.messages`; exceptions use `confluent.exceptions`.

**Protocols:**
- HTTP/WSGI — RESTful API
- TLS socket — custom TLV binary (client↔server)
- Unix domain socket — local access with credential passing
- UDP — discovery and heartbeating

## Key Reference Files

- `API.txt` — Plugin API contract
- `doc/SocketProtocol.txt` — Low-level TLV socket protocol spec
- `SECURITY` — Security architecture and privilege escalation strategy
- `TODO` — Feature backlog and known issues
- `confluent_common/VERSION` — Single version file for all packages
