# Stack de Monitoramento Kubernetes - Prometheus, Grafana, Loki, Jaeger, Zabbix

## 📋 Visão Geral

Este projeto implementa uma stack completa de monitoramento em Kubernetes para ambientes híbridos e multi-cloud, capaz de monitorar **mais de 500 hosts** incluindo:

- **Kubernetes clusters** (local e remotos via federação)
- **Máquinas Virtuais (VMs)** via Zabbix e Node Exporter
- **Cloud Buckets** (AWS S3, Google Cloud Storage, Azure Blob)
- **Docker hosts** standalone
- **Aplicações** via métricas, logs e traces distribuídos

## 🏗️ Arquitetura

```
┌─────────────────────────────────────────────────────────────────────┐
│                      MONITORING CLUSTER (K8s)                      │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌────────┐ │
│  │ Prometheus  │  │  Grafana    │  │    Loki     │  │ Jaeger │ │
│  │  (Metrics)  │──│ (Dashboard) │  │   (Logs)    │  │(Traces)│ │
│  └──────┬──────┘  └─────────────┘  └──────┬──────┘  └───┬────┘ │
│         │                                    │              │      │
│  ┌──────▼──────┐  ┌─────────────┐         │              │      │
│  │  Zabbix     │  │ Prometheus   │         │              │      │
│  │ (VM/Infra)  │  │ Federation   │◄────────┼──────────────┘      │
│  └──────┬──────┘  └──────┬──────┘         │                     │
│         │                 │                  │                     │
└─────────┼─────────────────┼──────────────────┼─────────────────────┘
          │                 │                  │
    ┌─────▼─────┐   ┌─────▼─────┐    ┌─────▼─────┐
    │    VMs    │   │ Outros K8s │    │  Buckets  │
    │ (Zabbix/  │   │ (Federação)│    │ (Exporters)│
    │ Node Exp.) │   └────────────┘    └────────────┘
    └────────────┘
```

## 📂 Estrutura do Projeto

```
monitoring-stack/
├── namespace/
│   └── 00-namespace.yaml              # Namespace 'monitoring'
├── storage/
│   └── storage-class.yaml            # StorageClass para PVCs
├── prometheus/
│   ├── 00-prometheus-rbac.yaml      # RBAC para Prometheus
│   ├── 01-prometheus-configmap.yaml # Configuração com federation/scrape configs
│   ├── 02-prometheus-statefulset.yaml # Deployment do Prometheus
│   └── 03-prometheus-service.yaml   # Service do Prometheus
├── grafana/
│   ├── 00-grafana-configmap.yaml    # Datasources e configuração
│   ├── 01-grafana-deployment.yaml   # Deployment com plugins
│   └── 02-grafana-service.yaml      # Service do Grafana
├── loki/
│   ├── 00-loki-configmap.yaml       # Configuração do Loki
│   ├── 01-loki-statefulset.yaml    # StatefulSet do Loki
│   ├── 02-loki-service.yaml        # Service do Loki
│   └── 03-promtail-daemonset.yaml  # Promtail para coleta de logs
├── jaeger/
│   ├── 00-jaeger-es-deployment.yaml # Elasticsearch backend
│   └── 01-jaeger-deployment.yaml   # Jaeger components (Collector, Query, Agent)
├── zabbix/
│   ├── 00-zabbix-db.yaml           # PostgreSQL para Zabbix
│   ├── 01-zabbix-server.yaml       # Zabbix Server
│   ├── 02-zabbix-web.yaml          # Zabbix Web UI
│   └── 03-zabbix-agent-config.yaml # Config e scripts para agents
├── exporters/
│   ├── 00-node-exporter.yaml       # Node Exporter para VMs/K8s nodes
│   ├── 01-cloud-bucket-exporter.yaml # Exporters para S3/GCS/Azure
│   ├── 02-docker-exporter.yaml     # cAdvisor para Docker
│   └── 03-k8s-federation.yaml     # Configuração de federação K8s
└── README.md                        # Este arquivo
```

## 🚀 Pré-requisitos

- **Kubernetes 1.24+** cluster com pelo menos 8 vCPUs e 32GB RAM (para 500+ hosts)
- **kubectl** configurado
- **StorageClass** configurado no cluster (ajuste `storage-class.yaml` conforme seu provedor)
- **Helm** (opcional, para instalações alternativas)

### Requisitos para 500+ Hosts

