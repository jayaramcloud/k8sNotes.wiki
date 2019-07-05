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

## *** openssl, cfssl, systemd, etcdctl**
## *** taints/tolerations, podsecurity policies, custom kubernetes scheduler**



*Useful sites : 
https://ahmet.im/blog/kubernetes-network-policy/