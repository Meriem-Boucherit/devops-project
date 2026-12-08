# Lab sheet 5: Answers        
 *Every change to the cluster is now a commit*



### Team Members:
- **Benrahmoune Israa** 
- **Boucherit Meriem**
- **Houdaci Lina Yacemine**
- **Mechraoui Aya**


--------


### Exercise 01:

- **(a)** The connection goes **from** the cluster **towards** GitHub. Since the Kind cluster **does not** have a public address, GitHub cannot **directly** connect to it. Instead, **Argo CD** runs inside the cluster and **regularly checks** the deploy branch on GitHub to see if there are any **new changes**.


- **(b)** With Argo CD (pull model), the repository is public, so Argo CD does **not** need authentication to read it. It uses its own ServiceAccount inside the cluster to apply the changes. This means that cluster access credentials do **not** need to be stored **outside** the cluster.

   On the other hand, if GitHub Actions runs `kubectl` apply directly (push model), it needs a **kubeconfig** file or an access token with permission to modify the cluster. These credentials must be **stored** as **GitHub secrets**, and the Kubernetes API must be **reachable** from GitHub.


- **(c)** Argo CD's **pull method** is generally the smaller target because it **reduces** the amount of **sensitive information** exposed **outside** the cluster.


----------
### Exercise 02:

- **(a)** After 20 seconds, there are **2 replicas** running (`READY 2/2`). 


- **(b)** The setting responsible for this behavior is `selfHeal: true` in the **automated sync policy** of the Argo CD Application.


- **(c)** It means that changes made **directly** to the cluster are **not permanent**. Even if an engineer modifies something using commands such as `kubectl scale`, `kubectl edit`, or `kubectl patch`, Argo CD may **detect** the difference and **restore** the configuration defined in Git.


- **(d)** Instead of changing the cluster directly, the engineer should modify the corresponding **configuration file** in the Git repository.

  The change should be committed and pushed to the **deploy branch** so that Argo CD can detect it and **apply it** to the cluster. This also keeps the change **documented** in **Git history** and makes it **easier** to review or reverse if necessary.


----------
### Exercise 03:

- **(a)** The service objective is to have 99.5% of requests succeed over a period of 30 days. This means that 0.5% of requests can fail.

  First, we calculate the total number of minutes in 30 days:

  **30 × 24 × 60 = 43,200 minutes**

  Then, we calculate the allowed failure time:

  **43,200 × 0.005 = 216 minutes**

  Therefore, the error budget is **216 minutes**, which is equivalent to **3.6 hours** of total failure.


- **(b)** Out of 200 requests, 50 returned errors. The measured error ratio is therefore:

  **50 / 200 = 0.25 (25%)**

  This is slightly higher than the configured value of 0.2 (20%).
 
  The Prometheus metric also showed 27 errors and 75 successful requests:

  **27 / (27 + 75) ≈ 0.26 (26%)**

  This is close to the result obtained from the 200 requests. The metric counts fewer requests because the traffic was distributed between multiple pods, while the /metrics endpoint returned the data from only one pod.


- **(c)** The measured error ratio is 0.25, while the allowed error ratio is 0.005.

  We first calculate the burn rate:

  **0.25 / 0.005 = 50**

  This means that the service is consuming its error budget 50 times faster than the allowed rate.

  Since 30 days contain 720 hours, the time needed to consume the entire monthly budget is:

  **720 / 50 = 14.4 hours**

  Therefore, at this error rate, the entire monthly error budget would be consumed in approximately **14.4 hours**.


- **(d)** The following Prometheus expression can be used to monitor the error ratio of the /scoreboard endpoint:

  > sum(rate(scoreboard_http_requests_total{route="/scoreboard",status="5xx"}[5m]))
/ sum(rate(scoreboard_http_requests_total{route="/scoreboard"}[5m]))  >   0.005

  The alert is triggered when the error ratio becomes **greater than 0.005 (0.5%)**, which is the maximum failure percentage allowed by the 99.5% service objective.

----------
### Exercise 04:

- **(a)** `git revert` leaves a new commit **(9a714ef)** on deploy, with an **author**, **a date**, **a message** and the exact diff (the removed `ERROR_RATE` line). It is **pushed** to GitHub, so it is **visible**,**reviewable** in a pull request, and **permanent** in the history. 
 `kubectl rollout undo` leaves only a new revision number in the Deployment's **ReplicaSet history**, inside the cluster. It records no author, no reason and no diff, and Git knows **nothing** about it. The history is also **limited **(revisionHistoryLimit)
and **disappears** if the Deployment is **deleted**.


- **(b)** One minute later, if someone runs `kubectl apply -f k8s/` from main
  - **After `git revert`:** nothing harmful happens. The reverted **k8s/** on deploy is identical to the one on **main** (neither contains `ERROR_RATE`), so the apply changes nothing, and Argo CD stays synced. The fix is in Git, so it holds.

  - **After `kubectl rollout undo`:** the fix exists only in the cluster.Git still holds the bad version (`ERROR_RATE=0.2` on deploy), so Argo CD sees drift, and selfHeal redeploys the bad version within seconds.

---------
### Exercise 05:

- **(a)** **14 decay** and **6 static**. The expected split is 15 and 5, so this is **close**. The choice of pod is **random**, so it is never **exactly 15/5**.


- **(b)** The Service sends traffic to every pod with the label `app: scoreboard`, so it balances over 4
pods: **3 stable and 1 canary**. The canary gets about 1 request in 4 **(25%)**. 

- **(c)** Setting the stable Deployment to `replicas: 9` and keep the canary at `replicas: 1`. The Service then has **10 pods**, and the canary gets **1 in 10 (10 %)**. This is a commit on deploy, like every other change.

- **(d)** Argo CD follows Git. With `kubectl delete`, the canary file would **still** be in Git, so `selfHeal` would **recreate** the canary within seconds. `git rm` changes the desired state, so `prune` removes the canary and it **stays** removed. The decision is also **recorded** in the history **(9049e98)** with an author and a message.

- **(e)** A tool such as **Argo Rollouts** or **Flagger** can decide **without us**.

  - **​Metric:** the canary's error ratio, which is the 5xx responses divided by all responses (from
`scoreboard_http_requests_total`).

  -  **Rule:** comparing it with a threshold or with the stable version. For example, if the canary's error ratio stays above **1 %**for **5 minutes**, roll back **automatically**.Otherwise, **increase** the traffic step by step **(10 %, 25 %, 50 %,100 %)**.


### Screenshots Links:
#### Part A:


![part A](screenshots/PartA_Lab05.png)
![part A](screenshots/PartA02_Lab05.png)

![part A](screenshots/PartA03_Lab05.png)

![part A](screenshots/PartA04_Lab05.png)

![part A](screenshots/PartA05_Lab05.png)



#### Part B:
![Part B](screenshots/PartB_Lab05.png)



#### Part C:
![Part C results](screenshots/PartC_Lab05.png)
![part C](screenshots/PartC02_Lab05.png)
![part C](screenshots/PartC03_Lab05.png)


#### Part D:
![Part D](screenshots/PartD_Lab05.png)

![part D](screenshots/PartD02_Lab05.png)

![part D](screenshots/PartD03_Lab05.png)

![part D](screenshots/PartD04_Lab05.png)
