2048 App

Create Fargate profile
eksctl create fargateprofile \
    --cluster demo-cluster \
    --region us-east-1 \
    --name alb-sample-app \https://github.com/uma123-hub/EKS-project/blob/main/2048-app-deploy-ingress.md
    --namespace game-2048
Deploy the deployment, service and Ingress
kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.5.4/docs/examples/2048/2048_full.yaml

<img width="813" height="757" alt="image" src="https://github.com/user-attachments/assets/1a958261-7484-4963-9ace-36529e662287" />
