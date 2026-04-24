# Kubernetes HA Cluster - Ansible IaC

RHEL 9 üzerinde 3 Master, 3 Worker, 2 HAProxy + Keepalived ile High Availability Kubernetes cluster kurulumu için Ansible otomasyonu.

## 📋 Cluster Mimarisi

```
                    ┌─────────────────────┐
                    │    Virtual IP        │
                    │  192.168.100.100     │
                    └─────────┬───────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
┌───────┴────────┐    ┌───────┴────────┐
│ k8s-haproxy01  │    │ k8s-haproxy02  │
│ 192.168.100.10 │    │ 192.168.100.11 │
│ (MASTER)       │    │ (BACKUP)       │
└───────┬────────┘    └───────┬────────┘
        │                     │
        └──────────┬──────────┘
                   │
    ┌──────────────┼──────────────┐
    │              │              │
┌───┴────┐   ┌────┴────┐   ┌────┴───┐
│master01│   │master02 │   │master03│
│  .20   │   │  .21    │   │  .22   │
└───┬────┘   └────┬────┘   └────┬───┘
    │              │              │
    └──────────────┼──────────────┘
                   │
    ┌──────────────┼──────────────┐
    │              │              │
┌───┴────┐   ┌────┴────┐   ┌────┴───┐
│worker01│   │worker02 │   │worker03│
│  .30   │   │  .31    │   │  .32   │
└────────┘   └─────────┘   └────────┘
```

## 🚀 Hızlı Başlangıç

### Gereksinimler

**Ansible Control Node (MacOS/Linux):**
```bash
# Python ve pip
python3 -m pip install --user ansible ansible-lint

# Gerekli Ansible koleksiyonları
ansible-galaxy collection install ansible.posix community.general kubernetes.core
```

### SSH Anahtarları

Tüm sunuculara SSH erişimi sağlayın:
```bash
# SSH anahtar oluşturma (yoksa)
ssh-keygen -t ed25519 -C "k8s-ansible"

# Tüm sunuculara kopyalama
for ip in 192.168.100.{10,11,20,21,22,30,31,32}; do
  ssh-copy-id ansible@$ip
done
```

### Bağlantı Testi

```bash
cd kubernetes-iac
ansible all -m ping
```

### Tam Kurulum

```bash
# Tüm cluster'ı kur
ansible-playbook -i inventory/hosts.ini site.yml --ask-become-pass

# Veya adım adım
ansible-playbook playbooks/01-prepare-all.yml
ansible-playbook playbooks/02-haproxy-keepalived.yml
ansible-playbook playbooks/03-kubernetes-prepare.yml
ansible-playbook playbooks/04-master-init.yml
ansible-playbook playbooks/05-master-join.yml
ansible-playbook playbooks/06-worker-join.yml
ansible-playbook playbooks/07-cilium-cni.yml
ansible-playbook playbooks/08-verify.yml
```

## 📁 Proje Yapısı

```
kubernetes-iac/
├── ansible.cfg                 # Ansible konfigürasyonu
├── site.yml                    # Ana playbook (tüm kurulum)
├── inventory/
│   └── hosts.ini               # Sunucu envanteri
├── group_vars/
│   └── all.yml                 # Global değişkenler
├── playbooks/
│   ├── 01-prepare-all.yml      # Tüm node hazırlık
│   ├── 02-haproxy-keepalived.yml
│   ├── 03-kubernetes-prepare.yml
│   ├── 04-master-init.yml      # İlk master
│   ├── 05-master-join.yml      # Diğer masterlar
│   ├── 06-worker-join.yml      # Workerlar
│   ├── 07-cilium-cni.yml       # Cilium CNI kurulumu
│   └── 08-verify.yml           # Doğrulama
└── roles/
    ├── common/                 # Ortak hazırlık
    ├── haproxy/                # HAProxy LB
    ├── keepalived/             # VIP failover
    ├── containerd/             # Container runtime
    ├── kubernetes/             # kubeadm, kubelet, kubectl
    ├── firewall/               # Port açma
    ├── master_init/            # Cluster başlatma
    ├── master_join/            # Master ekleme
    ├── worker_join/            # Worker ekleme
    └── cilium/                 # Cilium CNI + Hubble
```

## ⚙️ Konfigürasyon

### Network Interface Değişikliği

Keepalived için network interface'i değiştirmek için `group_vars/all.yml`:

```yaml
keepalived:
  interface: "ens192"
```

### Kubernetes Versiyonu

```yaml
kubernetes_version: "1.35"
kubernetes_package_version: "1.35.0"
```

### HAProxy Credentials

```yaml
haproxy:
  stats_user: "admin"
  stats_password: "YourSecurePassword!"
```

## 🔍 Doğrulama Komutları

Kurulum sonrası herhangi bir master'da:

```bash
# Node durumları
kubectl get nodes -o wide

# System pod'ları
kubectl get pods -A

# etcd cluster sağlığı
ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/peer.crt \
  --key=/etc/kubernetes/pki/etcd/peer.key \
  member list -w table
```

HAProxy Stats UI: `http://<HAPROXY_IP>:8443/stats`

## 📌 Önemli Notlar

1. **SELinux**: Permissive moda alınır (production için policy düzenlemesi önerilir)
2. **Swap**: Tüm node'larda devre dışı bırakılır
3. **Firewall**: Rol bazlı port açılır
4. **VIP**: 192.168.100.100 - HAProxy failover için kullanılır

## 🛠️ Sorun Giderme

```bash
# Belirli role'ü çalıştır
ansible-playbook site.yml --tags "haproxy"

# Dry-run modu
ansible-playbook site.yml --check

# Verbose çıktı
ansible-playbook site.yml -vvv

# Belirli host için
ansible-playbook site.yml --limit k8s-master01
```

---

**Versiyon:** 1.1  
**Kubernetes:** v1.35.0  
**CNI:** Cilium + Hubble  
**OS:** RHEL 9
