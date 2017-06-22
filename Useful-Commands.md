Delete all pods that are hanging on `Termination` state:
~~~
kubectl get pods --all-namespaces | grep Terminating | tr -s ' ' | cut -d ' ' -f1,2 | while read namespace pod ; do kubectl -n $namespace delete  --grace-period=0 --force pod $pod ; done
~~~