# Copyright 2026 CIQ, Inc. All rights reserved.
---
id: "ciq/ml_and_ai/opencode"
name: "OpenCode"
category: "ML_AND_AI"
tags:
- ai
- agent
- coding agent
- LLM
- OpenAI API
- development
---
This workflow runs [OpenCode](https://opencode.ai), a coding agent, as a
Fuzzball service already wired to a model served on the cluster. The agent's
files, sessions, and message history live on the workflow's volume, and the
model is reached over an OpenAI-compatible endpoint such as the one published by
the `vllm` or `litellm` entries.

```
fuzzball workflow catalog start OpenCode
fuzzball workflow catalog start OpenCode --values Endpoint=https://<endpoint-url>
fuzzball workflow catalog start OpenCode --values Endpoint=https://<public-endpoint-url>,EndpointAuth=api-key,ApiKeySecret=secret://user/vllm-proxy-key,ServiceScope=public
fuzzball workflow catalog start OpenCode --values Endpoint=https://<endpoint-url>,Model=openai/gpt-oss-20b,ApiKey=sk-...
```

`Endpoint` is optional. Left empty, the `discover-endpoint` job lists the
Fuzzball endpoints this workflow's own identity can reach and takes **every**
one annotated `ciq.com/api: openai-gateway` -- what the `litellm` entry stamps
on its endpoint, so start a gateway before starting this with no values.
Running several gateways at once is the normal case, so each becomes its own
provider and every model it serves joins the picker. A run that can see no such
endpoint at all stops, and so does one where none of them could be reached.

Discovery sends each endpoint only a token minted for that one endpoint, which
is useless anywhere else. A key is different, so `ApiKey` and `ApiKeySecret`
need `Endpoint`: the key goes to the endpoint you name and never to a
discovered one.

Discovery trusts the annotation. An endpoint another member of the
organization starts with it becomes a provider like any gateway. It can also
become the default provider, even for a model name your own gateway serves.
Prompts to it reach that member's workflow. Set `Endpoint` to use only an
endpoint you trust.

Each endpoint has its own base URL and credential, so they stay separate
providers rather than merging. With one endpoint the provider is `fuzzball`,
exactly as before; with several they are `fuzzball-1`, `fuzzball-2` and so on,
ordered by URL. An endpoint that rejects the credential is dropped with a
warning and the rest still work. One that does not answer at all is kept, since
a pool still starting up answers later, so it contributes no models to the
picker for this run.

Set `Endpoint` to pin one particular endpoint and ignore the others, or to
reach an OpenAI-compatible API outside Fuzzball, which additionally needs
`EndpointAuth=api-key`. To find one, use `fuzzball workflow endpoints list`; a
key is needed only where caller identity does not apply. A pool or gateway
started without `ApiKeySecret` or `MasterKeySecret` keeps its generated key in
its definition (`fuzzball workflow get <workflow id>`); started with one, the key
never enters the definition, so give this entry the same secret reference.

`Model` is optional and only picks the default, named as the endpoint serves it
(for the `vllm` entry, its `Model` value without the `hf://` prefix). Whichever
provider serves it becomes the default; if none advertises it, it is registered
on the first provider anyway, since an endpoint may serve a model it does not
list. Without `Model`, the first model of the first provider is the default --
so a run where nothing listed a model and `Model` is empty has no default to
set, and stops.

To see the models:

- In the client, `/models` lists the registered ones and switches between them.
- `fuzzball workflow log <workflow id> opencode` shows the list the server
  registered and which one is the default.
- The `show-server` job prints a `curl` against the endpoint's `/v1/models` for
  what the endpoint serves right now. The server reads that list once, at
  startup, so a model the endpoint gains later needs a restart of this
  workflow to become selectable.

## Attaching to the model

With the default `EndpointAuth=fuzzball-token`, the workflow authenticates to the
model endpoint itself: a `token-renewer` service mints an endpoint access token
using this workflow's own injected identity, so no user credential is stored
anywhere in the definition. The endpoint signs the caller's identity for the
LiteLLM in front of the model, which admits the request on that alone, so no key
is needed either.
A key set anyway (`ApiKey` or `ApiKeySecret`, with `Endpoint`) is still sent,
in the `x-litellm-api-key` header, which LiteLLM v1.97.0 and later honour and
the endpoint proxy leaves untouched -- and a key sent that way decides the
request, with the signed identity used only when no key is sent. That is what a
cluster whose nodes do not sign caller identity falls back to.

Set `EndpointAuth=api-key` for a third-party API or another organization's
public endpoint, where the key is sent as the bearer token and nothing is
minted. A public endpoint in your own organization works under `fuzzball-token`
like any other: the server mints its token for members of the endpoint's
organization. Under `fuzzball-token` an endpoint that refuses a token, such as
one whose workflow has ended, is logged as a warning and skipped rather than
stopping the workflow, so if it was the only one the service stops with `none of
the discovered endpoints could be reached`; the `token-renewer` log carries the
reason as a `MINT-REFUSED` or `MINT-FAILED` line.

Credentials renew on their own. A small `token-renewer` service mints each
endpoint token for `TokenLifetime` seconds (default four hours), re-mints it at
half the granted lifetime, and renews its own workflow token in the background,
so the agent keeps reaching the model without a restart. It is a service rather
than part of the server so that the agent never holds the workflow token: the
agent runs arbitrary shell, and that token mints access tokens for every
endpoint its owner can see. The copy Fuzzball injects into the server's
container is unset before OpenCode starts; only the renewer keeps and renews
one. The renewer writes only endpoint tokens to the volume, and a plugin the
entry installs in OpenCode's config directory sends the current one with every
model request. `MINTED` in the renewer's log marks each rotation and
`MINT-FAILED` a pass that kept the previous token.

## Reaching the server

The service publishes one endpoint serving both an HTTP API and a web
application, and the server enforces a password of its own at every scope,
generated at submit time and printed by the `show-server` job. That password is
not redundant with the endpoint scope: a plain service also binds its port on the
node it runs on, where no endpoint proxy stands in front of it.

The password travels in the `Authorization` header, which the endpoint proxy
consumes at every scope but `public`. The server checks a query parameter first,
so that is how a client authenticates through the endpoint URL:

```
curl "<server url>/api/session?auth_token=<base64 of opencode:PASSWORD>"
```

What that leaves per scope:

- `user`, `group`, `organization`: API clients work by appending `auth_token`, and
  requests additionally carry a Fuzzball [endpoint access
  token](https://ui.stable.fuzzball.ciq.dev/docs/advanced-features/workflow-endpoints/)
  in `Authorization`. The web application does **not** work: its own requests
  carry no query parameter and the header has already been consumed. `opencode
  attach` does not work either, for the same reason.
- `public`: Fuzzball authenticates nothing and the password is the only barrier,
  which is also what makes the browser (it prompts, user `opencode`) and
  `opencode attach <url> -p <password>` work.

Anyone who reaches the server can run shell commands and edit files inside the
container, so prefer the narrowest scope that fits and treat the password as a
real credential. The workflow's own API token is removed from the environment
before the agent starts, so a prompt injection cannot walk off with it.

## Known limitations

- *The web application cannot select these models.* As of OpenCode 1.18.23 a
  provider defined in configuration appears in the server's v1 API but not in the
  v2 API that the bundled web application queries, so the model picker offers only
  OpenCode's own hosted models. Drive the server through the v1 session API
  (`POST /session`, then `POST /session/{id}/message` with
  `{"model":{"providerID":"<provider id>","modelID":"<model id>"},"parts":[...]}`)
  or attach a local client. The provider id is `fuzzball` when one endpoint was
  discovered and `fuzzball-1` upwards when several were; the `opencode` service
  log names them.
- *Tool calling depends on the serving side.* Agentic work needs a model that
  supports tool calls and a server configured to parse them; with the `vllm`
  entry, pass the appropriate flags in `ExtraArgs` (for example
  `--tool-call-parser openai --enable-auto-tool-choice` for gpt-oss models).
  Without them the agent can converse but cannot read or edit files.
- *Private-CA clusters.* Reaching a Fuzzball endpoint over TLS relies on the node
  trust store that Fuzzball bind-mounts into workflow containers, so this entry
  needs a cluster new enough to provide it. The entry appends that CA to the
  image's public roots in a writable copy and points both TLS stacks at it
  (`SSL_CERT_FILE` for the shell's `wget`, `NODE_EXTRA_CA_CERTS` for the Bun
  runtime, which ignores `SSL_CERT_DIR`); the image's own bundle is read-only to
  the uid Fuzzball runs it under.
- *A minimal image.* It is Alpine plus the OpenCode binary: no `git`, no language
  toolchains, no compilers. The agent can read and write files and run shell
  built-ins, but a task needing a toolchain wants an image that carries one --
  override `Image` with a build of your own.

## Storage

`Volume` defaults to `ephemeral`, which destroys the workspace, the session
history, and any work in progress when the workflow stops. Name an existing
persistent volume to keep them. The working directory is `/data/workspace`.
