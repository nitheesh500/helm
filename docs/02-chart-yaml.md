# Chart.yaml Explained

`Chart.yaml` is the **identity file** of a Helm chart.

It does NOT deploy anything.
It only describes **what the chart is**.

---

## Example Chart.yaml

```yaml
apiVersion: v2
name: petclinic
description: A Helm chart for Spring Boot Petclinic application
type: application
version: 0.1.0
appVersion: "1.0.0"
```

## Field Explanation
### apiVersion

- Helm chart API version  

v1 → old (Helm 2)  
v2 → current (Helm 3)

### name

This is:

- Chart name
- Folder name
- Package name  

👉 Pod name comes from release name, not chart name.
### type

- application → deployable app(Spring Boot, Nginx)
- library → reusable templates

### version | version: 0.1.0

This is the `Helm chart version`.

NOT your app version.

`Example`:

- Change templates?
- Change values?
- Change chart structure?

➡️ Increase this versiones

### appVersion

Application version (Docker image version)

Informational but important

