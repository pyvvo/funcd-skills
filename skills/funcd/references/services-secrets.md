# Secrets

Source: https://funcd.dev/docs/develop/services/secrets.md (the Markdown copy of the page; prefer it when the network is up).

## Contents

- Usage
- Keep a value that a Function writes
- Read one key, or list the keys under a prefix
- Declare a Store in an App
- Let another Function write a Store
- Access
- Limits and quotas
- Data storage
- Status
- Changes and deletion
- CLI errors
- Run it locally
- Examples


Create a Secret, bind it in a Function, read its values, and keep the values that Functions write in a Store.

## Usage

[Secrets](https://funcd.dev/docs/platform/services/secrets.md) store named values such as API keys. Declare and bind a Secret to a Function, then read its values through `ctx.secret`.

Install the [dev build of funcdctl](https://funcd.dev/docs/get-started/install.md), Git, curl and Node.js.

### TypeScript

Run the [env-echo example](https://github.com/pyvvo/funcd-typescript/tree/main/examples/env-echo):

```console
$ git clone https://github.com/pyvvo/funcd-typescript
$ cd funcd-typescript
$ funcdctl dev examples/env-echo --gport 8080
```

In another terminal, call the Function:

```console
$ curl -s -X POST http://127.0.0.1:8080/function/env-echo
{"config":"prod","secret":"s3cr3t","shared":"from-secret"}
```

The example returns dummy Secret values for demonstration.

Encode a new value for `API_KEY`:

```console
$ printf '%s' rotated | base64
cm90YXRlZA==
```

In `examples/env-echo/secret.yaml`, replace `API_KEY`'s value with `cm90YXRlZA==`. Save, wait about a second, and call the Function again:

```console
$ curl -s -X POST http://127.0.0.1:8080/function/env-echo
{"config":"prod","secret":"rotated","shared":"from-secret"}
```

The updated value is available without restarting the worker. Press Ctrl-C in the first terminal to stop.

The Secret (`secret.yaml`):

```yaml
# app-secret: the values that env-echo reads through ctx.secret; none of them is in the worker's environment. Each
# value under data is in base64. SHARED is also a key of the ConfigMap app-config: because this bound Secret holds
# it, funcd leaves it out of the environment, and the handler reads the Secret's value.
apiVersion: funcd.io/v1alpha1
kind: Secret
metadata:
  name: app-secret
  namespace: default
  resourceGroup: rg1
spec:
  type: Opaque   # the only type; funcd does not read it
  data:
    API_KEY: czNjcjN0           # base64("s3cr3t")
    SHARED: ZnJvbS1zZWNyZXQ=    # base64("from-secret")
```

The Function:

```yaml
# env-echo: a Function that takes no input and returns one setting of the ConfigMap app-config and two values of
# the Secret app-secret. funcd puts the ConfigMap's keys in each worker's environment, except SHARED, a key of both;
# no Secret value is in the environment, so the handler reads the Secret through ctx.secret. No worker starts while
# the ConfigMap or the Secret is missing.
apiVersion: funcd.io/v1alpha1
kind: Function
metadata:
  name: env-echo
  namespace: default
  resourceGroup: rg1
spec:
  runtime: nodejs22
  handler: handle
  image: oci-layout:///mnt/funcd-deps/registry:env-echo   # funcdctl push env-echo.mjs (built from src/main.ts)
  replicas: 1
  scaling:
    minReplicas: 1
  configMaps:
    - ref: app-config       # configmap.yaml
  secrets:
    - name: app-secret      # secret.yaml holds both keys
      keys:
        - API_KEY
        - SHARED
  bindings:
    config:
      - app-config    # its keys become environment variables, except SHARED, which app-secret also holds
    secret:
      - app-secret    # the handler reads its keys through ctx.secret, never from the environment
```

The handler (`src/main.ts`):

```ts
// env-echo: a handler that takes no input and returns three values: APP_MODE from its environment, where funcd puts
// the keys of the bound ConfigMap, and API_KEY and SHARED from the bound Secret, through ctx.secret.
import type { Handler } from '@funcd-dev/shim';

/** The function takes no input, so a call needs no body. */
export type FuncInput = void;

/** What the handler returns: config is APP_MODE from the ConfigMap; secret and shared are API_KEY and SHARED from
 *  the Secret. */
export interface FuncOutput {
  config: string;
  secret: string;
  shared: string;
}

// No Secret value is in the worker's environment: ctx.secret asks funcd for each value on each call. The ConfigMap's
// keys are in the environment, except SHARED, which the Secret also holds.
export const handle: Handler<FuncInput, FuncOutput> = async (ctx) => {
  return {
    config: process.env.APP_MODE ?? '',
    secret: (await ctx.secret.get('API_KEY')) ?? '',
    shared: (await ctx.secret.get('SHARED')) ?? '',
  };
};
```

See [Spec](https://funcd.dev/docs/develop/services/secrets/spec.md#handler-api) for method details.

## Keep a value that a Function writes

The Secret above holds configuration: people write its values in its manifest, and no Function changes them. A Secret with [`type: Store`](https://funcd.dev/docs/develop/services/secrets/spec.md#secretspec) holds the values that Functions and Jobs write, such as the tokens of a sign-in. It starts empty, its manifest holds no value, and applying the manifest again changes none.

The Store's `owner` writes it, and each Function that binds it reads it. In the secret-writer example, `token-owner` writes, reads and deletes the key `TOKEN` of its Store.

On a server that keeps its data on disk, a Store needs [two settings](#data-storage). `funcdctl dev` needs none.

### TypeScript

If the repository has not already been cloned:

```console
$ git clone https://github.com/pyvvo/funcd-typescript
$ cd funcd-typescript
```

From the repository root, start the example:

```console
$ funcdctl dev examples/secret-writer --gport 8080
```

In another terminal, write `TOKEN`, then delete it:

```console
$ curl -s -X POST -H 'content-type: application/json' -d '{"op":"put","value":"token-v2"}' http://127.0.0.1:8080/function/token-owner
{"token":"token-v2"}
$ curl -s -X POST -H 'content-type: application/json' -d '{"op":"delete"}' http://127.0.0.1:8080/function/token-owner
{"token":null}
```

Press Ctrl-C in the first terminal to stop.

The Store:

```yaml
apiVersion: funcd.io/v1alpha1
kind: Secret
metadata:
  name: demo-token
  namespace: default
  resourceGroup: rg1
spec:
  type: Store
  owner:
    kind: Function
    name: token-owner
```

The Function:

```yaml
apiVersion: funcd.io/v1alpha1
kind: Function
metadata:
  name: token-owner
  namespace: default
  resourceGroup: rg1
spec:
  runtime: nodejs22
  handler: handle
  image: oci-layout:///mnt/funcd-deps/registry:token-owner   # funcdctl push token-owner.mjs
  scaling:
    minReplicas: 1
  secrets:
    - name: demo-token
  bindings:
    secret:
      - demo-token
```

The handler:

```ts
import type { CloudEvent, FunctionContext } from '@funcd-dev/shim';

/** A put writes value into TOKEN; a delete removes TOKEN. */
export interface FuncInput {
  op: 'put' | 'delete';
  value?: string;
}

/** TOKEN as read after the write, or null when demo-token no longer holds it. */
export interface FuncOutput {
  token: string | null;
}

export async function handle(ctx: FunctionContext, event: CloudEvent<FuncInput>): Promise<FuncOutput> {
  const input = event.data;
  if (input?.op === 'put') {
    await ctx.secret.put('demo-token', 'TOKEN', input.value ?? '');
  } else if (input?.op === 'delete') {
    await ctx.secret.del('demo-token', 'TOKEN');
    // TOKEN is gone now: deleting a key that the Store does not hold succeeds too.
    await ctx.secret.del('demo-token', 'TOKEN');
  }
  return { token: (await ctx.secret.get('demo-token', 'TOKEN')) ?? null };
}
```

### Python

Put Python 3.12 or later on the `PATH` as `python3`. From the parent folder of the funcd-typescript checkout, run:

```console
$ git clone https://github.com/pyvvo/funcd-python
$ cd funcd-python
$ funcdctl dev examples/secret-writer --gport 8080
```

In another terminal, write `TOKEN`, then delete it:

```console
$ curl -s -X POST -H 'content-type: application/json' -d '{"op":"put","value":"token-v2"}' http://127.0.0.1:8080/function/py-token-owner
{"token":"token-v2"}
$ curl -s -X POST -H 'content-type: application/json' -d '{"op":"delete"}' http://127.0.0.1:8080/function/py-token-owner
{"token":null}
```

Press Ctrl-C in the first terminal to stop.

The Store:

```yaml
apiVersion: funcd.io/v1alpha1
kind: Secret
metadata:
  name: py-demo-token
  namespace: default
  resourceGroup: rg1
spec:
  type: Store
  owner:
    kind: Function
    name: py-token-owner
```

The Function:

```yaml
apiVersion: funcd.io/v1alpha1
kind: Function
metadata:
  name: py-token-owner
  namespace: default
  resourceGroup: rg1
spec:
  runtime: python314
  handler: handle
  image: oci-layout:///mnt/funcd-deps/registry:py-token-owner   # funcdctl push of src/py-token-owner/main.py
  scaling:
    minReplicas: 1
  secrets:
    - name: py-demo-token
  bindings:
    secret:
      - py-demo-token
```

The handler:

```py
from typing import Literal, NotRequired, TypedDict

from funcd_shim import CloudEvent, FunctionContext


class FuncInput(TypedDict):
    """A put writes value into TOKEN; a delete removes TOKEN."""

    op: Literal["put", "delete"]
    value: NotRequired[str]


class FuncOutput(TypedDict):
    """TOKEN as read after the write, or None when py-demo-token no longer holds it."""

    token: str | None


def handle(context: FunctionContext, event: CloudEvent[FuncInput]) -> FuncOutput:
    data = event["data"]
    if data["op"] == "put":
        context.secret.put("py-demo-token", "TOKEN", data.get("value", ""))
    elif data["op"] == "delete":
        context.secret.delete("py-demo-token", "TOKEN")
        # TOKEN is gone now: deleting a key that the Store does not hold succeeds too.
        context.secret.delete("py-demo-token", "TOKEN")
    return {"token": context.secret.get("py-demo-token", "TOKEN")}


```

## Read one key, or list the keys under a prefix

A Store can hold a key per person or per sign-in, such as `lea/drive/s42`: a key is any text up to the Store's limit, `/` included.

- `get` with the Secret's name and a key loads that key alone, however many the Store holds. The next read after a write returns the new value.
- `list` with the Secret's name and a prefix returns the keys that start with it. With `lea/`, it returns the keys of one person.
- A key that does not exist reads as `undefined` in TypeScript and `None` in Python. Every other failure throws an error with its status, such as 403 for a Secret that does not exist and 503 for a Store that is not `Ready`, so a handler can tell a missing key from a failed read.

Both methods also read a config Secret by its name. Without a name, as in the first example, they read the config Secrets that the Function binds, and no Store.

See [`ctx.secret`](https://funcd.dev/docs/develop/services/secrets/spec.md#ctxsecret) for the signatures.

## Declare a Store in an App

An App, a Function, a Job or a Workflow creates the Store that it declares with `type: Store` under `secrets`. In this App, `connect` owns the Store `connections` and writes it, and `sync` reads it:

```yaml
apiVersion: funcd.io/v1alpha1
kind: App
metadata:
  name: hub
  namespace: default
  resourceGroup: hub
spec:
  secrets:
    - name: connections
      type: Store
      owner:
        kind: Function
        name: connect
  functions:
    - name: connect
      runtime: nodejs22
      handler: handle
      image: registry.example.com/hub-connect:1.0.0
      bindings:
        secret:
          - connections
    - name: sync
      runtime: nodejs22
      handler: handle
      image: registry.example.com/hub-sync:1.0.0
      bindings:
        secret:
          - connections
```

- A Function or a Job that declares a Store owns it unless `owner` names another workload. An App names the owner.
- [`deletion`](https://funcd.dev/docs/develop/workloads/app/spec.md#appspecsecrets) decides what happens when the declaring resource is deleted: `retain`, the default, keeps the Store and its values, and `delete` deletes both.
- An entry without `type` names a Secret that exists already, a config Secret or a Store.

An App can also wait for a key: `keys` on a Store that one of the App's Jobs owns lists what the Job writes. The parts that bind the Store are created once it holds those keys.

## Let another Function write a Store

Restart the example from its repository root to start with an empty Store. The first write is denied. Applying the writer role allows the next write without a restart.

### TypeScript

```console
$ funcdctl dev examples/secret-writer --gport 8080 --cport 8081
```

In another terminal, from the same repository folder:

```console
$ curl -s -X POST -H 'content-type: application/json' -d '{"value":"token-v2"}' http://127.0.0.1:8080/function/token-user
{"token":null,"error":"context.secret.put failed: 403 {\"type\":\"urn:funcd:problem:forbidden\",\"title\":\"Forbidden\",\"status\":403,\"detail\":\"secrets.CheckWrite: write secret \\\"demo-token\\\" in \\\"default\\\" denied: cedar: forbidden by policy builtin/secret-single-writer\"}\n"}
$ funcdctl --server http://127.0.0.1:8081 --token funcd-dev-token apply -f examples/secret-writer/fixtures/grant.yaml
applied RolesAssignment/token-user-writes
$ curl -s -X POST -H 'content-type: application/json' -d '{"value":"token-v2"}' http://127.0.0.1:8080/function/token-user
{"token":"token-v2"}
```

Press Ctrl-C in the first terminal to stop.

The RolesAssignment:

```yaml
apiVersion: funcd.io/v1alpha1
kind: RolesAssignment
metadata:
  name: token-user-writes
  namespace: default
  resourceGroup: rg1
spec:
  principal:
    kind: Function
    name: token-user
  assignments:
    - roleRef:
        kind: BuiltinRole
        name: Secret Data Writer
      scope:
        kind: Secret
        name: demo-token
```

The handler:

```ts
import type { CloudEvent, FunctionContext } from '@funcd-dev/shim';

export interface FuncInput {
  value: string;
}

/** TOKEN as this call last read it, and the error of a refused write. */
export interface FuncOutput {
  token: string | null;
  error?: string;
}

export async function handle(ctx: FunctionContext, event: CloudEvent<FuncInput>): Promise<FuncOutput> {
  const token = (await ctx.secret.get('demo-token', 'TOKEN')) ?? null;
  try {
    await ctx.secret.put('demo-token', 'TOKEN', event.data?.value ?? '');
  } catch (err) {
    return { token, error: (err as Error).message };
  }
  return { token: (await ctx.secret.get('demo-token', 'TOKEN')) ?? null };
}
```

### Python

```console
$ funcdctl dev examples/secret-writer --gport 8080 --cport 8081
```

In another terminal, from the same repository folder:

```console
$ curl -s -X POST -H 'content-type: application/json' -d '{"value":"token-v2"}' http://127.0.0.1:8080/function/py-token-user
{"token":null,"error":"context.secret.put failed: 403 {\"type\":\"urn:funcd:problem:forbidden\",\"title\":\"Forbidden\",\"status\":403,\"detail\":\"secrets.CheckWrite: write secret \\\"py-demo-token\\\" in \\\"default\\\" denied: cedar: forbidden by policy builtin/secret-single-writer\"}\n"}
$ funcdctl --server http://127.0.0.1:8081 --token funcd-dev-token apply -f examples/secret-writer/fixtures/grant.yaml
applied RolesAssignment/py-token-user-writes
$ curl -s -X POST -H 'content-type: application/json' -d '{"value":"token-v2"}' http://127.0.0.1:8080/function/py-token-user
{"token":"token-v2"}
```

Press Ctrl-C in the first terminal to stop.

The RolesAssignment:

```yaml
apiVersion: funcd.io/v1alpha1
kind: RolesAssignment
metadata:
  name: py-token-user-writes
  namespace: default
  resourceGroup: rg1
spec:
  principal:
    kind: Function
    name: py-token-user
  assignments:
    - roleRef:
        kind: BuiltinRole
        name: Secret Data Writer
      scope:
        kind: Secret
        name: py-demo-token
```

The handler:

```py
from typing import NotRequired, TypedDict

from funcd_shim import CloudEvent, FunctionContext


class FuncInput(TypedDict):
    value: str


class FuncOutput(TypedDict):
    """TOKEN as this call last read it, and the error of a refused write."""

    token: str | None
    error: NotRequired[str]


def handle(context: FunctionContext, event: CloudEvent[FuncInput]) -> FuncOutput:
    token = context.secret.get("py-demo-token", "TOKEN")
    try:
        context.secret.put("py-demo-token", "TOKEN", event["data"]["value"])
    except RuntimeError as err:
        return {"token": token, "error": str(err)}
    return {"token": context.secret.get("py-demo-token", "TOKEN")}


```

## Access

- A Function can read the Secrets it binds (`secret::read`). The declared keys check readiness; they do not restrict which keys the binding exposes.
- A Function or a Job can write a bound Store whose `spec.owner` names it by kind and name (`secret::write`). Other writers need `Secret Data Writer`, scoped to the Store or its namespace.
- No owner and no role lets a workload write a config Secret. Only a person changes one.
- `Secret Data Reader` adds no access beyond a binding. These data roles apply to Functions. The general roles `Reader`, `Contributor` and `Owner` include no Secret actions.

See the complete RolesAssignment in [Let another Function write](#let-another-function-write-a-store).

funcd supplies this Cedar policy in every namespace:

```cedar title="Built-in Secrets policy"
@id("secret-read-binding")
permit(principal, action == Action::"secret::read", resource)
  when { principal has secretBindings && principal.secretBindings.contains(resource) };

@id("secret-write-base")
permit(principal, action == Action::"secret::write", resource);

@id("secret-single-writer")
forbid(principal, action == Action::"secret::write", resource)
  unless { resource has writers && resource.writers.contains(principal) };
```

A namespace Policy can forbid a read or write even when ownership, a binding or a role allows it. A forbidden read affects the Function's readiness. A forbidden write does not. See [Security](https://funcd.dev/docs/develop/security-and-networking/security.md#write-a-policy).

This Policy forbids `env-echo` to read `app-secret`:

```yaml
apiVersion: funcd.io/v1alpha1
kind: Policy
metadata:
  name: forbid-app-secret
  namespace: default
  resourceGroup: rg1
spec:
  cedar: |
    forbid(
      principal == Function::"default/env-echo",
      action == Action::"secret::read",
      resource == Secret::"default/app-secret"
    );
```

A Function binds Secrets in its own namespace. For a Workflow step, ownership names the invoked Function: `<workflow>-<step>` for an inline step, or the existing Function for a referenced step.

An [App](https://funcd.dev/docs/develop/workloads/app/spec.md#appspecsecrets) or [Workflow](https://funcd.dev/docs/develop/workloads/workflow/spec.md#workflowspecsecrets) declares Secrets on the parent resource. Its Functions bind them.

People access Secrets through the control-plane API using their credential's role. An admin or a developer of the namespace can read and write a config Secret's values. A viewer cannot read them. Cedar does not decide these API requests.

Nobody reads a Store's values through the API, `funcdctl` or funcd's log. `funcdctl get secret` shows a Store's owner, limits and status. The names of its keys can appear in the log, so a key's name must hold no secret.

## Limits and quotas

A write's JSON body, including the value, can hold at most 1 MiB. A larger write changes nothing. Deletes send no body.

A Store's [`spec.quota`](https://funcd.dev/docs/develop/services/secrets/spec.md#secretspecquota) sets its own limits:

- `maxValueBytes` limits the size of each value. When it is not set, the limit is 1 MiB.
- `maxKeyBytes` limits the size of each key. When it is not set, the limit is 1 KiB.
- `maxSize` or `maxBytes` limits the whole Store. When neither is set, there is no limit.

## Data storage

Config Secrets live in funcd's metastore. They survive a restart with `storage.mode: file`, the default, and are lost with `storage.mode: memory`. They are stored unencrypted by default. Set `secrets.encryptionKeyFile` to a file containing exactly 32 bytes to encrypt them with AES-256.

A Store's values live in funcd's KV engine, each encrypted with the same key. With `storage.mode: file`, a Store takes values only once the server has both settings:

- `kvstore.engine: badger`, which keeps the KV engine's data on disk;
- `secrets.encryptionKeyFile`. `secrets.allowUnencryptedStores: true` replaces it on a server that has no key: a Store's values are then stored unencrypted.

Keep a copy of the key file away from the server: without it, no encrypted Secret can be read. funcd refuses to start while a stored Secret needs a key that its configuration does not name. To change the key, or to encrypt a server that has none, see [Replace the key that encrypts Secrets](https://funcd.dev/docs/develop/running-funcd.md#replace-the-key-that-encrypts-secrets).

A [BackupSchedule](https://funcd.dev/docs/develop/disaster-recovery.md#choose-what-a-backup-copies) copies Stores, and a Restore loads them, also on a server with another key. No Backup copies a config Secret: keep its manifest.

## Status

A config Secret has no status. A Store's status tells whether it takes values:

```console
$ funcdctl get secret demo-token -n default -o json
```

| Phase or condition | Reason | Meaning |
| --- | --- | --- |
| `Ready` | | The Store takes and returns values. |
| `Pending` | `EncryptionKeyMissing` | The server has no key to encrypt the values with. Set `secrets.encryptionKeyFile`, or `secrets.allowUnencryptedStores: true`, and restart funcd. |
| `Pending` | `KVInMemory` | The KV engine keeps its data in memory, so a restart would lose the values. Set `kvstore.engine: badger` and restart funcd. |
| `Degraded` | `StorageUnreachable` | funcd's KV engine did not answer its last check. See [KV's Status](https://funcd.dev/docs/develop/services/kv.md#status). |
| `Encrypted` condition | `UnencryptedAllowed` | `False`: the server's configuration lets it store the values unencrypted. |

For a missing Secret or key, check the Function that uses it:

```console
$ funcdctl get function env-echo -n default -o json
```

For a local platform, add the `--server` and `--token` flags printed by `funcdctl dev` to both commands.

| Phase or condition | Reason | Meaning |
| --- | --- | --- |
| `Pending` | `SecretNotFound` | While no worker serves: a declared Secret does not exist. The message names it. |
| `Pending` | `SecretKeyMissing` | While no worker serves: a declared Secret lacks a declared key, which the message names. |
| `Failed` | `SecretResolveFailed` | While no worker serves: a bound Secret holds a value that is not UTF-8 text, or that contains a NUL byte. |
| `Degraded` | `DependencyNotReady` | A Policy forbids a read or a bound Store is not `Ready`, and the Function has served. The message names the binding, such as `secret binding "app-secret": …`. |
| `Deploying` | `DependencyNotReady` | A Policy forbids a read or a bound Store is not `Ready`, and the Function has not served yet. |
| `RevisionReady` condition | `SecretNotFound`, `SecretKeyMissing` or `SecretResolveFailed` | While a worker serves, the phase stays `Ready`, and the reason is on this condition once funcd has checked the Secrets again. |
| Any other reason | | See the [Function's Status](https://funcd.dev/docs/develop/workloads/function.md#status). |

funcd checks a Pending Function again every `controller.referentPollInterval`, 2 seconds by default. A Function with dedicated workers may show the updated Secret condition only after another change, such as a Function update or a worker stopping.

For binary data, base64-encode the data, then encode that text again for `spec.data`. Decode it once in the handler. Values written through `ctx.secret.put` or provided by the shell need only the first encoding.

## Changes and deletion

- Each read returns the current values. When bound config Secrets share a key, a read without a Secret's name returns the value of the last one in `spec.bindings.secret`. Keys of a config Secret that start with `FUNCD_` are not returned.
- Applying a config Secret's manifest replaces its data. Applying a Store's manifest, or deploying the App that declares it, changes none of its values.
- A Secret's `type` never changes. To change it, delete the Secret and create it again.
- Removing a declared key prevents new workers from starting until the key is restored. Existing workers keep serving and the Function stays Ready.
- Deleting a bound config Secret makes every read without a Secret's name fail in the Functions that bind it. New workers wait until the Secret and its declared keys exist again. Existing workers keep serving and the Function stays `Ready`.
- funcd refuses to delete a Store while a Function, a Job, a Lake or an add-on object binds it, or while it holds keys. Have a Function that may write the Store delete its keys, then remove the bindings, then delete the Store.
- A namespace Policy that forbids reading a bound Secret makes the Function's workers unready within `runtime.supervisionPeriod`, 10 seconds by default. Removing the Policy restores readiness without changing the Function.
- Changing a Secret that a Lake binds, or a Store's key that it reads, replaces the Lake's engine. See [Lake](https://funcd.dev/docs/develop/services/lake.md#changes-and-deletion).
- A Function that owns Stores shares workers only with Functions that own the same Stores. Changing ownership can move it to other workers.
- Deleting a Function, Workflow or App does not delete a Secret that it only names. A Store that it declares with `type: Store` follows its [`deletion`](#declare-a-store-in-an-app).

## CLI errors

| Error | Action |
| --- | --- |
| `no node interpreter found for the node handler` | Put Node.js on the `PATH`, or set `FUNCD_NODE` to the path of `node`. With Docker or nerdctl, `funcdctl dev --containers` needs no Node.js. |
| `no python interpreter found for the python handler` | Put Python 3.12 or later on the `PATH` as `python3`, or set `FUNCD_PYTHON` to its path. With Docker or nerdctl, `funcdctl dev --containers` needs no Python. |
| `cannot load the runtime shim (needs Python ≥3.12; set FUNCD_PYTHON)` | Put Python 3.12 or later on the `PATH` as `python3`, or set `FUNCD_PYTHON` to its path. With Docker or nerdctl, `funcdctl dev --containers` needs no Python. |
| `… declares Secret <secret> with key <key>; set it in the shell … or under dev.env in funcdctl.config.yaml` | No file of the folder defines a Secret that a Function declares, and no source holds the key. Set the key as [Run it locally](#run-it-locally) explains, or add the Secret's file. |

## Run it locally

`funcdctl dev` keeps Secrets in memory. With `--persist`, it stores config Secrets unencrypted under `.funcd-dev/metastore`, and a Store's values encrypted under `.funcd-dev/kv`, with a key that it creates once in `.funcd-dev/secrets.key`. `--persist-to` sets another folder. Keep that folder out of version control. Delete the whole folder after stopping the platform to clear all local state: without its `secrets.key`, a Store's values cannot be read.

Each startup or file reload reapplies the folder's Secret manifests. A config Secret returns to the values of its file. A Store keeps what Functions wrote, across reloads, and across restarts with `--persist`. Ownership and writer roles are enforced locally too.

For a declared config Secret without a manifest, funcdctl reads each declared key from the shell, then `dev.envFile`, then `dev.env` in `funcdctl.config.yaml`. A missing key stops startup. See [funcdctl dev](https://funcd.dev/docs/develop/tools/funcdctl/spec.md#funcdctl-dev).

From the funcd-typescript repository root, run the example with values from the shell:

```console
$ rm examples/env-echo/secret.yaml
$ API_KEY=from-shell SHARED=also-from-shell funcdctl dev examples/env-echo --gport 8080
```

In another terminal, call the Function:

```console
$ curl -s -X POST http://127.0.0.1:8080/function/env-echo
{"config":"prod","secret":"from-shell","shared":"also-from-shell"}
```

Press Ctrl-C to stop, then run `git checkout examples/env-echo/secret.yaml` to restore the file.

## Examples

- [env-echo](https://github.com/pyvvo/funcd-typescript/tree/main/examples/env-echo): read Secret values and a ConfigMap setting.
- secret-writer: [TypeScript](https://github.com/pyvvo/funcd-typescript/tree/main/examples/secret-writer) and [Python](https://github.com/pyvvo/funcd-python/tree/main/examples/secret-writer). Write and delete a key of a Store, then grant another Function access.
