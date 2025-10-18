# Open WebUI Kubernetes Deployment

A complete Kubernetes deployment configuration for [Open WebUI](https://github.com/open-webui/open-webui) - a beautiful, feature-rich interface for interacting with LLMs like Ollama, OpenAI, and more.

## 🚀 Features

- **Kubernetes-native** deployment with proper resource management
- **Persistent storage** with PVC for data retention
- **Ingress configuration** for external access
- **Optimized resource allocation** for stable performance
- **Battle-tested configuration** with real-world usage patterns

## 📋 Prerequisites

- Kubernetes cluster (k3s, k8s, kind, etc.)
- kubectl configured and connected to your cluster
- Ingress controller (nginx, traefik, etc.) if using ingress
- External Ollama server (recommended) or local LLM setup

## 🏗️ Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Internet      │───▶│   Ingress        │───▶│   Open WebUI    │
│                 │    │   (Port 80/443)  │    │   (Port 8080)   │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                                        │
                                                        ▼
                                               ┌─────────────────┐
                                               │   PVC Storage   │
                                               │   (5Gi)         │
                                               └─────────────────┘
                                                        │
                                                        ▼
                                               ┌─────────────────┐
                                               │   External      │
                                               │   Ollama Server │
                                               │   192.168.1.68  │
                                               └─────────────────┘
```

## 📁 Project Structure

```
mik8s/
├── webui-namespace.yaml      # Namespace definition
├── webui-pvc.yaml           # Persistent Volume Claim (5Gi)
├── webui-deployment.yaml    # Main application deployment
├── webui-svc.yaml          # Service configuration
├── webui-ingress.yaml      # Ingress for external access
├── pvc-resize-guide.txt    # Guide for resizing PVC storage
└── k8s-resource-optimization-guide.txt  # Resource tuning guide
```

## 🚀 Quick Start

### 1. Clone and Configure

```bash
git clone https://github.com/joaquingt/kubernetes-webui.git
cd mik8s
```

### 2. Update Configuration

Edit `webui-deployment.yaml` to set your Ollama server URL:

```yaml
env:
- name: OLLAMA_BASE_URL
  value: "http://YOUR_OLLAMA_SERVER:11434"  # Update this
```

### 3. Deploy to Kubernetes

```bash
# Create namespace
kubectl apply -f webui-namespace.yaml

# Create persistent storage
kubectl apply -f webui-pvc.yaml

# Deploy the application
kubectl apply -f webui-deployment.yaml

# Create service
kubectl apply -f webui-svc.yaml

# (Optional) Create ingress for external access
kubectl apply -f webui-ingress.yaml
```

### 4. Verify Deployment

```bash
# Check pod status
kubectl get pods -n openwebui

# Check service
kubectl get svc -n openwebui

# View logs
kubectl logs -n openwebui deployment/open-webui-deployment
```

## 🔧 Configuration Details

### Resource Allocation

The deployment is configured with optimized resource limits based on real-world testing:

```yaml
resources:
  requests:
    cpu: "500m"      # 0.5 CPU cores
    memory: "1Gi"    # 1GB RAM
  limits:
    cpu: "1000m"     # 1.0 CPU cores  
    memory: "3Gi"    # 3GB RAM
```

**Why these values?**
- ✅ Handles ML model loading (~1.7GB cache)
- ✅ Supports multiple concurrent users
- ✅ Prevents OOMKilled errors
- ✅ Efficient resource utilization

### Storage Configuration

- **PVC Size**: 5Gi (increased from 2Gi for model caching)
- **Access Mode**: ReadWriteOnce
- **Storage Class**: standard (local-path provisioner)

**Storage Breakdown**:
```
/app/backend/data/          1.7G  (Total usage)
├── cache/                  1.7G  (ML models & embeddings)
├── vector_db/              480K  (Vector database) 
├── uploads/                144K  (User uploads)
└── webui.db               1.7M   (SQLite database)
```

## 🌐 Access Methods

### Option 1: Port Forward (Development)
```bash
kubectl port-forward -n openwebui svc/open-webui-service 8080:8080
```
Then visit: http://localhost:8080

### Option 2: Ingress (Production)
Update `webui-ingress.yaml` with your domain and deploy:
```bash
kubectl apply -f webui-ingress.yaml
```
then visit: http://open-webui.local
you must have ingress-nginx in your kubernetes and open-webui.local should point to 127.0.0.1


### Option 3: NodePort (Local clusters)
Modify `webui-svc.yaml` to use NodePort type for direct node access.

## 📊 Monitoring & Maintenance

### Check Application Health
```bash
# Pod status and restarts
kubectl get pods -n openwebui

# Resource usage (if metrics-server available)
kubectl top pods -n openwebui

# Application logs
kubectl logs -n openwebui deployment/open-webui-deployment --tail=50
```

### Storage Monitoring
```bash
# Check PVC status
kubectl get pvc -n openwebui

# Check actual disk usage
kubectl exec -n openwebui deployment/open-webui-deployment -- df -h /app/backend/data
kubectl exec -n openwebui deployment/open-webui-deployment -- du -sh /app/backend/data
```

## 🔧 Troubleshooting

### Common Issues

**Pod Crashes with OOMKilled**
- Increase memory limits in `webui-deployment.yaml`
- See `k8s-resource-optimization-guide.txt` for analysis steps

**Storage Full**
- Follow the step-by-step guide in `pvc-resize-guide.txt`
- Includes backup/restore procedures for safe migration

**Can't Connect to Ollama**
- Verify `OLLAMA_BASE_URL` in deployment
- Check network connectivity between pods and Ollama server
- Ensure Ollama server is accessible from cluster

**Pod Stuck in Pending**
- Check node resources: `kubectl describe nodes`
- Verify PVC can be bound: `kubectl describe pvc -n openwebui`

### Debug Commands
```bash
# Detailed pod information
kubectl describe pod -n openwebui <pod-name>

# Check events for issues
kubectl get events -n openwebui --sort-by=.metadata.creationTimestamp

# Interactive pod access
kubectl exec -it -n openwebui deployment/open-webui-deployment -- /bin/bash
```

## 📈 Scaling & Optimization

### Horizontal Scaling
```bash
# Scale to multiple replicas
kubectl scale deployment open-webui-deployment -n openwebui --replicas=3
```

### Resource Optimization
See `k8s-resource-optimization-guide.txt` for:
- Resource usage analysis
- Performance tuning
- Cost optimization strategies

### Storage Expansion
See `pvc-resize-guide.txt` for:
- Safe PVC resizing procedures
- Data backup/restore steps
- Migration best practices

## 🔒 Security Considerations

- **CORS Configuration**: Default allows all origins - restrict for production
- **Authentication**: Configure proper user authentication in Open WebUI
- **Network Policies**: Consider implementing Kubernetes Network Policies
- **Secret Management**: Use Kubernetes secrets for sensitive configuration

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Test your changes in a development cluster
4. Submit a pull request with detailed description

## 📚 Additional Resources

- [Open WebUI Documentation](https://docs.openwebui.com/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Ollama Documentation](https://ollama.ai/docs/)

## 📝 Documentation Files

This repository includes comprehensive guides:

- **`pvc-resize-guide.txt`** - Complete guide for safely resizing persistent volumes
- **`k8s-resource-optimization-guide.txt`** - Detailed resource analysis and optimization procedures

## 🐛 Known Issues

- **Local-path provisioner**: Doesn't support dynamic volume expansion (hence the migration guide)
- **Single node clusters**: PVC tied to specific node due to local storage
- **Resource limits**: Too low memory limits will cause OOMKilled during model loading

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Open WebUI Team](https://github.com/open-webui/open-webui) for the excellent LLM interface
- [Ollama Team](https://ollama.ai/) for the powerful local LLM runtime
- Kubernetes community for the robust orchestration platform

---

**⚠️ Note**: This configuration is optimized for development and small-scale production use. For large-scale production deployments, consider additional factors like high availability, backup strategies, monitoring, and security hardening.

**💡 Tip**: Start with the provided resource limits and scale up based on your actual usage patterns. The included guides will help you optimize for your specific needs.