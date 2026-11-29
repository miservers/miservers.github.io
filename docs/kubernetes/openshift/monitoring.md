---
layout: default
title: Monitoring
parent: OpenShift
nav_order: 3
---


### Enable user workload monitoring => Enable Prometheus/Thanos/AlertManager

~~~yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: cluster-monitoring-config
  namespace: openshift-monitoring
data:
  config.yaml: |
    enableUserWorkload: true
~~~

This install Prometheus, Thanos ans AlertManager
` oc get po -n openshift-monitoring`

**Accès UI**: Use `ocp console>Obeserve` as administrator to see metrics