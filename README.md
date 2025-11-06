# ☸️ Setup Minikube on AWS EC2 and Explore Kubernetes Namespaces

### **Task Description**

Set up **Minikube** on an **AWS EC2 (Ubuntu)** instance, use **Docker** as the container runtime, and explore **creating namespaces** in Kubernetes.

---

## 🚀 Tech Stack

* **AWS EC2 (Ubuntu)** — Cloud virtual machine
* **Docker** — Container engine for Minikube
* **Minikube** — Local Kubernetes cluster
* **kubectl** — Kubernetes command-line tool

---

## 🧩 Project Structure

```
minikube-namespace-setup/
│
└── README.md
```

---

## 🧠 Concept Overview

| Component     | Purpose                                  |
| ------------- | ---------------------------------------- |
| **Docker**    | Runs containers (used by Minikube)       |
| **Minikube**  | Creates a single-node Kubernetes cluster |
| **kubectl**   | Talks to the cluster                     |
| **Namespace** | Logical grouping to isolate resources    |

---

## 🛠️ Setup & Execution Steps

### **1️⃣ Connect to EC2 Instance**

```bash
ssh -i your-key.pem ubuntu@<your-ec2-public-ip>
```

---

### **2️⃣ Update System**

```bash
sudo apt update -y
sudo apt upgrade -y
```

---

### **3️⃣ Install Docker**

```bash
sudo apt install -y docker.io
sudo systemctl enable docker
sudo systemctl start docker
docker --version
```

---

### **4️⃣ Install Minikube**

```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
minikube version
```

---

### **5️⃣ Install kubectl**

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
kubectl version --client
```

---

### **6️⃣ Start Minikube with Docker Driver**

```bash
minikube start --driver=docker
minikube status
```

---

### **7️⃣ Verify Cluster**

```bash
kubectl get nodes
```

You should see one node named **minikube**.

---

### **8️⃣ Create Namespaces**

```bash
kubectl create namespace dev
kubectl create namespace test
```

Check them:

```bash
kubectl get namespaces
```

Expected output:

```
NAME              STATUS   AGE
default           Active   ...
dev               Active   ...
test              Active   ...
kube-node-lease   Active   ...
kube-public       Active   ...
kube-system       Active   ...
```

---

### **9️⃣ (Optional) Run a Pod Inside Namespace**

```bash
kubectl run nginx-pod --image=nginx --namespace=dev
kubectl get pods -n dev
```

---

### **🔟 Stop or Delete Cluster**

```bash
minikube stop
# or
minikube delete
```

---

## 🧠 Key Learnings

* How to install and start Minikube on Ubuntu
* How Docker acts as the container engine for Kubernetes
* How to create and manage namespaces using kubectl
* Understanding namespace isolation in Kubernetes

---

## 🗂️ Namespace Use-Case Example (Real-World Scenario)

Namespaces help **organize and isolate workloads** within a single Kubernetes cluster — especially when multiple teams or environments share it.

| Namespace | Purpose                                      | Example Resources            |
| --------- | -------------------------------------------- | ---------------------------- |
| **dev**   | Developers test new features or code changes | test pods, dev services      |
| **test**  | QA team validates and performs testing       | test deployments, staging DB |
| **prod**  | Production environment with live traffic     | production services, live DB |

### 💡 Example Commands:

Create each namespace:

```bash
kubectl create namespace dev
kubectl create namespace test
kubectl create namespace prod
```

Deploy a sample app in each:

```bash
kubectl run web-dev --image=nginx -n dev
kubectl run web-test --image=nginx -n test
kubectl run web-prod --image=nginx -n prod
```

Check all pods in all namespaces:

```bash
kubectl get pods --all-namespaces
```

✅ This helps simulate **different environments** (Dev → Test → Prod) inside one Kubernetes cluster, just like how real companies manage applications safely.

---

## ⚙️ Troubleshooting

| Issue                           | Solution                                                      |
| ------------------------------- | ------------------------------------------------------------- |
| **`docker: permission denied`** | Run commands with `sudo` or add user to docker group          |
| **`minikube start` hangs**      | Reboot EC2 and ensure Docker service is running               |
| **`kubectl not found`**         | Verify kubectl binary installed in `/usr/local/bin`           |
| **Low resources error**         | Increase EC2 instance type to `t3.medium` (2 vCPUs, 4 GB RAM) |

---

## 🎉 Output Link with Screenshots:
- https://docs.google.com/document/d/15BYUVb2EEv38ohqwNzpJz2_0-Hd_OdCGtjOgC5MT2H4/edit?usp=sharing

---
