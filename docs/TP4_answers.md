# Lab sheet 4: Answers        
 *A cluster, a workload, three probes, a rollback, all described in files*



### Team Members:
- **Benrahmoune Israa** 
- **Boucherit Meriem**
- **Houdaci Lina Yacemine**
- **Mechraoui Aya**


--------


### Exercise 01:

- **(a)** The pods are: 
  - **kube-apiserver-scoreboard-control-plane:** without it, nothing can **talk to the cluster**, since kubectl and every other component go through it.

  - **etcd-scoreboard-control-plane:** without it, the cluster loses its stored state (all objects and configuration), so it cannot remember what should be running.

  - **coredns-559f6c778d-45lfn:** without it, pods cannot find each other by **name**, because service names are no longer resolved to **IP addresses**.

--------

### Exercise 02:

- **(a)** A Kubernetes Service finds the pods it needs to communicate with using **labels and selectors**. It checks which pods match its selector and uses those pods as **endpoints**, allowing **traffic** to be sent to the appropriate pods without needing to know their **individual IP addresses**.


- **(b)** The Service finds no pods because its selector was changed to `app: scoreboard-v2`, while the Deployment's pods still have the `label app: scoreboard`. Since the labels do **not match**, Kubernetes cannot associate the Service with those pods, so it has **no endpoints** to route traffic to!


--------

### Exercise 03:

- **(a)** After the first change (`DATABASE_URL` broken):
  - The New pod **scoreboard-8569db5c55-27dfh:**
    
    `READY 0/1,RESTARTS 0`

  - The old pod **scoreboard-6b78889d8d-grjrv:** stays  `1/1 Running`. Kubernetes keeps it alive during the rollout because the new pod never becomes ready, so it keeps serving traffic.


- **(b)** After the second change:
   - New pod **scoreboard-5dc4dfb68-g6k22:** `RESTARTS 3` after about 2 minutes **(2m23s)**, still `READY 0/1`.


- **(c)** Explanation:
   - Startup probe reads `/healthz`. It only checks that the app has finished booting.

   - Liveness probe reads `/healthz` at first. This endpoint only says **"the process is alive"**, and it does not look at the database. So a broken database does not make it **fail**, and the container is not
   restarted **(RESTARTS stays 0)**.

   - Readiness probe reads `/readyz`. This endpoint checks the database. It returns **503** when the database is unreachable, so the pod is marked **not ready (0/1)** and **removed** from the Service's traffic, but it is left running.

   - In the second change, liveness was also pointed at `/readyz`.The database error now makes liveness **fail 3 times in a row**, so Kubernetes **kills and restarts** the container again and again (RESTARTS 1, 2, 3...)

- **(d)** A restart cannot fix a database problem, because the cause is **outside** the container. So it can cause harm such as:

  - The pod loops in restarts, wasting **CPU and memory**.
  - Every restart throws away the pod's **state** and makes it lose its warm-up, and if all pods share the **same probe**, they all **restart** together and the whole app **goes down**.


--------

### Exercise 04:

- **(a)** The smoke test passed because the **old pod** was still **running** while Kubernetes attempted to start the new pod. The new pod was **0/1, not ready**(`ContainerCreating/ErrImagePull`) because the image name refers to an image that **does not exist**.

  The Deployment uses a **rolling update strategy**, which allows it to keep the **old working pod available** while the new version is being deployed. This prevents the application from becoming **completely unavailable** during a **failed update**.



- **(b)**  `rollout undo` **restores** a previous version of the Deployment in the Kubernetes cluster, but it does **not modify** the files stored in **Git**. It leaves a **record** of the rollout and its revision history **in Kubernetes**, which can be viewed using `rollout history`


- **(c)** The  `k8s/deployment.yaml` file still contains the **original image version** defined in the repository. The rollback changes the Deployment **in the cluster**, not the file in Git, so the file remains **unchanged** unless we **manually** update it.


--------

### Exercise 05:

- **(a)** Only the **scale change** can be seen, since we have chosen Option 1 earlier in the steps `replicas: 2` was written in `k8s/deployment.yaml` before committing.

- **(b)** **Argo CD** is a **GitOps tool** that **continuously compares** the Kubernetes cluster with the configuration stored in Git and can **automatically** bring the cluster **back** into the state defined by the repository.



### Screenshots Links:
#### Part A:


![part A](screenshots/cluster.png)
![part A](screenshots/Pods.png)




#### Part B:
![Part B](screenshots/ChangeSelector.png)
![part B](screenshots/EndPointExo02.png)



#### Part C:
![Part C results](screenshots/DBunreach.png)
![part C](screenshots/PartCpods.png)
![part C](screenshots/PartC_02.png)


#### Part D:
![Part D](screenshots/newPod.png)

![part D](screenshots/RolledOut.png)


#### Part E:
![Part E](screenshots/Scaled.png)
