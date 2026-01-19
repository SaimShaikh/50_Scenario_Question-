
# 🔥 Top 50 Scenario-Based DevOps Interview Questions & Answers

This README contains real-world DevOps interview questions with practical, human-style answers.
Written in simple words, easy to remember, and suitable for interviews.

---

## 🟢 Git

### 1. A wrong commit went to main and production broke. What do you do?
I stop further deployments immediately. Then I revert the bad commit or roll back to the last stable version. After production is stable, I investigate and fix the process.

```bash
git log --oneline
git revert <commit-id>
```

### 2. Secrets were pushed to GitHub. How do you fix it?
I rotate the secrets immediately, remove them from the repo, clean Git history if needed, and move secrets to a secure manager.

```bash
git rm --cached file.txt
git commit -m "Remove secrets"
```

### 3. Two PRs conflict during a release. How do you handle it?
I pause the release, merge one PR first, resolve conflicts carefully, test again, then merge the second PR.

### 4. A rollback commit also breaks things. What next?
I stop deployments and restore the last known stable release. Then I investigate why rollback failed.

### 5. How do you manage Git branching for multiple environments?
I use dev, staging, and main branches and promote code step by step.

---

## 🟢 Linux / System

### 6. Server disk is full and app stopped. Step-by-step?
I check disk usage, clean large files or logs, restart the app, and fix log rotation.

```bash
df -h
du -sh *
```

### 7. CPU is 100% but logs look fine. What do you check?
I check which process is consuming CPU and background jobs.

```bash
top
ps aux --sort=-%cpu
```

### 8. Memory usage keeps increasing. How do you detect a leak?
I monitor memory usage over time. Continuous growth usually means a leak.

```bash
free -m
```

### 9. A service keeps restarting. How do you debug?
I check logs, configuration, exit codes, and resource limits.

```bash
systemctl status service-name
journalctl -u service-name
```

### 10. System is slow but CPU & memory look normal. What else?
I check disk I/O and network latency.

```bash
iostat
```

---

## 🟢 Docker

### 11. Container exits immediately after start. How do you debug?
I check logs and entrypoint, then run interactively if needed.

```bash
docker logs container-id
docker run -it image-name sh
```

### 12. Docker image is very large. How do you reduce size?
I use smaller base images and multi-stage builds.

### 13. App works locally but fails in Docker. Why?
Environment differences, missing dependencies, or wrong configuration.

### 14. Container is getting OOMKilled. Fix?
I increase memory limits or optimize memory usage.

```bash
docker stats
```

### 15. How do you manage secrets in Docker?
I use environment variables or external secret managers.

---

## 🟢 CI/CD

### 16. Pipeline is green but app is broken. Why?
Tests don’t cover real production scenarios.

### 17. CI build suddenly became very slow. How do you debug?
I check recent changes, dependency downloads, caching, and runner resources.

### 18. Tests pass locally but fail in CI. Why?
Different OS, missing env variables, or dependency mismatch.

### 19. How do you design rollback in CI/CD?
I keep versioned builds and automate rollback.

### 20. How do you stop bad code from reaching prod?
Code reviews, automated tests, security scans, and approvals.

---

## 🟢 Deployment / Release

### 21. Deployment failed during peak traffic. Immediate action?
Rollback immediately and stabilize production.

### 22. Blue-green vs Canary — when & why?
Blue-green for fast rollback, canary for safer gradual rollout.

### 23. How do you deploy without downtime?
Rolling updates, load balancers, or blue-green deployments.

### 24. Rollback also failed. What now?
Stop deployments and manually restore stability.

### 25. How do you validate a release before full rollout?
Health checks, logs, metrics, and limited traffic testing.

---

## 🟢 Kubernetes

### 26. Pod is in CrashLoopBackOff. How do you debug?
Check logs, events, env variables, and resource limits.

```bash
kubectl logs pod-name
kubectl describe pod pod-name
```

### 27. Service is running but not accessible. What do you check?
Service type, selectors, endpoints.

```bash
kubectl get svc
kubectl get endpoints
```

### 28. Pods restarting due to OOMKilled. Fix?
Increase memory limits or optimize app memory.

### 29. One node is overloaded. How do you handle it?
Drain the node, reschedule pods, and scale cluster.

```bash
kubectl drain node-name
```

### 30. Config change needed without redeploying pods. How?
Use ConfigMaps or Secrets and reload dynamically.

---

## 🟢 Terraform / IaC

### 31. Terraform apply failed halfway. What do you do?
Review error, check state, fix issue, and re-run apply.

```bash
terraform plan
terraform apply
```

### 32. Terraform state file got corrupted. Recovery?
Restore state from backup or remote backend.

### 33. How do you manage multiple environments?
Use separate state files or workspaces.

### 34. How do you detect infrastructure drift?
Run terraform plan to compare actual vs desired.

### 35. Secrets exposed in Terraform state. Fix?
Rotate secrets and move to secrets manager.

---

## 🟢 Helm

### 36. Helm release failed. Debug steps?
Check helm status, pod logs, and events.

```bash
helm status release-name
helm history release-name
```

### 37. Values changed but app didn’t update. Why?
Helm upgrade not applied or app not using values.

### 38. How do you rollback a Helm release?
Rollback to previous revision.

```bash
helm rollback release-name 1
```

### 39. How do you manage Helm values per environment?
Use separate values files per environment.

### 40. When should you NOT use Helm?
For very small or simple deployments.

---

## 🟢 Performance / Security / Reliability

### 41. Disk I/O is high but CPU is low. Meaning?
Disk is the bottleneck.

### 42. App slows down over time. How do you debug?
Check memory leaks, DB connections, long-running processes.

### 43. Logs filling disk space. Long-term fix?
Enable log rotation and centralized logging.

### 44. How do you set alerts without alert fatigue?
Alert only on critical issues.

### 45. How do you monitor memory effectively?
Monitor trends, not just current usage.

### 46. Secrets leaked in logs. Incident response?
Rotate secrets immediately and fix logging.

### 47. How do you secure CI/CD pipelines?
Least privilege, secure secrets, security scans.

### 48. Cloud bill suddenly spikes. How do you investigate?
Check billing reports and unused resources.

### 49. One cloud region goes down. Strategy?
Multi-region setup with failover.

### 50. How do you balance security with developer speed?
Automate security so developers move fast safely.

---

## 🧠 Interview Rule
- Stabilize production first
- Rollback fast
- Find root cause
- Fix the process
