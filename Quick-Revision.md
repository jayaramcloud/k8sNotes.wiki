# PER POD
limits: requests: &  memory:
  
kind: LimitRange  
 
Task: CORDON = Unschedulable
kubectl --v=6 drain <node-name>

configMapKeyRef:

volumeMounts: a configMap Volume

kind: PersistentVolume a storage with 1Gi , REadWriteMany and nfs
  
kind: PersistentVolumeClaim  , ReadWriteMany of 200M

   volumeMounts:
   - name: nfs-vol
     mountPath: /opt
    ports:
    - containerPort: 80
      protocol: TCP
     resources: {}
  volumes: #<<-- These four lines
  - name: nfs-vol
    persistentVolumeClaim:
      claimName: pvc-one
      
kind: ResourceQuota
metadata:
name: storagequota
spec:
 hard:
  persistentvolumeclaims: "10"
  requests.storage: "500Mi"
  
  Pod
    volumeMounts:
    - name: redis-storage
      mountPath: /data/redis
      readOnly: false
  volumes:
  - name: redis-storage
    emptyDir: {}

Pod
volumeMounts:
      - name: hostvolrun
        mountPath: /myrun
  volumes:
  - name: hostvolrun
    hostPath:
      path: /var/run

Pod
volumeMounts:
    - mountPath: /test-ebs
      name: test-volume
  volumes:
  - name: test-volume
    # This AWS EBS volume must already exist.
    awsElasticBlockStore:
      volumeID: <volume-id>
      fsType: ext4

volumeMounts:
    - mountPath: /test-pd
      name: test-volume
  volumes:
  - name: test-volume
    # This GCE PD must already exist.
    gcePersistentDisk:
      pdName: my-data-disk
      fsType: ext4


kind: PersistentVolume
spec:
  storageClassName: manual
  capacity:
    storage: 15Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: "/mnt/data"
---
kind: PersistentVolumeClaim
spec:
  storageClassName: manual
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 20Gi


kind: PersistentVolume
metadata:
  name: nfs-backup-volume
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteMany
  nfs:
    server: "my-nfs-server"
    path: "/my/nfs/jenkins-test"
---
kind: PersistentVolumeClaim
metadata:
  name: nfs-backup-volume-claim
spec:
  resources:
    requests:
      storage: 1Gi
  accessModes:
    - ReadWriteMany
  selector:
    matchLabels:
      volume: nfs-backup-volume