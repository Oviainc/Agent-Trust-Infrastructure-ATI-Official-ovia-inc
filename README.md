*Picture: this repository holds no image assets of its own, so the header carries none rather than an invented one.*

> Fork reference note: this repository is a fork of [CalPolyPomonaCS/Agent-Trust-Infrastructure-ATI-Official](https://github.com/CalPolyPomonaCS/Agent-Trust-Infrastructure-ATI-Official). Upstream code is unchanged from the fork point. OVIA additions are this header and the repository metadata only. Credit to the Cal Poly Pomona CS authors; the Apache License 2.0 is preserved in LICENSE.

# Agent Trust Infrastructure (ATI), on the OVIA shelf

## OVIA Inc Studio Lab

OVIA is a studio and a lab that designs, builds and runs technology for anyone, in any domain: technology that answers, learns, creates, immerses, protects and lasts, all of it managed end to end.

Agent Trust Infrastructure, ATI, is a checking layer for AI agents that call agents in other organisations. Each organisation runs its own certificate authority, keeps a list of partner organisations it trusts, and puts a small proxy in front of each agent. Before a request reaches the agent, the proxy verifies identity and trust, attestation of the caller's model, tools and system prompt, and policy, with default deny, and writes every decision into a signed, hash-chained audit log. The agent behind the proxy needs no changes.

The seat on the shelf is the security line. Managed agent operations eventually cross organisational boundaries, and the crossing is where identity, attestation and proof stop being theory. ATI works that seam with existing token formats, WIMSE workload identity, per-request proofs and EAT attestation, and its audit log speaks directly to the records and proof side of the OVIA data line: a signed account of who called, with what, and what was decided. The fork is held for evaluation against the security offers, and the upstream documentation follows in full.

## Story

ATI comes out of Cal Poly Pomona's computer science programme, published as a working reference implementation rather than a paper sketch: a command-line tool that initialises an organisation, issues agent credentials, adds trust, writes policy, and serves the verifying proxy, with a quickstart that runs two organisations against each other on one machine. Its design choices are the interesting part. Identity is separated from attestation, attestation from policy, and every decision lands in a log a third party can verify, so a refusal can be shown, not just asserted.

The fork joined the collection in November 2026 as the cross-organisation trust seat. We evaluate how its checks map onto agent-to-agent work in the A2A and MCP shapes, since the proxy pattern, placed in front of an unchanged agent, is the deployment form most likely to survive contact with real estates.

## Français

Ce dépôt est un fork de CalPolyPomonaCS/Agent-Trust-Infrastructure-ATI-Official, dont le code reste inchangé depuis le point de fork; les ajouts OVIA se limitent à cet en-tête et aux métadonnées du dépôt. OVIA is a studio and a lab that designs, builds and runs technology for anyone, in any domain: technology that answers, learns, creates, immerses, protects and lasts, all of it managed end to end. ATI est une couche de vérification pour les agents IA qui appellent des agents dans d'autres organisations: chaque organisation exploite sa propre autorité de certification et place un petit proxy devant chaque agent, qui vérifie l'identité, l'attestation du modèle, des outils et du prompt système, ainsi que la politique, refus par défaut, et inscrit chaque décision dans un journal signé et chaîné par hachage. Le fork siège sur l'étagère sécurité, pour évaluation face à nos offres de sécurité des agents. Licence Apache 2.0 conservée, crédit aux auteurs de Cal Poly Pomona CS.

## Español

Este repositorio es un fork de CalPolyPomonaCS/Agent-Trust-Infrastructure-ATI-Official, cuyo código permanece sin cambios desde el punto de fork; las adiciones de OVIA se limitan a este encabezado y a los metadatos del repositorio. OVIA is a studio and a lab that designs, builds and runs technology for anyone, in any domain: technology that answers, learns, creates, immerses, protects and lasts, all of it managed end to end. ATI es una capa de verificación para agentes de IA que llaman a agentes en otras organizaciones: cada organización opera su propia autoridad de certificación y coloca un pequeño proxy delante de cada agente, que verifica la identidad, la atestación del modelo, las herramientas y el prompt del sistema, además de la política, con denegación por defecto, y registra cada decisión en un diario firmado y encadenado por hash. El fork ocupa la estantería de seguridad, para su evaluación frente a nuestras ofertas de seguridad de agentes. Licencia Apache 2.0 conservada, crédito a los autores de Cal Poly Pomona CS.

---

# Agent-Trust-Infrastructure (ATI)

Checks for AI agents that call agents in other organizations. Each org runs its
own certificate authority, keeps a list of partner orgs it trusts, and puts a
small proxy in front of each agent. The proxy checks every incoming request
before the agent sees it:

1. **Identity and trust.** The caller's credential comes from a trusted partner's
   CA, for that partner's own agents, and this exact request was signed by the
   caller and is not a replay.
2. **Attestation.** The caller's model, tools, and system prompt match what its
   own org approved.
3. **Policy.** A rule allows this org and role to take this action. Default deny.
4. **Audit.** Every decision goes into a signed, hash-chained log.

The agent behind the proxy needs no changes.

## Quickstart

Install from a clone:

```
git clone https://github.com/CalPolyPomonaCS/Agent-Trust-Infrastructure-ATI-Official.git && cd Agent-Trust-Infrastructure-ATI-Official
python3 -m venv .venv && . .venv/bin/activate
pip install ".[server]"

ati --home org2 init --domain org2.example
ati --home org1 init --domain org1.example | tail -1 > org1.json
ati --home org2 trust-add org1.json
ati --home org2 policy-add --org org1.example --role advising --action "POST /a2a"

echo "You are the Advising agent." > prompt.txt
ati --home org1 agent-issue --role advising \
    --model openai/gpt-4o-mini --tool db_read --prompt-file prompt.txt
```

Any HTTP agent works behind the proxy. For a test, save this as `agent.py`:

```python
from starlette.applications import Starlette
from starlette.responses import JSONResponse
from starlette.routing import Route

async def a2a(request):
    return JSONResponse({"agent": "Org 2 registrar", "caller": request.headers.get("x-ati-peer-org"),
                         "role": request.headers.get("x-ati-peer-role"), "request": await request.json()})

app = Starlette(routes=[Route("/a2a", a2a, methods=["POST"])])
```

In two more terminals, start org2's agent and the proxy in front of it:

```
uvicorn agent:app --port 9000
ati --home org2 serve --upstream http://127.0.0.1:9000 --port 8443 \
    --public-url http://127.0.0.1:8443 --require-attestation
```

Then org1 calls org2, and org2 checks its log:

```
ati --home org1 call --role advising POST http://127.0.0.1:8443/a2a \
    --data '{"q":"transfer credits"}' \
    --model openai/gpt-4o-mini --tool db_read --prompt-file prompt.txt
ati --home org2 audit-verify
```

The call returns the agent's reply. A changed prompt or a caller with no
identity is refused before the agent sees it.

## Formats

ATI uses existing token formats, all Ed25519-signed JWTs:

- `Workload-Identity-Token`: the agent's identity, a WIMSE WIT ([draft-ietf-wimse-workload-creds](https://datatracker.ietf.org/doc/draft-ietf-wimse-workload-creds/)) that also records the approved runtime.
- `Authorization: WPT ...`: a per-request proof, a WIMSE WPT ([draft-ietf-wimse-wpt](https://datatracker.ietf.org/doc/draft-ietf-wimse-wpt/)) bound to the receiver, method, path, and body.
- `ATI-Attestation`: the agent's current model, tools, and prompt hash, an EAT ([RFC 9711](https://www.rfc-editor.org/rfc/rfc9711)) bound to that request.

For **A2A**, declare `urn:ati:a2a-extension:v1` as a required extension in the
agent card and leave the card public with `--public-path /.well-known/agent-card.json`.
For **MCP**, put the proxy in front of a Streamable HTTP server; the server should
not also require its own OAuth token, since the WPT uses the `Authorization` header.

## Repository

- `src/ati/`: the package. `tests/`: unit tests (`pip install -e ".[server,test]" && pytest`).

License: Apache-2.0. The software is provided "as is", without warranty of any kind; you use it at your own risk. See [LICENSE](LICENSE).
