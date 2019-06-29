**Appy : **
kubectl apply -f calico.yaml
kubectl apply -f rbac-kdd.yaml
kubectl apply -f rolebindprod.yaml
kubectl apply -n sock-shop -f complete-demo.yaml
**Cluster :**
kubectl cluster-info
kubectl cluster-info dump
kubectl config get-contexts
kubectl config set-credentials -h
kubectl config <Tab><Tab>
kubectl config view
kubectl config view |grep server
kubectl --context=DevDan-context get pods
kubectl --context=ProdDan-context get pods
CREATE:
kubectl create deployment hog --image vish/stress
kubectl create deployment nginx --image=nginx
kubectl create deployment two --image=nginx --dry-run -o yaml
kubectl create -f car-map.yaml
kubectl create -f crd.yaml
kubectl create -f https://bit.ly/2G4e9Hu
kubectl create -f ingress.rbac.yaml
kubectl create -f metrics-server/deploy/1.8+/
kubectl create namespace sock-shop
kubectl create ns development
DELETE:
kubectl delete configmap fast-car colors
kubectl delete cronjobs.batch sleepy
kubectl delete deployment nginx
kubectl delete deployments nginx
kubectl delete ds ds-two
kubectl delete ep nginx
kubectl delete -f complete-demo.yaml
kubectl delete po curlpod
kubectl delete pod shell-demo
kubectl delete pods vip other
kubectl delete po -l system=IsolatedPod
kubectl delete po nginx-1423793266-7f1qw
kubectl delete pvc pvc-one
kubectl delete pv pvvol-1
kubectl delete pv/pvvol-1
kubectl delete rs rs-one --cascade=false
kubectl delete svc nginx
DESCRIBE
kubectl describe crd crontab<Tab>
kubectl describe ct
kubectl describe deployment hog
kubectl describe deployment nginx
kubectl describe ds |grep Image:
kubectl describe jobs.batch sleepy
kubectl describe node | grep -i taint
kubectl describe node lfs458-node-1a0a
kubectl describe nodes |grep -i label
kubectl describe nodes |grep -i taint
kubectl describe ns small
kubectl describe pod nginx-nfs-1054709768-s8g28
kubectl describe po ds-two-8lx7k |grep Image:
kubectl describe rs rs-one
kubectl describe secret default-token-jdqp7
DRAIN
kubectl drain lfs458-worker
kubectl drain lfs458-worker --ignore-daemonsets
EDIT:
kubectl edit ds ds-two
kubectl edit ingress ingress-test
kubectl edit po rs-one-3c6pb
kubectl exec -it thirdpage-5cf8d67664-zcmfh -- /bin/bash
kubectl expose deployment/nginx
kubectl expose deployment nginx --type=LoadBalancer
kubectl expose -h
GET:
kubectl get configmap colors
kubectl get configmap colors -o yaml
kubectl get crd
kubectl get cronjobs.batch
kubectl get CronTab
kubectl get ct
kubectl get deployment
kubectl get deployment --all-namespaces
kubectl get deployment hog -o yaml
kubectl get deployment nginx
kubectl get deployment nginx --export -o json
kubectl get deployment nginx -o yaml
kubectl get deployment nginx -o yaml > first.yaml
kubectl get deployments
kubectl get deployments nginx --export -o yaml
kubectl get deployments secondapp -o yaml |grep -i label -A2
kubectl get deploy --namespace=small
kubectl get deploy,pod
kubectl get endpoints
kubectl get ep
kubectl get ep nginx
kubectl get events
kubectl get job
kubectl get jobs
kubectl get jobs.batch
kubectl get jobs.batch sleepy -o yaml
kubectl get job sleepy -o yaml
kubectl get LimitRange
kubectl get LimitRange --all-namespaces
kubectl get ns,namespace
kubectl get node,nodes
kubectl get nodes --show-labels
kubectl get po,pod,pods
kubectl get po --all-namespaces
kubectl get pods --all-namespaces
kubectl get pods -l app=nginx --all-namespaces
kubectl get po -L system
kubectl get po -o wide
kubectl get pv
kubectl get pvc
kubectl get pv/pvvol-1
kubectl get pv/pvvol-1 -o yaml
kubectl get rs
kubectl get sa,roles,rolebindings,clusterroles,clusterrolebindings --all-namespaces -o json
kubectl get secrets
kubectl get secrets --all-namespaces
kubectl get svc
kubectl get svc --all-namespaces
kubectl get svc nginx
kubectl get svc -n sock-shop
LABEL:
kubectl label node lfs458-worker systemnode/
kubectl label nodes lfs458-node-1a0a status=vip
kubectl label nodes lfs458-worker status=other
kubectl logs hog-1603763060-x3vnn
NAMESPACE:
kubectl -n accounting delete deploy nginx-one
kubectl -n accounting delete pods -l app=nginx
kubectl -n accounting expose deployment nginx-one
kubectl -n accounting get deploy --show-labels
kubectl -n accounting get ep nginx-one
kubectl -n kube-s<Tab> g<Tab> po<Tab>
kubectl -n kube-system describe secrets kubernetes-dashboard-token-<Tab>
kubectl -n kube-system edit deployment metrics-server
kubectl -n kube-system edit svc kubernetes-dashboard
kubectl -n kube-system get svc kubernetes-dashboard
kubectl -n kube-system logs metrics-server<TAB>
kubectl -n kube-system logs <Tab><Tab>
kubectl -n production describe role dev-prod
kubectl -n small delete pvc/pvc-one
kubectl -n small describe deploy/nginx-nfs
kubectl -n small edit resourcequota
kubectl -n accounting delete deploy -l system=secondary
kubectl -n accounting describe pod nginx-one-74dd9d578d-fcpmv
kubectl -n accounting expose deployment nginx-one --type=NodePort --name=service-lab
kubectl --namespace=low-usage-limit create -f low-resource-range.yaml
kubectl -n kube-system delete pod coredns-576cbf47c7-vq5dz coredns-576cbf47c7-rn6v4
kubectl -n kube-system get secrets certificate<Tab> -o yaml
kubectl -n kube-system logs kube-apiserver-lfs458-1-11-1update-cm35
kubectl -n kube-system logs tiller-deploy-84b97f465c-76lvs
kubectl -n kube-system patch deployment tiller-deploy -p {"spec":{"template":{"spec":{"serviceAccount":"tiller"}}}}
kubectl -n low-usage-limit create deployment limited-hog --image vish/stress
kubectl -n low-usage-limit get pod limited-hog-2556092078-wnpnv -o yaml
kubectl -n small create -f low-resource-range.yaml
kubectl -n small delete resourcequota storagequota
kubectl -n sock-shop delete deployment catalogue catalogue-db front-end orders
kubectl -n sock-shop delete pod catalogue-4293036822-sp5kt catalogue-db-1846494424-qzhvk front-end-2337481689-6s65c orders-208161811-1gc6k orders-db-2069777334-4sp01
PROXY:
kubectl proxy --api-prefix=/
kubectl proxy --api-prefix=/ &
kubectl proxy -h
kubectl replace -f first.yaml
ROLLOUT
kubectl rollout history ds ds-one
kubectl rollout history ds ds-one --revision=1
kubectl rollout history ds ds-one --revision=2
kubectl rollout history ds ds-two
kubectl rollout history ds ds-two --revision=2
kubectl rollout status ds ds-two
kubectl rollout undo ds ds-one --to-revision=1
SCALE:
kubectl scale deployment nginx --replicas=0
kubectl scale deployment nginx --replicas=2
kubectl scale deployment nginx --replicas=3
SET:
kubectl set image ds ds-one nginx=nginx:1.12.1-alpine
NODES:
kubectl taint nodes lfs458-worker bubbanode/
kubectl taint nodes --all node.kubernetes.io/not-readynode/
kubectl taint nodes --all node-role.kubernetes.io/masternode/
kubectl taint nodes lfs458-worker bubba=value:NoExecute
kubectl taint nodes lfs458-worker bubba=value:NoSchedule
kubectl taint nodes lfs458-worker bubba=value:PreferNoSchedule
kubectl top nodes
kubectl top pods --all-namespaces
kubectl uncordon lfs458-worker

   LONGER kubectl Commands : 

