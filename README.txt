# Employee Management System Deployment (Kubernetes + Ansible + Minikube)

## 🧩 Requirements
- Docker
- Minikube
- kubectl
- Ansible

## 🚀 Steps to Run
1. Extract this ZIP file.
2. Open a terminal in the `EMS-K8s-Ansible` folder.
3. Run:
   ```bash
   ansible-playbook ansible/deploy.yml
   ```
4. Check running services:
   ```bash
   kubectl get svc
   ```
5. Access frontend using:
   ```bash
   minikube service ems-frontend-service
   ```
