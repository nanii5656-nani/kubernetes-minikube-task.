# 🚀  Build a Kubernetes Cluster Locally with Minikube

## 📘 Overview
The project objective was to **deploy and manage an application using Kubernetes locally** with **Minikube**, and understand basic Kubernetes concepts such as Pods, Deployments, Services, and Scaling.

---

## 🧰 Tools Used
- **Minikube** – Local Kubernetes cluster  
- **kubectl** – Kubernetes command-line tool  
- **Docker** – Container runtime for Minikube  

---

## 🧩 Steps Performed

### 1️⃣ Install Required Tools
Installed **Docker**, **Minikube**, and **kubectl**.

### 2️⃣ Start the Kubernetes Cluster

* minikube start --driver=docker
* kubectl get nodes
* ✅ Verified one node in Ready state.

### 3️⃣ Create Deployment

* Created deployment.yaml for an Nginx web server with 2 replicas.

* kubectl apply -f deployment.yaml
* kubectl get pods
* ✅ Verified pods were created and running.


### 4️⃣ Expose the Application

* Created service.yaml to expose the deployment using a NodePort service.

* kubectl apply -f service.yaml
* kubectl get svc
* ✅ Used the following command to access the app:
   * minikube service nginx-service
   * This opened the Nginx welcome page in a browser.

### 5️⃣ Inspect Pods & Logs

* Described a pod and viewed logs:

* kubectl describe pod <pod-name>
* kubectl logs <pod-name>

### 6️⃣ Scale the Deployment

* Scaled the app to 4 replicas:

* kubectl scale deployment nginx-deployment --replicas=4
* kubectl get pods
* ✅ Verified that 4 pods were running successfully.

### 7️⃣ Cleanup

* After testing, deleted all resources:

* kubectl delete -f service.yaml
* kubectl delete -f deployment.yaml
* minikube stop
* minikube delete


### Screenshots : 
## kubectl get nodes

<img width="1919" height="977" alt="Screenshot 2025-10-27 101543" src="https://github.com/user-attachments/assets/9022fad7-9e67-4868-b66c-69a514afef02" />

 ---

## kubectl get pods 

<img width="1900" height="972" alt="Screenshot 2025-10-27 101756" src="https://github.com/user-attachments/assets/7ea6ee6f-b427-4ca1-ba7e-9f26d122f534" />



---

## Nginx welcome page
 <img width="1918" height="949" alt="Screenshot 2025-10-27 102359" src="https://github.com/user-attachments/assets/7f927f2d-fced-48f5-bfd9-389d1d593a95" />


---
