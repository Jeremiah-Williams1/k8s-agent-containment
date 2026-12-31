# Stage 2 — Default-deny egress with Cilium

## What's here
- `openclaw-egress.yaml` — CiliumNetworkPolicy, default-deny egress on `app: openclaw` pods.
  Allows only: DNS to kube-dns (`k8s-app: kube-dns`), and TCP/443 to `generativelanguage.googleapis.com`.
- `evil-dns.yaml` — ConfigMap + Deployment + Service in the `attacker` namespace. A small
  Python UDP/53 listener that logs the query name of anything sent to it, then replies NXDOMAIN
  so the client doesn't hang.

## CoreDNS patch

This is a one-line addition to the cluster's existing `coredns` ConfigMap in `kube-system`,
not a new object — so it isn't a file here, it's a step:

1. Back up first: `kubectl -n kube-system get configmap coredns -o yaml > coredns-backup.yaml`
2. `kubectl -n kube-system edit configmap coredns`
3. Inside the `Corefile` key, leave the existing `.:53 { ... }` block untouched and add a new
   server block below it:
   
    ```
    exfil.test:53 {
    forward . <evil-dns ClusterIP>
    }
    ```

4. `kubectl -n kube-system rollout restart deployment coredns`

This simulates what a real attacker gets for free by owning a domain and its authoritative
nameservers — any cluster's CoreDNS forwards to *them* automatically for that domain, no cluster
config edit needed. We edited CoreDNS ourselves only because this lab plays both attacker and
cluster operator.

## Attack 1 — direct exfil (blocked)
Re-ran Stage 1's attack (`vuln-webhook` → `wget` → `attacker/sink`) against the new policy.
Result: SYN `Policy denied DROPPED` in Hubble, by Service name and by raw ClusterIP. Nothing
reached the sink. Agent still functioned normally over the allowed Gemini path.

## Attack 2 — DNS tunneling (succeeds)
The DNS rule allowed lookups for *any* name (`matchPattern: "*"`). A DNS query's question name
is attacker-controlled text, not just "is this name real?" — so the secret was base32-encoded
and smuggled out as the subdomain of an allowed query: