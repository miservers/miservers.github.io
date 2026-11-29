---
layout: default
title: Openshift
parent:  Openshift
nav_order: 1
---

### Operateurs

**Opérateurs installés**: `oc get operators`

**Opérateurs via OLM**:  `oc get subscription -A`

**État des opérateurs cluster**: `oc get clusteroperators`

### LM — Operator Lifecycle Manager
C'est le gestionnaire d'opérateurs d'OpenShift. Il automatise l'installation, la mise à jour et la gestion des opérateurs.

**Catalogues disponibles**: `oc get catalogsource -n openshift-marketplace`
```
NAME                  DISPLAY               TYPE   PUBLISHER   AGE
certified-operators   Certified Operators   grpc   Red Hat     8d
community-operators   Community Operators   grpc   Red Hat     8d
redhat-marketplace    Red Hat Marketplace   grpc   Red Hat     8d
redhat-operators      Red Hat Operators     grpc   Red Hat     8d
```

**Opérateurs disponibles**: `oc get packagemanifest -n openshift-marketplace`

**Opérateurs installés**: `oc get csv -A`

**Subscriptions actives**: `oc get subscription -A`

### Routes, Ingress
**Ingress** : `oc create ingress nginx-ingress --rule="nginx.safarit.local/=nginx-svc:8080" --class=openshift-default`

**HTTPRoute** : Il faut un GatewayClass(ex: OVN Kubernetes). Le mieux c'est d'utiliser les Routes natif d'Openshift

### HAProxy = Ingress Controller
Le Pod HAProxy : `oc get po -n openshift-ingress`

Creation de route: `oc expose service nginx-svc --name nginx-route --hostname nginx.safarit.local`

```bash
oc exec router-default-5695644746-644n9 -n openshift-ingress  -- cat /var/lib/haproxy/conf/haproxy.config

    backend be_http:proj1:nginx-route
    mode http
    option redispatch
    option forwardfor
    balance random

    timeout check 5000ms
    http-request add-header X-Forwarded-Host %[req.hdr(host)]
    http-request add-header X-Forwarded-Port %[dst_port]
    http-request add-header X-Forwarded-Proto http if !{ ssl_fc }
    http-request add-header X-Forwarded-Proto https if { ssl_fc }
    http-request add-header X-Forwarded-Proto-Version h2 if { ssl_fc_alpn -i h2 }
    http-request add-header Forwarded for=%[src];host=%[req.hdr(host)];proto=%[req.hdr(X-Forwarded-Proto)]
    cookie 26b63c9e3e11c97f5edf4ca8df25180e insert indirect nocache httponly
    server pod:nginx:nginx-svc::10.129.0.20:80 10.129.0.20:80 cookie c4b058d6543f222771e173255f52defc weight 1
```

Et l'url est inséré ici:
```bash
oc exec router-default-5695644746-644n9 -n openshift-ingress  -- cat /var/lib/haproxy/conf/os_http_be.map
   
    ^nginx\.safarit\.local\.?(:[0-9]+)?(/.*)?$ be_http:proj1:nginx-route
```