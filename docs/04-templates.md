# Helm Templates 
---

## 📌 What are Helm Templates?

**Helm templates are Kubernetes YAML files with placeholders.**

At deployment time, Helm:
1. Reads template files
2. Replaces placeholders with real values
3. Generates normal Kubernetes YAML
4. Applies it to the cluster

---

## 🖼️ Where Templates Fit in Helm

Chart.yaml → What is this application?  
values.yaml → How should it run?  
templates/ → What Kubernetes should create


The **templates/** directory is where:
- Deployments
- Services
- ConfigMaps
- Ingress
are defined.

---

## 📁 Typical `templates/` Directory
```
templates/
├── deployment.yaml
├── service.yaml
├── ingress.yaml
├── configmap.yaml
└── _helpers.tpl
```
Each file becomes a **real Kubernetes object** after rendering.

## ✅ Helm Template YAML (Dynamic)
```
replicas: {{ .Values.replicaCount }}
image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
```


**Benefits**:

- Reusable
- Environment-friendly
- One chart, many deployments

### 🔑 What is {{ }} ?

`{{ }}` tells Helm:

>“Replace this with a real value at runtime.”

---

## 🧠 Most Important Template Objects (MEMORIZE)
### 1️⃣ .Values
```
{{ .Values.replicaCount }}
```
Comes from:
```
# values.yaml
replicaCount: 2
```

👉 .`Values` = data from `values.yaml`

### 2️⃣ .Release.Name
```
metadata:
  name: {{ .Release.Name }}
```

If you run:
```
helm install petclinic ./petclinic
```

Then:
```
.Release.Name = petclinic
```

This is why your Deployment, Service, Pods are named `petclinic`.

### 3️⃣ .Chart.Name
```
labels:
  app: {{ .Chart.Name }}
```

Comes from:
```
# Chart.yaml
name: petclinic
```

### 📄 Full Deployment Template (Example)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}
    spec:
      containers:
        - name: petclinic
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          ports:
            - containerPort: 8080
```


🔄 How Helm Renders Templates (Internally)
```
helm install
  ↓
Read templates/
  ↓
Merge values.yaml
  ↓
Replace placeholders
  ↓
Generate YAML
  ↓
kubectl apply
```
### 🧪 How to See Rendered Templates (VERY IMPORTANT)
Dry Run
```
helm install petclinic ./petclinic --dry-run
```
