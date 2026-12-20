---
title: "Your AI Agent Has Network Access. Where Can It Go?"
meta_title: "Kubernetes NetworkPolicy for AI Agents: A Practical Design"
description: "An AI agent that can browse can be talked into going elsewhere. How we bounded agent workloads with Kubernetes NetworkPolicy, and where that stops."
date: 2025-12-15T12:00:00+02:00
image: "https://i.ibb.co/dXftDDY/ai-agent-network-isolation-hero.jpg"
categories:
  - "Platform Engineering"
tags:
  - "kubernetes"
  - "network-policy"
  - "ai-agents"
  - "devsecops"
  - "helm"
  - "aws"
source: "ai-ml"
draft: true
author: "Oren Sultan"
---

<!-- image_prompt:archive index=1 role=cover id=ai-agent-network-isolation-hero b64=V2lkZSBpbGx1c3RyYXRpb24gb2YgYSBzbWFsbCByb2JvdCBpbnNpZGUgYSBnbGFzcyBlbmNsb3N1cmUgd2l0aCBhIGZldyBjbGVhcmx5IGxhYmVsZWQgZG9vcnMsIG1vc3QgY2xvc2VkLCBjbGVhbiB0ZWNobmljYWwgc3R5bGUsIDE2Ojku -->


## TL;DR

An AI agent with network access is a workload that decides at runtime where to connect. Prompts are not a security boundary. We gave each agent workload explicit rules for who can call it and where it can connect, blocked the cloud metadata endpoint, and gave it its own identity. NetworkPolicy gets you far, but not all the way.

*Narrated by an AI version of my voice.*

<audio controls preload="none" src="/audio/ai-agent-network-isolation.m4a"></audio>

## The risk

One of our customers runs autonomous AI agents that have to reach external sites to do their job. That is the whole product.

It also means an agent reads content that nobody on the team wrote. A page can contain instructions, and a model can follow them. That is prompt injection, and it turns a helpful agent into someone else's hands inside your cluster.

In a default Kubernetes setup, those hands reach a lot:

- **Other pods.** Without a NetworkPolicy, any pod can call any other pod, including internal services that trust their neighbors.
- **Cloud credentials.** A pod that can reach the metadata service at `192.0.2.10` (a placeholder address in this post) may be able to obtain the node's role.
- **Data stores.** Queues, caches and databases are only a connection away.
- **The way out.** Whatever the agent reads inside, it can send to any address outside.

One poisoned web page could become a problem for the whole cluster and the cloud account behind it.

## Why we needed this solution

The easy answers did not work. "Deny all egress" would have broken the product. A better system prompt lowers the odds but guarantees nothing, and I would not bet production credentials on it.

So we asked a different question: if the agent is fully convinced to misbehave, what can it physically reach? We wanted the answer to be short, written in code, and reviewable in a pull request.

## Question one: who can call it?

The design has a gateway in front, the agent workloads behind it, and a few workers that do the risky things such as browsing.

- The agent accepts traffic **only from the gateway**.
- The browser worker accepts **no inbound pod traffic at all**. It takes work from a message queue.

The second one is my favorite. A worker that pulls jobs does not need a listening door for its neighbors.

## Question two: where can it go?

Every service declares its own egress rules in its Helm values, and one shared chart renders the NetworkPolicy. Reviewing what a service can reach means reading one block in one file.

A simplified example:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: agent
spec:
  podSelector:
    matchLabels:
      app: agent
  policyTypes: [Ingress, Egress]
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: gateway      # nobody else gets to call the agent
  egress:
    - to:                       # DNS, or nothing else resolves
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
      ports:
        - { protocol: UDP, port: 53 }
        - { protocol: TCP, port: 53 }
    - to:                       # the queue it works from
        - podSelector:
            matchLabels:
              app: queue
      ports:
        - { protocol: TCP, port: 5672 }
    - to:                       # the internet, minus what it must never touch
        - ipBlock:
            cidr: 0.0.0.0/0
            except:
              - 192.0.2.10/32        # placeholder: put your cloud's metadata IP here
      ports:
        - { protocol: TCP, port: 80 }
        - { protocol: TCP, port: 443 }
