`values.yaml` holds **configuration values** for your application.

This is where Helm becomes powerful.

---

## Example values.yaml

```yaml
replicaCount: 2

image:
  repository: naraharinitheesh/petclinic
  tag: "1"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 8080
  ```
## Why values.yaml Exists
Without Helm:
- Values are hardcoded in YAML

With Helm:
- Values are separated
- Templates stay reusable
- Environments are easy (dev/prod)

🧠 Interview One-liner  
values.yaml contains configurable values injected into Helm templates.