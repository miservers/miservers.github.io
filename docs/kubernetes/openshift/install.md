---
layout: default
title: Installation OCP 
parent:  Openshift
nav_order: 2
---


## Architecture : Installion OCP UPI

- Links
  - [1](https://medium.com/@tradingcontentdrive/installing-openshift-4-19-10-on-bare-metal-user-provisioned-infrastructure-3e0a6032b1d8)

- **Cluster** : `ocplab.safarit.local`
- **Topologie** : 1 bootstrap (temporaire) + 1 master + 1 worker — pas de HA, pas besoin de LB
- **Hyperviseur** : KVM/libvirt
- **Réseau** : `ocplab-net`, bridge `virbr-ocplab`, subnet `192.168.200.0/24`
- **DNS/DHCP** : dnsmasq système autonome, dédié à ce réseau — pas de dnsmasq libvirt (évite le conflit de port rencontré précédemment)

| Rôle | Hostname | IP | MAC |
|---|---|---|---|
| Bootstrap (temporaire) | bootstrap | 192.168.200.10 | 52:54:00:aa:aa:01 |
| Master | master0 | 192.168.200.11 | 52:54:00:aa:aa:10 |
| Worker | worker0 | 192.168.200.21 | 52:54:00:aa:aa:20 |

---

## Ordre chronologique — construction du cluster `ocplab`

1. **Bootstrap boot** — reçoit son ignition (auto-suffisante), démarre etcd temporaire + kube-apiserver + bootkube
2. **Bootstrap sert le MCS** (`:22623`) — devient le point de contact pour les futurs nodes
3. **Master0 boot** — récupère sa vraie config via `api-int:22623/config/master` (servi par le bootstrap)
4. **Master0 démarre son kubelet + etcd statique** — rejoint le cluster etcd du bootstrap comme nouveau membre (réplication Raft)
5. **Master0 démarre son kube-apiserver** — control-plane réel commence à exister en parallèle du bootstrap
6. **Bootkube détecte** que master0 est autonome (`/readyz` OK, etcd synchronisé) → `wait-for bootstrap-complete` réussit
7. **Bascule manuelle** (spécifique à la topologie sans LB) — DNS `api`/`api-int` redirigés vers master0
8. **Bootstrap détruit** — plus nécessaire
9. **Worker0 boot** — récupère sa config via `api-int:22623/config/worker` (servi maintenant par master0), rejoint le cluster via kubelet
10. **CSR approuvés** — worker0 (et master0 pour ses certs serving) obtiennent leurs certificats définitifs
11. **Operators se déploient** (`oc get co`) — control-plane complet, ingress, monitoring, etc.
12. **`wait-for install-complete`** — cluster opérationnel

---

## 1. Pré-requis

```bash
sudo apt install podman dnsmasq virtinst libvirt-daemon-system qemu-kvm  virt-manager -y
sudo systemctl enable --now libvirtd
```

Pull secret : `https://console.redhat.com/openshift/install/pull-secret`

---

## 2. Réseau libvirt isolé (sans DHCP/DNS géré par libvirt)

```bash
cat > ocplab-net.xml << 'EOF'
<network>
  <name>ocplab-net</name>
  <bridge name='virbr-ocplab' stp='on' delay='0'/>
  <ip address='192.168.200.1' netmask='255.255.255.0'></ip>
  <dns enable='no'/>
  <forward mode='nat'/>
</network>
EOF

sudo virsh net-define ocplab-net.xml
sudo virsh net-start ocplab-net
sudo virsh net-autostart ocplab-net
sudo virsh net-dumpxml ocplab-net   # confirmer aucun <dhcp> ni <dns>
sudo virsh net-list
ip link show virbr-ocplab
```

---

## 3. dnsmasq système (DNS + DHCP pour ce réseau uniquement)

Libérer le port 53 si `systemd-resolved` tourne :

```bash
sudo systemctl disable --now systemd-resolved
sudo rm -f /etc/resolv.conf
echo "nameserver 192.168.200.1" | sudo tee /etc/resolv.conf
echo "nameserver 8.8.8.8" | sudo tee -a /etc/resolv.conf
```

`/etc/dnsmasq.d/ocp-upi.conf` :

```conf
interface=virbr-ocplab
bind-interfaces
listen-address=192.168.200.1

domain=ocplab.safarit.local
expand-hosts

# --- Enregistrements A ---
address=/bootstrap.ocplab.safarit.local/192.168.200.10
address=/master0.ocplab.safarit.local/192.168.200.11
address=/worker0.ocplab.safarit.local/192.168.200.21

# api / api-int pointent directement sur bootstarp, puis bascule manuelle sur le master (pas de LB, 1 seul master)
address=/api.ocplab.safarit.local/192.168.200.10
address=/api-int.ocplab.safarit.local/192.168.200.10


# wildcard *.apps pointe sur le worker (ingress)
address=/.apps.ocplab.safarit.local/192.168.200.21

# --- etcd (1 seul membre) ---
address=/etcd-0.ocplab.safarit.local/192.168.200.11
srv-host=_etcd-server-ssl._tcp.ocplab.safarit.local,etcd-0.ocplab.safarit.local,2380,0,10

# --- Reverse DNS (PTR), recommandé par Red Hat ---
ptr-record=10.200.168.192.in-addr.arpa,bootstrap.ocplab.safarit.local
ptr-record=11.200.168.192.in-addr.arpa,master0.ocplab.safarit.local
ptr-record=21.200.168.192.in-addr.arpa,worker0.ocplab.safarit.local

# --- DHCP (dnsmasq gère tout, pas libvirt) ---
dhcp-range=192.168.200.100,192.168.200.150,12h
dhcp-host=52:54:00:aa:aa:01,192.168.200.10,bootstrap
dhcp-host=52:54:00:aa:aa:10,192.168.200.11,master0
dhcp-host=52:54:00:aa:aa:20,192.168.200.21,worker0

# upstream pour internet
server=8.8.8.8
server=1.1.1.1
no-resolv
```

Uncomment  `conf-dir=/etc/dnsmasq.d/,*.conf` line in /etc/dnsmasq.conf 

```bash
sudo systemctl enable --now dnsmasq
sudo systemctl restart dnsmasq
```

**Vérifier**

```bash
dig @192.168.200.1 api.ocplab.safarit.local +short
dig @192.168.200.1 console-openshift-console.apps.ocplab.safarit.local +short
dig @192.168.200.1 -t SRV _etcd-server-ssl._tcp.ocplab.safarit.local +short
```

---

## 4. Telecharger Openshift Installer, OC client, RHOS ISO and Pull Secret

Lien de téléchargement : https://console.redhat.com/openshift/install/metal/user-provisioned

Telecharger core-installer : [Lien](https://mirror.openshift.com/pub/openshift-v4/clients/coreos-installer/)

[Instruction d'installation](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/installing_on_bare_metal/user-provisioned-infrastructure#installing-bare-metal)


copier tous dans un `~/install-ocp`



```yaml
apiVersion: v1
baseDomain: safarit.local
metadata:
  name: ocplab
compute:
- name: worker
  replicas: 1
controlPlane:
  name: master
  replicas: 1
networking:
  networkType: OVNKubernetes
  clusterNetwork:
  - cidr: 10.128.0.0/14
    hostPrefix: 23
  serviceNetwork:
  - 172.30.0.0/16
  machineNetwork:
  - cidr: 192.168.200.0/24
platform:
  none: {}
bootstrapInPlace:
  installationDisk: /dev/sda
pullSecret: '<colle ton pull secret ici>'
sshKey: '<colle ta clé publique ici>'
```

---

## Manifests + ignition

```bash
mkdir ocp
cp install-config.yaml ocp/
./openshift-install --dir=ocp create manifests
./openshift-install --dir=ocp create ignition-configs
ls ocp/   # bootstrap.ign, master.ign, worker.ign, auth/
```

---

## Depoloiement de fichier ignition sur un apache
Pourq'ils soient accessibles depuis les vms bootstrap/masters/workers

```bash
  sudo apt install apache2
  Edit /etc/apache2/sites-enabled/000-default.conf 
      <VirtualHost 192.168.200.1:80>
          #  l'ip du bridge virbr-ocplab
          DocumentRoot /var/www/html
  sudo systemctl enable apache2
  sudo systemctl start apache2
  sudo cp ocp/*.ign /var/www/html/
  sudo chmod 644 /var/www/html/*.ign
```
Test:  `curl http://192.168.200.1/bootstrap.ign`, ça doit pouvoir retourner les fichiers ignitions. A faire aussi depuis les 3 VMs.


## Préparer les ISO RHCOS

```bash
sudo cp rhcos-live-fresh.iso /VMs/rhcos-live-bootstrap.iso  # rhcos-live-fresh.iso est l'ISO RHOS vierge que tu a telechargé
sudo cp rhcos-live-fresh.iso /VMs/rhcos-live-master.iso
sudo cp rhcos-live-fresh.iso /VMs/rhcos-live-worker.iso
sudo chown anass: /VMs/rhcos-live-*.iso
```

---

## Création des VM

```bash
sudo virt-install --name bootstrap --ram 8240 --vcpus 4 \
  --disk path=/VMs/bootstrap.qcow2,bus=sata,size=55 \
  --cdrom /VMs/rhcos-live-bootstrap.iso \
  --network network=ocplab-net,mac=52:54:00:aa:aa:01 \
  --graphics vnc --noautoconsole --boot cdrom,hd \
  --cpu host-passthrough --console pty,target_type=serial \
  --osinfo detect=on,name=linux2024

sudo virt-install --name master0 --ram 16384 --vcpus 6 \
  --disk path=/VMs/master0.qcow2,bus=sata,size=60 \
  --cdrom /VMs/rhcos-live-master.iso \
  --network network=ocplab-net,mac=52:54:00:aa:aa:10 \
  --graphics vnc --noautoconsole --boot cdrom,hd \
  --cpu host-passthrough --console pty,target_type=serial \
  --osinfo detect=on,name=linux2024

sudo virt-install --name worker0 --ram 6192 --vcpus 2 \
  --disk path=/VMs/worker0.qcow2,bus=sata,size=20 \
  --cdrom /VMs/rhcos-live-worker.iso \
  --network network=ocplab-net,mac=52:54:00:aa:aa:20 \
  --graphics vnc --noautoconsole --boot cdrom,hd \
  --cpu host-passthrough --console pty,target_type=serial \
  --osinfo detect=on,name=linux2024
```

Les VMs se lance automatiquement, PAS de mot passe demandé, avec le virt-manager tu accede sur la VM sans mot de passe.

> **Sizing master0** : `10336 MiB / 4 vCPU` (valeur initiale testée) s'est révélé insuffisant une fois tous les operators + console + monitoring démarrés — RAM réservée par les pods à 99% et charge système >250% sur 4 cœurs, provoquant des redémarrages en cascade du kube-apiserver. `16384 MiB / 6 vCPU` (valeurs ci-dessus) tient correctement la charge complète d'un cluster 1 master + 1 worker. Vérifier l'hôte a assez de marge (`free -h`) avant d'augmenter.


## Core Install
Lancer sur le bootstrap(console VNC/Virt-manager)

```bash
sudo coreos-installer install /dev/sda --ignition-url=http://192.168.200.1/bootstrap.ign --insecure-ignition --copy-network
```
Puis rebooter la VM : `sudo reboot`

Puis faire de même sur le Master:
```bash
sudo coreos-installer install /dev/sda --ignition-url=http://192.168.200.1/master.ign --insecure-ignition --copy-network
```
Puis rebooter la VM 

Et les Workers en mettant les bons ignition-url (master.ign et worker.ign) 
```bash
sudo coreos-installer install /dev/sda --ignition-url=http://192.168.200.1/worker.ign --insecure-ignition --copy-network
```
Puis rebooter la VM 

## Valider MCS(Machine Config Server) Connectivity
Tests les urls depuis la VM de control(mon pc du coup)

```bash
  curl -v -k https://api-int.ocplab.safarit.local:22623/config/master
  curl -v -k https://bootstrap.ocplab.safarit.local:22623/config/master
  curl -v -k https://192.168.200.10:22623/config/master
```

## Suivre le bootstrap

```bash
cd ~/install-ocp
./openshift-install --dir=ocp wait-for bootstrap-complete --log-level=info
```

**Debug si bloqué**

```bash
ssh core@bootstrap -- journalctl -ef
ssh core@bootstrap 
    crictl images | ps
ssh core@bootstrap -- journalctl -b -f -u bootkube.service
ssh core@bootstrap -- journalctl -b -u ignition-fetch.service
```

---

Une fois le wait-for bootstrap-complete finit, **tu bascule les DNS** de api-int.ocplab.safarit.local et l'api sur l'IP du Master/192.168.200.11. Ensuite tu peux **Supprimer le bootstrap**.

Concrètement, dans `/etc/dnsmasq.d/ocp-upi.conf` :

```conf
# avant (pendant le bootstrap)
address=/api.ocplab.safarit.local/192.168.200.10
address=/api-int.ocplab.safarit.local/192.168.200.10

# après (bascule vers master0)
address=/api.ocplab.safarit.local/192.168.200.11
address=/api-int.ocplab.safarit.local/192.168.200.11
```

```bash
sudo systemctl restart dnsmasq
dig @192.168.200.1 api.ocplab.safarit.local +short   # doit retourner .11
sudo virsh destroy bootstrap && sudo virsh undefine bootstrap
```

---

## 10. Approuver les CSR

```bash
export KUBECONFIG=~/install-ocp/ocp/auth/kubeconfig
oc get csr
oc get csr -o name | xargs oc adm certificate approve
```

Relancer ~1 min après (2e vague fréquente) :

```bash
oc get csr
oc get csr -o name | xargs oc adm certificate approve
```


Note: Le worker ne peux pas joindre le cluster tant que les CSRs ne sont pas tous approuvés.

## 11. Finalisation

```bash
./openshift-install --dir=ocp wait-for install-complete
```

---

## 12. Vérifier

```bash
oc get nodes
oc get co # clusteroperators
oc get --raw /readyz?verbose=1
```

Console
```
oc whoami --show-console
```

[](https://console-openshift-console.apps.ocplab.safarit.local/)

- User : kubeadmin
- Password : `cat ~/install-ocp/ocp/auth/kubeadmin-password`

**ssh sur les vms**

`ssh core@master0`

Si vous n’arrivez pas à vous connecter aux VM et que leurs interfaces sont détachées de `virbr-ocplab`, exécutez ces deux commandes depuis l’hôte.

```bash
sudo ip link set dev vnet0 master virbr-ocplab
sudo ip link set dev vnet1 master virbr-ocplab
```




## Rappels utiles

- **Bootstrap** : sert les ignitions via le MCS (`api-int:22623`), fait tourner temporairement etcd/apiserver le temps que le master ait le sien, puis devient inutile — à détruire après `wait-for bootstrap-complete`
- **Découverte des nodes** : uniquement via DNS (`api-int` + enregistrement SRV etcd) — pas d'auto-discovery réseau, pas de mDNS
- **Ignition réel** : `master.ign`/`worker.ign` sont minuscules, ils pointent vers `api-int:22623/config/<role>` — la vraie config est servie dynamiquement par le Machine Config Server (MCS), donc le DNS doit être correct **dès le premier boot**
- **1 seul master** : pas de HA, aucune tolérance de panne etcd — adapté lab/prépa EX280, pas prod
- **Pull secret trial Red Hat** : fonctionne pour toute méthode d'installation (IPI, UPI, SNO) — seule la durée (60 jours) et l'accès aux registries authentifiées sont limités après expiration
- **Placement du router/console avec `infrastructureTopology: SingleReplica`** : avec 1 seul master déclaré dans `install-config.yaml` (`controlPlane.replicas: 1`), l'installeur fixe `infrastructureTopology: SingleReplica` — et les opérateurs ingress/console placent alors leurs pods par défaut sur les nœuds `master` (en supposant qu'il n'y a pas de worker dédié). Problème : `master0` garde son taint `NoSchedule` standard, que `router-default` ne tolère pas → pod bloqué en `Pending` indéfiniment → **aucune route n'est admise** → console et `oauth-openshift` injoignables, même si `worker0` est `Ready`. Ça se reproduira à chaque install identique (1 master + 1 worker ajouté après coup, sans topologie HA). Fix pour le router (l'ingress operator expose un champ dédié) :
  ```bash
  oc patch ingresscontroller default -n openshift-ingress-operator --type=merge \
    -p '{"spec":{"nodePlacement":{"nodeSelector":{"matchLabels":{"node-role.kubernetes.io/worker":""}}}}}'
  ```
  Le `console-operator`, lui, n'expose pas de champ `nodePlacement` équivalent — il garde `master` comme cible tant que la topologie reste `SingleReplica`. Le seul levier côté cluster est de laisser le pod console se planifier sur `master0` (donc s'assurer qu'il a assez de RAM/CPU libres, cf. note de sizing plus haut) ; changer `infrastructureTopology` après coup n'est pas supporté.
- **OperatorHub télécharge tout seul, en continu** : les 3 `CatalogSource` par défaut (`certified-operators`, `community-operators`, `redhat-operators`) tournent en permanence sur `master0` et re-téléchargent leur image index dès qu'elle est mise à jour côté Red Hat — sans lien avec une action de ta part. Ça consomme du réseau (plusieurs GB) et du CPU/RAM sur le seul nœud control-plane, sans qu'on en ait besoin pour ce lab. Désactiver si tu n'utilises pas OperatorHub :
  `oc patch operatorhub cluster --type=merge -p '{"spec":{"disableAllDefaultSources":true}}'`
  Réactiver plus tard (ex. pour installer un opérateur ) :
  `oc patch operatorhub cluster --type=merge -p '{"spec":{"disableAllDefaultSources":false}}'`

### KVM
- Console de KVM pour gerer tes VMs : `sudo virt-manager`

