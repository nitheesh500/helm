# Helm Release, Upgrade & Rollback

---

## What is a Release?

A **release** is a running instance of a Helm chart.

```bash
helm install petclinic ./petclinic
```
`petclinic` `→` `release name`

## Upgrade
```
helm upgrade petclinic ./petclinic --set image.tag=2
```
Helm:
- Updates resources
- Keeps history

## Rollback
```
helm rollback petclinic 1
```
This restores a previous working version.

🧠 Interview One-liner  
Helm supports application versioning and rollback through release history.