
🚀 My DevOps Journey
Slide 1 – Cover

Title: My DevOps Journey 🚀
Subtitle: Learning Docker & Kubernetes step by step
Visual: 🐳 Docker + ⎈ Kubernetes icons, cloud background

Slide 2 – Getting Started
Where I began

🐳 Learning Docker basics

⎈ Setting up Minikube for Kubernetes

First commands I tried:

kubectl get deployment
kubectl get pods
minikube dashboard

Slide 3 – First Deployment
Deploying Nginx on K8s
kubectl create deployment my-nginx --image=nginx
kubectl expose deployment my-nginx --type=LoadBalancer --port=80
minikube tunnel
minikube service my-nginx


Visual: Nginx logo + Pod diagram

Slide 4 – Building My Own App
My Demo Webapp Project

❌ Wrong:

docker build -t docker devprajwal/testapp:01


✅ Correct:

docker build -t devprajwal/testapp:latest .
docker push devprajwal/testapp:latest
kubectl create deployment my-webapp --image=devprajwal/testapp:latest

Slide 5 – Scaling & Self-Healing
Kubernetes Power 💪

Key features I practiced:

🔄 Rollouts & Rollbacks

❤️ Self-Healing Pods

📈 Scaling

kubectl scale deployment node-demo-app --replicas=4

Slide 6 – Multi-Container Apps
Node.js + MongoDB Setup

Docker steps I followed:

docker network create my-net
docker run -d --name mongo --network my-net mongo
docker build -t devprajwal/node-mongo-db:latest .
docker run -d -p 3000:3000 --network my-net myapp


Visual: App ↔ MongoDB connection diagram

Slide 7 – Persistence
Volumes & Data Persistence

K8s configs I practiced:

kubectl apply -f host-pv.yml
kubectl apply -f mongo-pvc.yml
kubectl apply -f mongo-db.yml


Key concept: Persistent Volumes & PVCs

Slide 8 – Kubernetes Overview
What I Learned About Kubernetes

Pods = smallest unit in K8s

Core Components: API Server, Kubelet, ETCD, Scheduler

Features: Scalability, Load Balancing, High Availability

Slide 9 – Closing

Title: This is just the beginning 🔥
Subtitle: Next – exploring CI/CD, monitoring, and advanced DevOps practices

👉 CTA: Let’s connect if you’re also into DevOps!