```

<!-- image_prompt:archive index=2 b64=U2ltcGxlIG5ldHdvcmsgZGlhZ3JhbTogZ2F0ZXdheSB0byBhZ2VudCBhbGxvd2VkLCBvdGhlciBwb2RzIHRvIGFnZW50IGJsb2NrZWQsIGFnZW50IHRvIHF1ZXVlIGFuZCBpbnRlcm5ldCBhbGxvd2VkLCBhZ2VudCB0byBtZXRhZGF0YSBzZXJ2aWNlIGJsb2NrZWQuIDE2Ojku -->
![Simple network diagram: gateway to agent allowed, other pods to agent blocked, agent to queue and internet allowed, a...](https://i.ibb.co/vCPBd8C0/img-2.jpg)

## The line that matters most

In this post, `192.0.2.10` stands in for the instance metadata service. Replace it with your cloud provider's documented address, or the rule protects nothing. From a pod that can reach it, an attacker may be able to obtain the node's cloud credentials. An agent that fetches URLs on request is exactly the thing you do not want near that address.

Block it in the policy, and do not stop there. On AWS, require IMDSv2 with a hop limit of 1, so the node protects itself even if a policy is wrong. If you run IPv6, cover that metadata address too.

Then give every workload its own service account and cloud role. On EKS that is IRSA. If one agent is compromised, you lose what that role can do, not what the node can do.

## Where NetworkPolicy stops

This is the part I would not skip in a design review.

- **It filters IPs and ports, not domains.** "Only these customer sites" cannot be expressed with standard NetworkPolicy.
- **A broad internet rule is broad.** `0.0.0.0/0` on 443 also matches private addresses unless you exclude them. Add your VPC, pod and service ranges to `except`, then allow what you need explicitly.
- **It needs enforcement.** Without a network plugin that implements it, the object is accepted and nothing happens. Test it: run a pod and try the connection that should fail.
- **Rules are additive.** A second policy selecting the same pod can only open more.
- **DNS is a channel.** Allowing resolution allows some data to leave through it.

## The policy is written. Is it enforced?

Three things can quietly undo the work above, especially on EKS:

- **Enforcement has to be switched on.** With the Amazon VPC CNI you enable it explicitly (`enableNetworkPolicy`).
- **Mind the startup gap.** In the default "standard" mode, a new pod is default-allow until its policies are in place. "Strict" mode starts it default-deny, and then every destination it needs must be in a policy.
- **Allowed paths still leak.** An injected agent can send data to a destination you permit. Network rules limit the damage; they do not stop the injection.

For domain-based egress rules, EKS Auto Mode now offers [DNS-based network policies](https://docs.aws.amazon.com/eks/latest/userguide/auto-net-pol.html).

## What I would add next

For domain-level control, put an egress proxy in the path and allow the agent to reach only the proxy, or use FQDN policies such as the ones Cilium offers. A proxy also gives you a log of every destination, which is what you want during an incident.

## Conclusion

Assume the agent will, at some point, try to do the wrong thing. Then make sure the network and the identity layer give it very little to work with.

Start small: pick one agent workload, write down everything it needs to reach, and deny the rest. The list is usually shorter than you expect, and writing it teaches you something about your own system.

## Further reading

- [Kubernetes: Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [AWS: IAM roles for service accounts](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html)
- [AWS: Kubernetes network policies on EKS](https://docs.aws.amazon.com/eks/latest/userguide/cni-network-policy.html)
- [Cilium: DNS-based policies](https://docs.cilium.io/en/stable/security/policy/language/#dns-based)

---

*Found this useful? Follow me on [LinkedIn](https://www.linkedin.com/in/orensultan/) or [Medium](https://medium.com/@orensultan) for more on platform engineering and agentic AI/DevOps.*

<!-- SOCIAL SNIPPETS
LinkedIn:
An AI agent with network access decides at runtime where to connect. Prompts are not a security boundary.
With one of our customers we asked: if the agent is convinced to misbehave, what can it physically reach?
Three things helped: explicit ingress and egress rules per workload, a blocked cloud metadata endpoint, and one identity per service. Also worth knowing where NetworkPolicy stops: no domain filtering, and nothing is enforced without a plugin that supports it.
[link]
#Kubernetes #DevSecOps #AIAgents #PlatformEngineering

X: Prompts are not a security boundary. Decide what your AI agent can physically reach: ingress, egress, metadata endpoint, identity. [link] #Kubernetes #DevSecOps

Facebook: If an AI agent gets talked into something it should not do, where can it actually connect? A short practical write-up on bounding agent workloads in Kubernetes. [link]

Instagram: Your AI agent has network access. Where can it go? Link in bio. #kubernetes #devsecops #aiagents #cloudnative #platformengineering
-->