| Componente     | CPU Req | Mem Req  | CPU Limit | Mem Limit | Storage  |
|----------------|---------|-----------|-----------|-----------|----------|
| Prometheus     | 4 cores | 16Gi      | 8 cores   | 32Gi      | 1Ti+     |
| Grafana        | 500m    | 1Gi       | 2 cores   | 4Gi       | 10Gi     |
| Loki           | 1 core  | 2Gi       | 4 cores   | 8Gi       | 500Gi    |
| Jaeger/ES      | 1 core  | 4Gi       | 4 cores   | 8Gi       | 200Gi    |
| Zabbix Server  | 2 cores | 8Gi       | 8 cores   | 16Gi      | -        |
| Zabbix DB      | 1 core  | 2Gi       | 4 cores   | 8Gi       | 200Gi    |
| Node Exporters | 50m/ea  | 64Mi/ea   | 200m/ea   | 256Mi/ea  | -        |

## 📦 Passo a Passo para Deploy

### 1. Clone/Acesse o diretório do projeto

```bash
cd C:\Users\RAFAEL-NOTE\Downloads\zabbix-VM\monitoring-stack
```

### 2. Aplique o Namespace

```bash
kubectl apply -f namespace/00-namespace.yaml
```

### 3. Configure Storage Class (ajuste conforme seu provedor cloud)

```bash
# Edite storage/storage-class.yaml conforme seu provedor:
# - AWS: kubernetes.io/aws-ebs
# - GCP: kubernetes.io/gce-pd
# - Azure: kubernetes.io/azure-disk
# - Local: k8s.io/minikube-hostpath (para testes)

kubectl apply -f storage/storage-class.yaml
```

### 4. Deploy do Prometheus (Métricas)

```bash
# RBAC
kubectl apply -f prometheus/00-prometheus-rbac.yaml

# ConfigMap (edite conforme seus clusters e hosts)
kubectl apply -f prometheus/01-prometheus-configmap.yaml

# StatefulSet e Service
kubectl apply -f prometheus/02-prometheus-statefulset.yaml
kubectl apply -f prometheus/03-prometheus-service.yaml
```

**Verificação:**
```bash
kubectl get pods -n monitoring -l app=prometheus
kubectl port-forward -n monitoring svc/prometheus 9090:9090
# Acesse: http://localhost:9090
```

### 5. Deploy do Grafana (Dashboards)

```bash
kubectl apply -f grafana/00-grafana-configmap.yaml
kubectl apply -f grafana/01-grafana-deployment.yaml
kubectl apply -f grafana/02-grafana-service.yaml
```

**Acesso:**
```bash
kubectl port-forward -n monitoring svc/grafana 3000:3000
# Acesse: http://localhost:3000
# Usuário: admin / Senha: admin (altere em produção)
```

**Datasources pré-configurados:**
- Prometheus (padrão)
- Loki
- Jaeger
- Zabbix
- CloudWatch (opcional)

### 6. Deploy do Loki (Logs)

```bash
kubectl apply -f loki/00-loki-configmap.yaml
kubectl apply -f loki/01-loki-statefulset.yaml
kubectl apply -f loki/02-loki-service.yaml
kubectl apply -f loki/03-promtail-daemonset.yaml
```

**Verificação:**
```bash
kubectl get pods -n monitoring -l app=loki
kubectl get pods -n monitoring -l app=promtail
```

### 7. Deploy do Jaeger (Traces)

```bash
kubectl apply -f jaeger/00-jaeger-es-deployment.yaml
kubectl apply -f jaeger/01-jaeger-deployment.yaml
```

**Acesso:**
```bash
kubectl port-forward -n monitoring svc/jaeger-query 16686:16686
# Acesse: http://localhost:16686
```

### 8. Deploy do Zabbix (VMs e Infraestrutura)

```bash
# Banco de dados
kubectl apply -f zabbix/00-zabbix-db.yaml

# Aguarde o banco subir
kubectl wait --for=condition=ready pod -l app=zabbix,component=db -n monitoring --timeout=300s

# Zabbix Server
kubectl apply -f zabbix/01-zabbix-server.yaml

# Zabbix Web UI
kubectl apply -f zabbix/02-zabbix-web.yaml
```

**Acesso:**
```bash
kubectl port-forward -n monitoring svc/zabbix-web 8080:80
# Acesse: http://localhost:8080
# Usuário: Admin / Senha: zabbix (padrão)
```

### 9. Deploy de Exporters para Cloud

