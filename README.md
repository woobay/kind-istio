# Kind Istio Multi-Cluster Setup

This project provides a complete setup for creating two Kubernetes clusters using Kind with Istio service mesh configured for multi-cluster communication. It uses Go Taskfile for easy management and includes proper certificate management for secure cross-cluster authentication.

## 🏗️ Architecture

```
┌─────────────────┐    ┌─────────────────┐
│    Cluster 1    │    │    Cluster 2    │
│   (network1)    │    │   (network2)    │
│                 │    │                 │
│  ┌───────────┐  │    │  ┌───────────┐  │
│  │   Istio   │◄─┼────┼─►│   Istio   │  │
│  │ Control   │  │    │  │ Control   │  │
│  │  Plane    │  │    │  │  Plane    │  │
│  └───────────┘  │    │  └───────────┘  │
│                 │    │                 │
│  ┌───────────┐  │    │  ┌───────────┐  │
│  │East-West  │  │    │  │East-West  │  │
│  │ Gateway   │◄─┼────┼─►│ Gateway   │  │
│  └───────────┘  │    │  └───────────┘  │
└─────────────────┘    └─────────────────┘
```

### Key Features

- **Two Kind Clusters**: Separate networks with proper isolation
- **Istio Service Mesh**: Full multi-cluster mesh configuration
- **Certificate Management**: Automated PKI with root CA and intermediate certificates
- **MetalLB Integration**: LoadBalancer support for Kind clusters
- **Cross-Cluster Communication**: Secure mTLS between clusters
- **Sample Applications**: HelloWorld app deployed across both clusters
- **Organized Taskfiles**: Modular task organization for maintainability

## 📋 Prerequisites

Before using this project, ensure you have the following installed:

- [Docker](https://docs.docker.com/get-docker/)
- [Go Task](https://taskfile.dev/installation/)
- [Kind](https://kind.sigs.k8s.io/docs/user/quick-start/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- [Helm](https://helm.sh/docs/intro/install/)
- [istioctl](https://istio.io/latest/docs/setup/getting-started/)
- [OpenSSL](https://www.openssl.org/) (for certificate generation)
- [jq](https://stedolan.github.io/jq/) (for JSON processing)

### Quick Prerequisites Installation

```bash
# Check if prerequisites are installed
task check-prereqs

# Install prerequisites (macOS with Homebrew)
task install-prereqs
```

## 🚀 Quick Start

### 1. Complete Setup (Recommended)

Create both clusters with Istio mesh in one command:

```bash
task up
```

This command will:
- Create both Kind clusters
- Generate certificates
- Install Istio on both clusters
- Configure multi-cluster mesh
- Set up sample applications

### 2. Check Status

```bash
task status
```

### 3. Test Cross-Cluster Communication

```bash
task istio:test-connectivity
```

### 4. Cleanup

```bash
task down
```

## 📚 Detailed Usage

### Cluster Management

```bash
# Create both clusters
task clusters:create-all

# Create individual clusters
task clusters:create-cluster1
task clusters:create-cluster2

# Check cluster status
task clusters:status

# Get cluster IPs
task clusters:get-ips

# Delete clusters
task clusters:delete-all
```

### Certificate Management

```bash
# Generate all certificates
task certs:generate-all

# Verify certificates
task certs:verify-certs

# Show certificate information
task certs:show-cert-info

# Check certificate expiry
task certs:check-cert-expiry

# Rotate certificates
task certs:rotate-certs

# Clean certificates
task certs:clean-certs
```

### Istio Management

```bash
# Install Istio on both clusters
task istio:install-all

# Setup multi-cluster mesh
task istio:setup-mesh

# Deploy sample applications
task istio:deploy-sample-app

# Test connectivity between clusters
task istio:test-connectivity

# Check Istio status
task istio:status

# Uninstall Istio
task istio:uninstall-all
```

### Cleanup Options

```bash
# Complete cleanup
task cleanup:all

# Soft cleanup (preserve certificates)
task cleanup:soft-cleanup

# Force cleanup (if stuck)
task cleanup:force-cleanup

# Verify cleanup
task cleanup:verify-cleanup
```

## 🔧 Configuration

### Cluster Configuration

The clusters are configured with:
- **Cluster 1**: 
  - Network: `network1`
  - Pod Subnet: `10.240.0.0/16`
  - Service Subnet: `10.0.0.0/16`
  - API Server Port: `6443`
  - HTTP Port: `8080`
  - HTTPS Port: `8443`

- **Cluster 2**: 
  - Network: `network2`
  - Pod Subnet: `10.241.0.0/16`
  - Service Subnet: `10.1.0.0/16`
  - API Server Port: `6444`
  - HTTP Port: `8081`
  - HTTPS Port: `8444`

### Istio Configuration

- **Mesh ID**: `mesh1` (shared between clusters)
- **Cross-Network Labels**: `topology.istio.io/network`
- **East-West Gateways**: Configured for cross-cluster communication
- **Certificate Management**: Automated PKI with proper CA hierarchy

### Certificate Hierarchy

```
Root CA
├── Intermediate CA (Cluster 1)
└── Intermediate CA (Cluster 2)
```

Each cluster gets its own intermediate certificate signed by a shared root CA, enabling secure cross-cluster communication.

## 📁 Project Structure

```
.
├── Taskfile.yml                    # Main task orchestration
├── .taskfiles/                     # Organized sub-taskfiles
│   ├── clusters.yml                # Cluster management
│   ├── istio.yml                   # Istio installation & mesh
│   ├── certs.yml                   # Certificate management
│   └── cleanup.yml                 # Cleanup operations
├── configs/                        # Configuration files
│   ├── kind/                       # Kind cluster configs
│   │   ├── cluster1-config.yaml
│   │   └── cluster2-config.yaml
│   └── istio/                      # Istio configurations
│       ├── cluster1-values.yaml
│       ├── cluster2-values.yaml
│       └── multi-cluster/
│           ├── cross-network-gw.yaml
│           └── endpoint-slice-controller.yaml
├── certs/                          # Generated certificates (auto-created, git-ignored)
├── .gitignore                      # Git ignore file (excludes certs and sensitive files)
└── README.md                       # This file
```

## 🧪 Testing the Setup

### 1. Verify Cluster Connectivity

```bash
# Check clusters are running
kubectl config get-contexts

# Verify nodes in both clusters
kubectl --context=kind-cluster1 get nodes
kubectl --context=kind-cluster2 get nodes
```

### 2. Verify Istio Installation

```bash
# Check Istio components
kubectl --context=kind-cluster1 get pods -n istio-system
kubectl --context=kind-cluster2 get pods -n istio-system

# Check east-west gateways
kubectl --context=kind-cluster1 get svc -n istio-system istio-eastwestgateway
kubectl --context=kind-cluster2 get svc -n istio-system istio-eastwestgateway
```

### 3. Test Cross-Cluster Service Discovery

```bash
# Deploy sample application
task istio:deploy-sample-app

# Test connectivity (should see responses from both v1 and v2)
task istio:test-connectivity
```

Expected output should show responses from both `helloworld-v1` (cluster1) and `helloworld-v2` (cluster2).

## 🔍 Troubleshooting

### Common Issues

#### 1. Clusters Not Starting
```bash
# Check Docker is running
docker ps

# Check Kind clusters
kind get clusters

# Recreate clusters
task cleanup:clusters
task clusters:create-all
```

#### 2. Certificate Issues
```bash
# Regenerate certificates
task certs:clean-certs
task certs:generate-all

# Verify certificate installation
task certs:verify-certs
```

#### 3. Cross-Cluster Communication Fails
```bash
# Check east-west gateways
task istio:status

# Verify secrets are created
kubectl --context=kind-cluster1 get secrets -n istio-system | grep istio-remote-secret
kubectl --context=kind-cluster2 get secrets -n istio-system | grep istio-remote-secret

# Recreate mesh setup
task istio:setup-mesh
```

#### 4. Port Conflicts
If you encounter port conflicts, modify the port mappings in:
- `configs/kind/cluster1-config.yaml`
- `configs/kind/cluster2-config.yaml`

### Debugging Commands

```bash
# Show detailed cluster status
task clusters:status
task istio:status
task certs:status

# Get cluster IPs
task clusters:get-ips

# Check logs
kubectl --context=kind-cluster1 logs -n istio-system deployment/istiod
kubectl --context=kind-cluster2 logs -n istio-system deployment/istiod
```

## 🔄 Development Workflow

### Making Changes

1. **Modify Configurations**: Update files in `configs/` directory
2. **Test Changes**: Use `task restart` to recreate the entire setup
3. **Incremental Updates**: Use specific tasks to update individual components

### Adding New Clusters

1. Create new Kind config file: `configs/kind/cluster3-config.yaml`
2. Update variables in taskfiles
3. Add cluster-specific tasks in `.taskfiles/clusters.yml`
4. Generate certificates for the new cluster

## 🔒 Security Considerations

### Certificate Management
- **Never commit certificates**: The `.gitignore` file excludes all certificate files (`certs/` directory)
- **Rotate certificates regularly**: Use `task certs:rotate-certs` to regenerate certificates
- **Backup certificates securely**: Certificate backups are created automatically but should be stored securely
- **Private keys**: All private keys are generated locally and should never be shared

### Git Security
The project includes a comprehensive `.gitignore` that excludes:
- All certificate and key files (`.pem`, `.csr`, `.key`, etc.)
- Kubernetes configuration files that might contain credentials
- Environment files with secrets (`.env` files)
- Temporary and backup files

### Best Practices
- **Development only**: This setup is designed for development and testing purposes
- **Production considerations**: For production use, implement proper certificate management with tools like cert-manager
- **Network isolation**: Each cluster runs in its own Docker network for isolation
- **Clean up**: Always run `task down` when finished to remove all resources

## 📖 Additional Resources

- [Istio Multi-Cluster Documentation](https://istio.io/latest/docs/setup/install/multicluster/)
- [Kind Documentation](https://kind.sigs.k8s.io/)
- [Go Task Documentation](https://taskfile.dev/)
- [Kubernetes Multi-Cluster Networking](https://kubernetes.io/docs/concepts/cluster-administration/networking/)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test with `task up` and `task down`
5. Submit a pull request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

---

**Happy meshing!** 🕸️