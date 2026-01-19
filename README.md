
# 🔥 Top 50 Scenario-Based DevOps Interview Questions & Answers

This README contains real-world DevOps interview questions with practical answers.
The answers explain what I would actually do in production, in simple words.

---

## 🟢 Git

### 1. A wrong commit went to main and production broke. What do you do?
First, I stop any further deployments so the issue doesn’t spread. Then I revert the bad commit or roll back to the last stable version to restore production quickly. Once production is stable, I investigate how the commit reached main and improve reviews or CI checks.

```bash
git log --oneline
git revert <commit-id>
```

### 2. Secrets were pushed to GitHub. How do you fix it?
I assume the secrets are already leaked. I rotate them immediately, remove them from the repo, clean Git history if needed, and move secrets to a secure manager.

```bash
git rm --cached file.txt
git commit -m "Remove secrets"
```

### 3. Two PRs conflict during a release. How do you handle it?
I pause the release, merge one PR first, resolve conflicts carefully, test again, and then merge the second PR.

### 4. A rollback commit also breaks things. What next?
I stop deployments and restore the last known stable release. After that, I investigate why rollback failed.

### 5. How do you manage Git branching for multiple environments?
I use branches like dev, staging, and main. Code moves step by step so each environment stays stable.

---

## 🧠 Interview Rule
- Stabilize production first  
- Rollback fast  
- Find root cause  
- Fix the process