```bash
# Node Exporter (para VMs e K8s nodes)
kubectl apply -f exporters/00-node-exporter.yaml

# Cloud Bucket Exporters (ajuste credenciais primeiro)
# kubectl apply -f exporters/01-cloud-bucket-exporter.yaml

# Docker Exporter (cAdvisor)
kubectl apply -f exporters/02-docker-exporter.yaml

# Federação K8s (configure conforme seus clusters)
# kubectl apply -f exporters/03-k8s-federation.yaml
```

## 🖥️ Monitoramento de 500+ Hosts

### Configuração para Alta Escala

#### Prometheus (500+ hosts)

1. **Ajuste o `prometheus/01-prometheus-configmap.yaml`:**
   - Aumente `scrape_interval` para 60s (reduz carga)
   - Configure `sample_limit` por job para evitar OOM
   - Use `metric_relabel_configs` para descartar métricas desnecessárias

2. **Sharding (recomendado para 1000+ hosts):**
   ```yaml
   # Considere usar Thanos ou Prometheus Operator
   # Ou divida em múltiplos Prometheus shards:
   # - Prometheus Shard 1: Coleta K8s metrics
   # - Prometheus Shard 2: Coleta VM metrics
   # - Prometheus Shard 3: Coleta cloud metrics
   ```

3. **Storage:**
   - Use PVCs com pelo menos 1Ti para 30 dias de retenção
   - Considere storage SSD para performance
   - Implemente `prometheus-data-deletion` para limpar métricas antigas

#### Zabbix (500+ hosts)

1. **Ajuste o `zabbix/01-zabbix-server.yaml`:**
   - Já configurado com caches adequados para 500+ hosts
   - Monitore `ZBX_CACHESIZE`, `ZBX_HISTORYCACHESIZE`
   - Use Zabbix Active Checks para reduzir carga

2. **Configuração de Hosts no Zabbix:**
   - Acesse Zabbix Web UI
   - Vá em Configuration → Hosts → Create Host
   - Para cada VM, instale o Zabbix Agent (veja scripts em `zabbix/03-zabbix-agent-config.yaml`)

### Monitoramento de VMs (fora do Kubernetes)

Execute o script de instalação em cada VM:

```bash
# Em cada VM:
curl -sSL https://raw.githubusercontent.com/seu-repo/install-agent.sh | bash -s -- \
  --server zabbix-server.monitoring.svc \
  --hostname $(hostname)
```

Ou manualmente:

```bash
# Instalar Zabbix Agent 2
wget https://repo.zabbix.com/zabbix/6.4/ubuntu/pool/main/z/zabbix-release/zabbix-release_6.4-1+ubuntu$(lsb_release -rs)_all.deb
dpkg -i zabbix-release_*.deb
apt update && apt install -y zabbix-agent2

# Configurar
echo "Server=zabbix-server.monitoring.svc
ServerActive=zabbix-server.monitoring.svc:10051
Hostname=$(hostname)" > /etc/zabbix/zabbix_agent2.conf

systemctl restart zabbix-agent2
systemctl enable zabbix-agent2
```

### Monitoramento de Cloud Buckets

1. **AWS S3:**
   - Crie credenciais IAM com permissão `s3:ListAllMyBuckets`, `s3:GetBucketLocation`
   - Atualize o secret `aws-credentials` no K8s
   - Edite `exporters/01-cloud-bucket-exporter.yaml` com seus buckets

2. **Google Cloud Storage:**
   - Crie service account key
   - Crie secret no K8s: `kubectl create secret generic gcp-service-account --from-file=credentials.json`
   - Atualize o deployment do GCS exporter

3. **Azure Storage:**
   - Crie App Registration no Azure AD
   - Atualize o secret `azure-credentials`

### Federação de Outros Clusters K8s

Para monitorar outros clusters K8s a partir deste central:

1. **No cluster externo:**
   ```bash
   # Expor Prometheus (escolha uma opção)
   kubectl patch svc prometheus -n monitoring -p '{"spec":{"type":"NodePort"}}'
   # Anote o NodePort e IP do node
   ```

2. **Neste cluster central:**
   Edite `prometheus/01-prometheus-configmap.yaml` e adicione no `scrape_configs`:
   ```yaml
   - job_name: 'federate-cluster-02'
     scrape_interval: 60s
     honor_labels: true
     metrics_path: '/federate'
     params:
       'match[]':
         - '{job="kubernetes-apiservers"}'
         - '{job="kubernetes-nodes-cadvisor"}'
     static_configs:
       - targets: ['NODE_IP:NODEPORT']
   ```

## 🔧 Melhores Práticas

### Segurança