kubectl config set-context DevDan-context --cluster=kubernetes --namespace=development --user=DevDan
kubectl config set-context ProdDan-context --cluster=kubernetes --namespace=production --user=DevDan
kubectl config set-credentials DevDan --client-certificate=/home/student/DevDan.crt --client-key=/home/student/DevDan.key
kubectl --context=DevDan-context create deployment nginx --image=nginx
kubectl --context=DevDan-context delete deploy nginx
kubectl create clusterrolebinding kubernetes-dashboard --clusterrole=cluster-admin --serviceaccount=kube-system:kubernetes-dashboard
kubectl create clusterrolebinding tiller-cluster-rule --clusterrole=cluster-admin --serviceaccount=kube-system:tiller
kubectl create deployment secondapp --image=nginx
kubectl create -f nfs-pod.yaml -n small
kubectl create serviceaccount --namespace kube-system tiller
kubectl delete deployment secondapp thirdpage
kubectl delete pods -l app=nginx --all-namespaces
kubectl describe pod nginx-7cbc4b4d9c-d27xw | grep Node:
kubectl drain lfs458-worker --ignore-daemonsets --delete-local-data
kubectl exec -it shell-demo /bin/bash -c cat /etc/cars/car.trim
kubectl exec -it shell-demo /bin/bash -c df -ha |grep car
kubectl exec -it shell-demo /bin/bash -c echo $ilike
kubectl exec -it shell-demo /bin/bash -c env
kubectl exec nginx-1423793266-13p69 printenv |grep KUBERNETES
kubectl expose deployment secondapp --type=NodePort --port=80
kubectl get deployment hog --export -o yaml > hog.yaml
kubectl get ds ds-one -o yaml | grep -A 1 Strategy
kubectl get secret -n default illmannered-salamander-mariadb -o jsonpath="{.data.mariadb-root-password}" | base64 --decode
kubectl label node lfs458-worker system=secondOne
kubectl patch pv pvvol-1 -p {"spec":{"persistentVolumeReclaimPolicy":"Delete"}}
kubectl run -i -t busybox --image=busybox --restart=Never
kubectl run -i --tty ubuntu --image=ubuntu:16.04 --restart=Never bash -il

