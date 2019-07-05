* Do all the tasks as in : https://kubernetes.io/docs/tasks/

* katacoda playground or https://labs.play-with-k8s.com/

* The first thing to do after exam starts, enable kubectl auto-completion in exam terminal by running source <(kubectl completion bash).

* Make yourself familiar with tmux, this helps if you like having split screen while working.

* Learn to generate resources on the fly with:  kubectl create   -o yaml --dry-run* 
kubectl create -h gives you examples of various usages of the command.

* Basics of systemd, like starting, restarting and enabling the service. And how to read the systemd service file.

* You don’t need to remember the location of systemd service files, the trick I use to find the location of service file is just try to see the status of service by running systemctl status <service name> and in there you will see the location to service file that is loaded.

* There are six clusters that comprise the exam environment. to switch between clusters, we can use :
 $ kubectl config use-context <cluster>

## *** openssl, cfssl, systemd, Journald etcdctl**
## *** taints/tolerations, podsecurity policies, custom kubernetes scheduler**

##  Pod , deploymenbt , Job , CronJob
* * k run p1 --image=nginx --restart=Never --dry-run -o yaml > p1.yaml
* * k run d1 --image=nginx --dry-run -o yaml > d1.yaml
* * k run j1 --image=nginx --restart=OnFailure --dry-run -o yaml > j1.yaml
* * k run cj1 --image=nginx --restart=OnFailure --schedule="*/1 * * * * " --dry-run -o yaml > cj1.yaml

* $ kubectl run nginx --image=nginx --restart=Never   (pod)
* $ kubectl run nginx --image=nginx   (deployment)
* $ kubectl run busybox --image=busybox --restart=OnFailure   (job)
* $ kubectl run busybox --image=busybox --schedule="* * * * *"  --restart=OnFailure (cronJob)

https://medium.com/faun/how-to-pass-certified-kubernetes-administrator-cka-exam-on-first-attempt-36c0ceb4c9e
* kubectl run nginx image=nginx --port=80 --record
* kubectl rollout history deployment nginx 
* kubectl rollout status deployment nginx
* kubectl rollout undo deployment nginx  --to-revision=2


* * kubectl run nginx image=nginx  --port=80  --record
* * kubectl set image deployment nginx nginx=nginx:1.2
* * kubectl rollout history deployment nginx
* * kubectl rollout status deployment nginx
* * kubectl rollout undo deployment nginx  --to-revision=2 
* * kubectl autoscale deployment nginx  --cpu-percent=50  -- min=1  -- max 2
* * kubectl run nginx3  --image=nginx  --requests=cpu=200m  --limits=cpu=300m  --requests=memory=1Gi  --limits=memory=2Gi
* * kubectl run hello  --schedule=”*/1 * * * *”  --restart=OnFailure  -- image=busybox  -- /bin/sh -c “date; echo Hello from the kubernetes cluster”
* * kubectl port-forward redis-master-765d459796–258hz 6379:6379 
* * kubectl get pods redis-master-765d459796–258hz -o yaml
* * kubectl create secret docker-registry  --dry-run=true registryhttps  --docker-server=https://example.com:5000  --docker-username=username  --docker-password=password --docker-email=docker@docker.com -o yaml
* * kubectl create secret generic db-user-pass  --from-file=./username.txt  --from-file=./password.txt (echo -n ‘username’ > ./username.txt, echo -n ‘password’ > ./pass)
* * kubectl get secrets -o yaml
* * kubectl create secret generic db-pass  --from-literal=username=<username>  --from-lieral=password=<somebase64password>
* * kubectl top node NODE_NAME
* * kubectl top pod  --namespace=<namespace>
* * kubectl top pod POD_NAME  --containers 
* * kubectl top pod -l name=myLabel 
* * Kubectl rollout resume deploy/nginx
* * kubectl -n kube-system describe secret $(kubectl -n kube-system get secret | grep username | awk ‘{print }’)

*Useful sites : 
https://ahmet.im/blog/kubernetes-network-policy/