1. **Secrets:** Nunca commite credenciais. Use Kubernetes Secrets:
   ```bash
   kubectl create secret generic aws-credentials \
     --from-literal=access-key-id=SEU_ID \
     --from-literal=secret-access-key=SUA_KEY \
     -n monitoring
   ```

2. **Ingress:** Use Ingress com autenticação para acesso externo:
   ```yaml
   # Adicione annotations para OAuth/proxy auth
   annotations:
       nginx.ingress.kubernetes.io/auth-url: "https://auth.your-domain.com"
   ```

3. **Network Policies:** Reestrinda tráfego entre componentes

### Performance

1. **Retenção de Dados:**
   - Prometheus: 30 dias (ajuste `--storage.tsdb.retention.time`)
   - Loki: 30 dias (configurado em `limits_config.retention_period`)
   - Zabbix: 90 dias para histórico, 365 para tendências

2. **Recursos:** Ajuste requests/limits conforme monitoramento
3. ** cardinalidade:** Evite alta cardinalidade no Prometheus (muitos labels únicos)

### Backup

```bash
# Backup Prometheus (usando snapshot API)
curl -X POST http://localhost:9090/api/v1/admin/tsdb/snapshot

# Backup Zabbix DB
kubectl exec -n monitoring zabbix-db-0 -- pg_dump -U postgres zabbix > zabbix-backup.sql

# Backup Grafana dashboards (export via API)
kubectl exec -n monitoring deploy/grafana -- grafana-cli admin export-dashboards
```

## 🛠️ Comandos Úteis

```bash
# Ver todos os pods
kubectl get pods -n monitoring -o wide

# Ver logs de um componente
kubectl logs -n monitoring deploy/prometheus --tail=100

# Acessar via port-forward
kubectl port-forward -n monitoring svc/grafana 3000:3000 &
kubectl port-forward -n monitoring svc/prometheus 9090:9090 &
kubectl port-forward -n monitoring svc/jaeger-query 16686:16686 &
kubectl port-forward -n monitoring svc/zabbix-web 8080:80 &

# Verificar uso de recursos
kubectl top pods -n monitoring

# Escalar um componente
kubectl scale deployment prometheus --replicas=2 -n monitoring

# Deletar tudo (cuidado!)
kubectl delete namespace monitoring
```

## 📊 Dashboards Recomendados (Grafana)

Importe estes dashboards no Grafana (ID do Grafana.com):

1. **Node Exporter Full:** 1860
2. **Kubernetes Cluster Monitoring:** 315
3. **Prometheus 2.0 Overview:** 3662
4. **Zabbix Metrics:** Crie via Zabbix plugin
5. **Docker Container Monitoring:** 11600
6. **Jaeger Traces:** Disponível via Jaeger data source

## 🔍 Troubleshooting

### Prometheus não coleta métricas

```bash
# Verificar configuração
kubectl exec -n monitoring deploy/prometheus -- promtool check config /etc/prometheus/prometheus.yml

# Verificar targets
curl http://localhost:9090/api/v1/targets
```

### Zabbix Agent não conecta

```bash
# Testar conectividade do agent para server
zabbix_agentd -t "system.uname" -v

# Verificar logs
tail -f /var/log/zabbix/zabbix_agent2.log
```

### Loki/Promtail não envia logs

```bash
# Verificar Promtail
kubectl logs -n monitoring ds/promtail --tail=50

# Testar push para Loki
curl -X POST http://loki.monitoring.svc:3100/loki/api/v1/push ...
```

## 📝 Notas Importantes

1. **Este é um ponto de partida.** Ajuste conforme sua infraestrutura
2. **Para produção:** Use certificados TLS, autenticação, e considere Managed Services (RDS para Zabbix, Amazon ES para Loki, etc.)
3. **Alta Disponibilidade:** Para 500+ hosts, considere HA para Prometheus (Thanos), Zabbix (Zabbix Proxy), Elasticsearch (cluster)
4. **Monitoramento Ativo:** Prefira Zabbix Active Checks e Prometheus federation para reduzir carga nos servidores centrais

## 📚 Referências

- [Prometheus Documentation](https://prometheus.io/docs/)
- [Grafana Documentation](https://grafana.com/docs/)
- [Loki Documentation](https://grafana.com/docs/loki/latest/)
- [Jaeger Documentation](https://www.jaegertracing.io/docs/)
- [Zabbix Documentation](https://www.zabbix.com/documentation/)

---

**Autor:** Infrastructure Monitoring Team  
**Data:** 2026-04-24  
**Versão:** 1.0
