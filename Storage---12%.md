* • Understand persistent volumes and know how to create them.
* • Understand access modes for volumes.
* • Understand persistent volume claims primitive.
* • Understand Kubernetes storage objects.
* • Know how to configure applications with persistent storage.


* apiVersion: v1
* kind: PersistentVolume
* metadata:
*   name: pv-analytics
* spec:
*   capacity:
*     storage: 100Mi
*   accessModes:
*     - ReadWriteMany
*   hostPath:
*     path: "/pv/data-analytics"
    
https://theithollow.com/2019/03/04/kubernetes-persistent-volumes/

* apiVersion: v1
* kind: PersistentVolume
* metadata:
*   name: mysqlvol
* spec:
*   storageClassName: manual
*   capacity:
*     storage: 10Gi #Size of the volume
*   accessModes:
*     - ReadWriteOnce #type of access
*   hostPath:
*     path: "/mnt/data" #host location
 
*  apiVersion: v1
* kind: PersistentVolumeClaim
* metadata:
*   name: mysqlvol
* spec:
*   storageClassName: manual
*   accessModes:
*     - ReadWriteOnce
*   resources:
*     requests:
*       storage: 10Gi



* apiVersion: apps/v1 
* kind: Deployment 
* metadata: 
*   name: hollowdb 
*   labels: 
*     app: hollowdb
* spec: 
*   replicas: 1 
*   selector: 
*     matchLabels:
*       app: hollowdb
*   strategy:
*     type: Recreate 
*   template: 
*     metadata:
*       labels: 
*         app: hollowdb
*     spec:
*       containers:
*       - name: mysql 
*         image: eshanks16/hollowdb-mysql:v4 
*         imagePullPolicy: Always
*         ports:
*         - containerPort: 3306 
*         volumeMounts:
*         - name: mysqlstorage
*           mountPath: /var/lib/mysql
*       volumes:
*       - name: mysqlstorage
*         persistentVolumeClaim:
*           claimName: mysqlvol
---
* apiVersion: v1 
* kind: Service 
* metadata: 
*   name: hollowdb 
* spec: 
*   ports: 
*   - name: mysql
*     port: 3306
*     targetPort: 3306
*     protocol: TCP
*   selector: 
*     app: hollowdb
*     
*     
*     
* apiVersion: apps/v1
* kind: Deployment
* metadata:
*   labels:
*       app: hollowapp
*   name: hollowapp
* spec:
*   replicas: 1
*   selector:
*     matchLabels:
*       app: hollowapp
*   strategy:
*     type: Recreate
*   template:
*     metadata:
*       labels:
*         app: hollowapp
*     spec:
*       containers:
*       - name: hollowapp
*         image: eshanks16/k8s-hollowapp:v5
*         imagePullPolicy: Always
*         ports:
*         - containerPort: 5000
*         env:
*         - name: SECRET_KEY
*           value: "my-secret-key"
*         - name: DATABASE_URL
*           valueFrom: 
*             configMapKeyRef:
*               name: hollow-config
*               key: db.string
* ---
* apiVersion: v1
* kind: Service
* metadata:
*   name: hollowapp
*   labels:
*     app: hollowapp
* spec:
*   type: ClusterIP
*   ports:
*   - port: 5000
*     protocol: TCP
*     targetPort: 5000
*   selector:
*     app: hollowapp
* ---
* apiVersion: extensions/v1beta1
* kind: Ingress
* metadata:
*   name: hollowapp
*   labels:
*     app: hollowapp
* spec:
*   rules:
*   - host: hollowapp.hollow.local
*     http:
*       paths:
*       - path: /
*         backend:
*           serviceName: hollowapp
*           servicePort: 5000

* apiVersion: apps/v1
* kind: Deployment
* metadata:
*   labels:
*       app: hollowapp
*   name: hollowapp
* spec:
*   replicas: 1
*   selector:
*     matchLabels:
*       app: hollowapp
*   strategy:
*     type: Recreate
*   template:
*     metadata:
*       labels:
*         app: hollowapp
*     spec:
*       containers:
*       - name: hollowapp
*         image: eshanks16/k8s-hollowapp:v5
*         imagePullPolicy: Always
*         ports:
*         - containerPort: 5000
*         env:
*         - name: SECRET_KEY
*           value: "my-secret-key"
*         - name: DATABASE_URL
*           valueFrom: 
*             configMapKeyRef:
*               name: hollow-config
*               key: db.string
* ---
* apiVersion: v1
* kind: Service
* metadata:
*   name: hollowapp
*   labels:
*     app: hollowapp
* spec:
*   type: ClusterIP
*   ports:
*   - port: 5000
*     protocol: TCP
*     targetPort: 5000
*   selector:
*     app: hollowapp
* ---
* apiVersion: extensions/v1beta1
* kind: Ingress
* metadata:
*   name: hollowapp
*   labels:
*     app: hollowapp
* spec:
*   rules:
*   - host: hollowapp.hollow.local
*     http:
*       paths:
*       - path: /
*         backend:
*           serviceName: hollowapp
*           servicePort: 5000