# 🧠 Kubernetes Demo Controller

This project demonstrates a simple, script-based Kubernetes controller using native shell scripting and supporting YAML configuration.

---

## 📁 Contents

| File                          | Description                                      |
|-------------------------------|--------------------------------------------------|
| `controller.sh`               | Main shell-based controller script               |
| `controller-prerequisites.yaml` | Required Kubernetes resources (e.g., RBAC, roles) |
| `configMap.yaml`              | Sample configuration or input data for the controller |

---

## 🚀 What This Is

This project serves as a lightweight demo for building and testing a basic controller pattern in Kubernetes **without writing Go code**.

The controller:
- Monitors resources via polling or event watching
- Uses simple shell scripting logic
- Can be extended to interact with Kubernetes via `kubectl`

---

## 📦 Prerequisites

- Kubernetes cluster (e.g., via `minikube`, `kind`, or EKS)
- `kubectl` installed and configured
- (Optional) Namespace where the controller runs

---

## ⚙️ Setup Instructions

### 1. Apply Prerequisites

```bash
kubectl apply -f controller-prerequisites.yaml
kubectl apply -f configMap.yaml
```

### 2. Run the Controller
```
chmod +x controller.sh
./controller.sh
```

### 🧪 Testing Behavior

Make changes to resources referenced in controller.sh (e.g., ConfigMaps), and observe the controller’s output. Modify logic inside the script to handle new use cases.

### 🧹 Cleanup
```
kubectl delete -f configMap.yaml
kubectl delete -f controller-prerequisites.yaml
```

### 📜 License

MIT License. Feel free to fork, modify, and experiment.

### 🙋 Author

Yogesh Vaishnav
Demo project for exploring low-code Kubernetes controllers.
