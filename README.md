# grafana-monitoring

K3s + Prometheus Agent → merkezi Prometheus kurulumu için hazır Grafana dashboard'ları ve
kubernetes-mixin recording rule'ları. Tümü **provisioning-ready** (datasource sabitlenmiş,
grafana.com import ekranına gerek yok).

Bu paket [ozanbozkurtt/argocd-demo](https://github.com/ozanbozkurtt/argocd-demo) izleme kurgusunu tamamlar.

## İçerik

```
recording-rules/
  kubernetes-mixin.record-rules.yml   # merkezi Prometheus'a yüklenecek 86 recording rule
grafana/
  provisioning/
    dashboards/dashboards.yaml         # dashboard provider (folder: Kubernetes)
    datasources/prometheus.yaml        # datasource uid: prometheus
  dashboards/
    compute-resources/                 # kube-prometheus: Pod / Workload / Namespace / Cluster / Node / kubelet
    certificates/                      # enix x509-certificate-exporter dashboard'ı
    nodes-and-state/                   # Node Exporter Full, kube-state-metrics, node kaynak kullanımları
```

## Dashboard listesi

| Dosya | Başlık | grafana.com ID | Kaynak |
|-------|--------|----------------|--------|
| certificates/x509-certificate-expiration.json | Certificates Expiration (X509) | — | enix/x509-certificate-exporter |
| compute-resources/k8s-resources-pod.json | Compute Resources / Pod | — | kube-prometheus |
| compute-resources/k8s-resources-workload.json | Compute Resources / Workload | — | kube-prometheus |
| compute-resources/k8s-resources-namespace.json | Compute Resources / Namespace | — | kube-prometheus |
| compute-resources/k8s-resources-cluster.json | Compute Resources / Cluster | — | kube-prometheus |
| compute-resources/k8s-resources-node.json | Compute Resources / Node | — | kube-prometheus |
| compute-resources/kubelet.json | Kubelet | — | kube-prometheus |
| nodes-and-state/node-exporter-full.json | Node Exporter Full | **1860** | grafana.com |
| nodes-and-state/kube-state-metrics-v2.json | Kube State Metrics v2 | **13332** | grafana.com |

> kube-prometheus dashboard'larının grafana.com'da numaralı ID'si **yoktur** (jsonnet üretimi).
> Numaralı ID ile hızlı import isteyenler için ham-metrik muadili: dotdc "Kubernetes" seti
> **15757–15762** (Pods = **15759**).

## Ön koşullar (dashboard'ların dolu gelmesi için)

`compute-resources/` altındaki dashboard'lar ham metrik değil **recording rule** kullanır.
Merkezi Prometheus tarafında şunlar gerekir:

1. **Recording rule'ları yükle:** `recording-rules/kubernetes-mixin.record-rules.yml` dosyasını
   Prometheus'un `rule_files` dizinine koy ve reload et:
   ```bash
   cp recording-rules/kubernetes-mixin.record-rules.yml /opt/cert-monitoring/prometheus/alerts/
   curl -X POST http://localhost:9090/-/reload
   ```

2. **Agent tarafında label uyumu** (argocd-demo reposunda `prometheus-agent` config'i):
   - `global.external_labels.cluster: demo-cluster`  → dashboard'ların `cluster` değişkeni
   - cadvisor/kubelet scrape job'larını `job="kubelet"` + `metrics_path` label'ıyla relabel et
     (recording rule'lar bu label'lara göre filtreler).

Bu iki adım olmadan `Compute Resources` dashboard'ları boş gelir.
`nodes-and-state/` ve `certificates/` dashboard'ları ham metrik kullandığı için ek kurala ihtiyaç duymaz.

## Kurulum

Grafana'nın (systemd ya da container) provisioning dizinine şu iki yolu bağla:

```bash
# provider + datasource
cp grafana/provisioning/dashboards/dashboards.yaml   /etc/grafana/provisioning/dashboards/
cp grafana/provisioning/datasources/prometheus.yaml  /etc/grafana/provisioning/datasources/

# dashboard JSON'ları
cp -r grafana/dashboards/* /etc/grafana/dashboards/
```

Grafana provider'ı 10 saniyede bir tarar; restart gerekmez.
Tüm dashboard'lar Grafana'da **Kubernetes** klasörü altında görünür ve datasource olarak
`prometheus` (uid) kullanır.
