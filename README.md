# multus-sip-stack

![License](https://img.shields.io/github/license/iamashraf/multus-sip-stack)

A SIP voice stack on ordinary Kubernetes: Kamailio dispatches calls to FreeSWITCH, with no `hostNetwork` and no privileged pods. Multus gives the voice-node tier a real address on the voice VLAN, so SIP and RTP reach the SBC with the right IPs.

[Interactive runtime architecture diagram](https://iamashraf.github.io/multus-sip-stack/runtime-architecture.html): the call path, trust boundaries, membership and drain.

## Why this exists

Kubernetes Services, kube-proxy and overlay NAT rewrite addresses. A SIP call carries IPs inside SIP and SDP, so rewritten addresses break signaling or media. The usual fix is `hostNetwork`, which gives up scheduling and isolation.

This project keeps every pod a normal workload. Kamailio and FreeSWITCH get a second interface on the voice VLAN through Multus. The SBC sends RTP straight to FreeSWITCH, so no media relay runs in the cluster ([ADR 002](dev-docs/adr/002-remove-rtpengine.md)).

## Features

- No `hostNetwork`, no privileged pods.
- Direct RTP between the SBC and FreeSWITCH over the voice VLAN.
- No pod-network IP leaks into SIP or SDP, checked from a real capture. Kamailio `topos` hides internal Via and Record-Route headers ([ADR 003](dev-docs/adr/003-topos-state-store.md)).
- Dispatcher membership follows Kubernetes EndpointSlices, never a hand-edited list.
- A call in progress blocks pod termination until it ends or a bounded timeout passes.
- One set of Helm charts for the local lab and production. Only `environments/local/values.yaml` differs.

## How a call flows

```mermaid
flowchart LR
  SBC[SBC] -- SIP --> K[Kamailio a/b]
  K -- SIP --> F[FreeSWITCH]
  SBC <-. RTP, voice VLAN .-> F
  S[dispatcher-sync] -- EndpointSlice --> K
```

| Component | Role | Network |
|---|---|---|
| SBC | Session border controller (SIPp stand-in locally) | Voice VLAN |
| Kamailio (`kamailio-a`, `kamailio-b`) | SIP dispatcher, static IP | Voice VLAN and pod network |
| FreeSWITCH | Media server, anchors RTP with the SBC directly | Voice VLAN and pod network |
| dispatcher-sync | Polls FreeSWITCH's EndpointSlice, keeps Kamailio's dispatcher list in sync | Pod network only |

Full design and build order: [dev-docs/architecture.md](dev-docs/architecture.md).

## Quick start

The local lab is a kind cluster that mirrors the production network shape on one laptop.

```
cd local
make up       # kind cluster, voice network + sbc container, Multus + Whereabouts
make test     # harness self-test: SIPp loopback inside the sbc container
make down     # full teardown
```

See [dev-docs/local-lab.md](dev-docs/local-lab.md) for the node layout, Podman-on-macOS notes, and differences from production.

## Verify the call path

A SIP 200 OK does not prove audio flows. Three scripts check the media path:

- `test/sipp/media-flow-check.sh [kamailio-net1-ip]` plays a real recording and confirms RTP reaches FreeSWITCH's voice-VLAN address directly.
- `local/check-addresses.sh <pcap>` fails if any pod-network IP leaked into SIP or SDP. The capture must come from a real endpoint, not a bystander container.
- `local/capture.sh [iface]` takes that capture inside the sbc container.

Committed call recordings (pcap, audio, packet rates) are in [test/sipp/recordings](test/sipp/recordings). Details and an [interactive call-flow diagram](https://iamashraf.github.io/multus-sip-stack/e2e-call-verification.html): [dev-docs/verification.md](dev-docs/verification.md).

## Design principles

- No `hostNetwork` and no privileged pods, unless an exception is called out explicitly.
- A pod owns its address: the IP in SDP and the source IP of every packet match, in both directions.
- Dispatcher membership comes from Kubernetes EndpointSlices.
- A call in progress blocks termination.

## Status

`dispatcher-sync` (a Python poll loop) keeps Kamailio's dispatcher list in sync. The `lab` environment for RKE2 is reserved and not built.

## Concepts

| Term | What it is | Learn more |
|---|---|---|
| SBC | The signaling and media boundary a carrier exposes to the outside world | [Wikipedia](https://en.wikipedia.org/wiki/Session_border_controller) |
| SIP | The protocol that sets up, modifies, and tears down a call | [RFC 3261](https://www.rfc-editor.org/rfc/rfc3261) |
| SDP | A description of a media session (codecs, IPs, ports) inside SIP's offer and answer exchange | [RFC 8866](https://www.rfc-editor.org/rfc/rfc8866) |
| RTP | The protocol that carries the actual audio once a call is set up | [RFC 3550](https://www.rfc-editor.org/rfc/rfc3550) |
| Voice VLAN | A network segment that carries only SIP and RTP traffic, isolated from everything else | [Wikipedia (802.1Q)](https://en.wikipedia.org/wiki/IEEE_802.1Q) |
| Multus | A Kubernetes CNI meta-plugin that lets one pod attach more than one network interface | [multus-cni](https://github.com/k8snetworkplumbingwg/multus-cni) |
| NetworkAttachmentDefinition (NAD) | The CRD that tells Multus how to wire up an extra interface | [how-to-use.md](https://github.com/k8snetworkplumbingwg/multus-cni/blob/master/docs/how-to-use.md) |
| ipvlan and macvlan | Linux virtual interfaces this project's NADs use to put a pod on the voice VLAN without a full virtual switch | [CNI plugins](https://www.cni.dev/plugins/current/main/ipvlan/) |
| Whereabouts | The IPAM plugin that hands out voice-VLAN IPs cluster-wide without clashes | [whereabouts](https://github.com/k8snetworkplumbingwg/whereabouts) |
| EndpointSlice | Kubernetes' own live list of which pod IPs back a Service | [Kubernetes docs](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/) |
| hostNetwork | A pod mode that shares the host's network namespace instead of getting its own | [Kubernetes docs](https://kubernetes.io/docs/concepts/cluster-administration/networking/) |
| Kamailio | The open-source SIP server acting as the dispatcher here | [kamailio.org](https://www.kamailio.org/w/) |
| FreeSWITCH | The open-source media server that answers calls and plays audio | [freeswitch.org](https://freeswitch.org/) |

## Repo layout

- `charts/`: one Helm chart per piece: `dispatcher-sync`, `freeswitch`, `kamailio`, `voice-network`.
- `config/`: Dockerfiles, entrypoints and app config the charts deploy.
- `environments/`: one `values.yaml` per environment. Only `local` exists.
- `local/`: kind-based local lab (compose network, SIPp SBC, helper scripts).
- `test/`: verification scripts, manifests and recordings.
- `dev-docs/`: architecture, local lab, prerequisites, verification, versions, and ADRs.
- `docs/`: published interactive diagrams.

## License

[MIT](LICENSE)
