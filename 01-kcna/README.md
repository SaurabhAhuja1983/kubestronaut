# KCNA: Kubernetes and Cloud Native Associate

- **Format:** online, proctored (PSI), multiple-choice, **90 min**. About 60 questions; 75% to pass. One free retake.
- **Valid:** 2 years.
- **Exam booked:** **Sat Dec 12, 2026, 8:00 AM PT** (online proctored)
- **Status:** 🟡 studying

## Curriculum (official weights)
| Domain | Weight | Subtopics |
|---|---|---|
| Kubernetes Fundamentals | **44%** | Core concepts, administration, scheduling, containerization |
| Container Orchestration | **28%** | Networking, security, troubleshooting, storage |
| Cloud Native Application Delivery | **16%** | Application delivery (CI/CD, GitOps), debugging |
| Cloud Native Architecture | **12%** | Observability, the cloud native ecosystem and principles, the cloud native community and collaboration |

Source: [LF KCNA page](https://training.linuxfoundation.org/certification/kubernetes-cloud-native-associate/) · [cncf/curriculum](https://github.com/cncf/curriculum)

## Topic checklist (mark ✅ when confident)
**Kubernetes Fundamentals (44%)**: daily work, so mostly review
- [ ] Control plane components: kube-apiserver, etcd, kube-scheduler, kube-controller-manager, cloud-controller-manager
- [ ] Node components: kubelet, kube-proxy, container runtime (containerd, CRI-O)
- [ ] Objects: Pod, ReplicaSet, Deployment, StatefulSet, DaemonSet, Job, CronJob, Service, Namespace, ConfigMap, Secret
- [ ] The API: groups and versions, `kubectl api-resources`, declarative vs imperative, CRDs and operators
- [ ] Scheduling: requests and limits, nodeSelector, affinity and anti-affinity, taints and tolerations, priority
- [ ] Containers: images, layers, registries, OCI image and runtime specs

**Container Orchestration (28%)**
- [ ] Networking: the pod network model, CNI, Service types (ClusterIP, NodePort, LoadBalancer, ExternalName), Ingress, Gateway API, DNS (CoreDNS), NetworkPolicy
- [ ] Service mesh basics: sidecar vs ambient, mTLS, traffic splitting (Istio, Linkerd)
- [ ] Security: RBAC, ServiceAccounts, Pod Security Standards (privileged, baseline, restricted), securityContext, Secrets
- [ ] Storage: Volumes, PV, PVC, StorageClass, dynamic provisioning, CSI, access modes
- [ ] Troubleshooting: `kubectl describe`, logs, events, `exec`, CrashLoopBackOff, ImagePullBackOff, Pending pods

**Cloud Native Application Delivery (16%)**
- [ ] CI/CD vs GitOps (push vs pull), Argo CD, Flux
- [ ] Helm (charts, releases), Kustomize
- [ ] Deployment strategies: rolling, blue/green, canary
- [ ] Debugging: probes (liveness, readiness, startup), ephemeral containers / `kubectl debug`

**Cloud Native Architecture (12%)**: likely weak spots, because these are CNCF trivia
- [ ] Observability: metrics, logs, traces; Prometheus (pull model, PromQL basics), OpenTelemetry, Jaeger, Fluentd/Fluent Bit, Grafana
- [ ] Autoscaling: HPA, VPA, Cluster Autoscaler, KEDA
- [ ] Serverless: Knative, functions-as-a-service, scale to zero
- [ ] Open standards: OCI, CRI, CNI, CSI, SMI
- [ ] CNCF: project maturity levels (Sandbox → Incubating → Graduated), TOC, TAGs, SIGs, the KEP process
- [ ] Roles and personas: SRE, DevOps, platform engineer, cloud architect, DevSecOps; SLO, SLI, SLA
- [ ] Cloud native principles: immutable infrastructure, microservices, the 12-factor app, declarative APIs, cost management (FinOps)

## Resources
**Core (free), in the order you'll use them**
1. [KCNA curriculum (cncf/curriculum)](https://github.com/cncf/curriculum): the official topic list. Use it as the checklist.
2. [Kubernetes docs: Concepts](https://kubernetes.io/docs/concepts/): read only the weak spots (Gateway API, storage/CSI, Pod Security Standards, autoscaling).
3. [CNCF Glossary](https://glossary.cncf.io/): ⭐ short definitions of cloud-native terms (immutable infrastructure, service mesh, GitOps, observability…). Covers much of the Cloud Native Architecture domain.
4. [CNCF Landscape](https://landscape.cncf.io/) + [CNCF projects page](https://www.cncf.io/projects/): which projects are Graduated / Incubating / Sandbox and what each one does (Prometheus, Fluentd, Jaeger, Argo, Flux, Envoy, Linkerd, Istio, Knative, KEDA, Helm, containerd, CoreDNS, etcd).
5. [CNCF TOC / project maturity process](https://github.com/cncf/toc): how projects move through the levels; what TAGs and SIGs are.

**Video (optional, pick sections only)**
- freeCodeCamp's full KCNA course on YouTube (Andrew Brown / ExamPro): watch only the cloud native architecture, observability and delivery sections at 1.5x.
- KodeKloud KCNA course (paid subscription): short lessons, plus mock exams.

**Practice tests (most important in the last 2 days)**
- KodeKloud KCNA mock exams, or a highly rated Udemy "KCNA practice exams" set (check the reviews and the last-updated date: the curriculum changed recently).
- Community study guides on GitHub (search "KCNA study guide"), for question-style notes.
- Goal: 85%+ on two different tests before Dec 5.

**Not needed for KCNA:** killer.sh (that's for the hands-on exams), a local cluster, paid courses beyond one practice-test set.

## Study plan (about 5–6 hours total)
| Day | Time | Focus |
|---|---|---|
| Sun Nov 29 – Wed Dec 2 | 1 h | Curriculum + checklist above; mark weak spots. Choose a practice-test set |
| Thu Dec 3 – Sun Dec 6 | 2 h | Cloud Native Architecture: CNCF Glossary + Landscape (projects and maturity levels), open standards, observability, autoscaling |
| Dec 7–11 (travel week) | 30 min/day, light | K8s docs on weak spots: GitOps/Helm, Gateway API, CSI, service mesh, Pod Security Standards. Flashcards on the flight |
| Thu Dec 10 | 1 h | Practice test #1. Review every wrong answer |
| Fri Dec 11 (evening, back home) | 30 min | Practice test #2 (aim for 85%+). PSI system check. Sleep early |
| **Sat Dec 12, 8:00 AM** | 90 min | **Exam** |

## Exam-day checklist
- [ ] Use a personal laptop (corporate-managed laptops often block the PSI browser); install and test the PSI Secure Browser the day before
- [ ] Government photo ID (passport)
- [ ] Clean desk, closed door, no second monitor, phone out of reach
- [ ] Log in 15 min early, at 7:45 AM (check-in includes a room scan)
- [ ] Flag hard questions and come back later; 90 sec per question is plenty

## Practice log
| Date | What | Score / notes |
|---|---|---|

## Result
