# 📈 Kubernetes Autoscaling: HPA & VPA

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

Demonstrates **Horizontal Pod Autoscaler (HPA)** and **Vertical Pod Autoscaler (VPA)** in Kubernetes, validated with stress testing.

## 🎯 Objectives

- Deploy a containerized app with CPU/memory requests and limits
- Scale the **number of pods** with HPA based on CPU utilization
- Adjust **pod resources** automatically with VPA
- Generate load and observe scaling behaviour

## 📁 Files

| File | Purpose |
|---|---|
| `deployment.yml` | App deployment with resource requests/limits |
| `service.yml` | Exposes the deployment |
| `hpa.yml` | HorizontalPodAutoscaler (autoscaling/v2) |
| `vpa.yml` | VerticalPodAutoscaler |

## 🚀 Usage

```bash
# prerequisites: metrics-server and the VPA components installed
kubectl apply -f deployment.yml -f service.yml
kubectl apply -f hpa.yml -f vpa.yml

# watch scaling
kubectl get hpa -w
kubectl describe vpa
```

## 💡 Notes

- HPA and VPA should not both act on **CPU/memory for the same workload** in production; use VPA in recommendation mode or scale HPA on custom metrics.

---

## 👤 Author

**Abdur Rehman** · DevSecOps Engineer · Founder of [ARTechOps](https://artechops.com)

[LinkedIn](https://www.linkedin.com/in/muhamad-abdur-rehman-81777b366/) · [GitHub](https://github.com/abdur-rehman-tech) · [artechops.com](https://artechops.com)
