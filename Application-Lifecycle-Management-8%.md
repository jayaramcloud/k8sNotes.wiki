* • Understand Deployments and how to perform rolling updates and rollbacks.
* • Know various ways to configure applications.
* • Know how to scale applications.
* • Understand the primitives necessary to create a self-healing application.

**Sample Tasks : **
 k create secret generic only-jay-secret --from-literal=foot=ball -o yaml --dry-run > mysec.yaml
vi mysec.yaml
 cat mysec.yaml
apiVersion: v1
data:
  foot: YmFsbA==
kind: Secret
metadata:
  creationTimestamp: null
  name: only-jay-secret

jayaram_linux1@cloudshell:~/0607 (dbconn01)$ k create -f mysec.yaml
secret/only-jay-secret created

jayaram_linux1@cloudshell:~/0607 (dbconn01)$ k get secrets only-jay-secret -o yaml
apiVersion: v1
data:
  foot: YmFsbA==
kind: Secret
metadata:
  creationTimestamp: "2019-07-06T19:59:15Z"
  name: only-jay-secret
  namespace: default
  resourceVersion: "8112778"
  selfLink: /api/v1/namespaces/default/secrets/only-jay-secret
  uid: 881eae78-a028-11e9-8432-42010a800251
type: Opaque

jayaram_linux1@cloudshell:~/0607 (dbconn01)$ echo "" | bas
base32    base64    basename  bash      bashbug
jayaram_linux1@cloudshell:~/0607 (dbconn01)$ echo "YmFsbA==" | base64 --decode
ball
jayaram_linux1@cloudshell:~/0607 (dbconn01)$


jayaram_linux1@cloudshell:~/0607 (dbconn01)$ k create -f secret-pod.yaml --dry-run
pod/secretspod created (dry run)
jayaram_linux1@cloudshell:~/0607 (dbconn01)$ k create -f secret-pod.yaml 
pod/secretspod created
jayaram_linux1@cloudshell:~/0607 (dbconn01)$ k get pods
NAME         READY   STATUS              RESTARTS   AGE
poddy        1/1     Running             0          12m
secretspod   0/1     ContainerCreating   0          2s
jayaram_linux1@cloudshell:~/0607 (dbconn01)$ cat secret-pod.yaml
apiVersion: v1
kind: Pod
metadata:
 name: secretspod
spec:
   containers:
    - name: secretspod
      image: nginx
      volumeMounts:
       - name: secret-volume
         mountPath: /etc/secret/volume
   volumes:
      - name: secret-volume
        secret:
          secretName: only-jay-secret

jayaram_linux1@cloudshell:~/0607 (dbconn01)$ k exec -it secretspod --  cat /etc/secret/volume/foot ; echo \ ;
ball