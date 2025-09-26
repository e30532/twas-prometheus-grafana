Note: This document demonstrates simple steps to easily send tWAS statistics to Prometheus and visualize them in Grafana. Encryption and authentication are disabled, which makes this setup unsuitable for production use. The content is intended for debugging purposes only and provides a brief overview of how it works.   


1. Provision a OCP cluster.  
```
# oc get clusterversion
NAME      VERSION   AVAILABLE   PROGRESSING   SINCE   STATUS
version   4.19.10   True        False         13m     Cluster version is 4.19.10
```


2. Create a project  
```
# oc new-project grafana
```


3. Install prometheus operator   
<img width="423" height="267" alt="image" src="https://github.com/user-attachments/assets/b5b44aef-71b9-4a11-a32c-e3990824943f" /><br>
<img width="460" height="316" alt="image" src="https://github.com/user-attachments/assets/42b16ce8-9d03-4364-b24b-940c6ab3d4d2" /><br>


4. Create a prometheus instance.  
<img width="208" height="311" alt="image" src="https://github.com/user-attachments/assets/d66e964f-999a-41dc-99f1-8432503ea105" /><br>
```
apiVersion: monitoring.coreos.com/v1
kind: Prometheus
metadata:
  name: example
  namespace: grafana
spec:
  replicas: 1
  serviceAccountName: prometheus-k8s
  serviceMonitorSelector: {}
  scrapeInterval: 30s
  evaluationInterval: 30s
  portName: web
```


5. Install grafana operator   
<img width="291" height="283" alt="image" src="https://github.com/user-attachments/assets/8c2e39b7-155b-4544-8d68-5eb9e3d09c01" /><br>
<img width="292" height="309" alt="image" src="https://github.com/user-attachments/assets/9a04796a-29b6-46b6-816d-f5c61c28a1b0" /><br>


6. Create a grafana instance   
<img width="297" height="312" alt="image" src="https://github.com/user-attachments/assets/0482c12e-c20b-4259-834d-10d1c8871f1c" /><br>

```
kind: Grafana
apiVersion: grafana.integreatly.org/v1beta1
metadata:
  labels:
    dashboards: grafana-a
    folders: grafana-a
  name: grafana-a
  namespace: grafana
spec:
  config:
    auth:
      disable_login_form: 'false'
    log:
      mode: console
    security:
      admin_password: admin
      admin_user: admin
```

7. expose grafana service

```
# oc expose service/grafana-a-service
route/grafana-a-service exposed
# oc get route
NAME                HOST/PORT                                                  PATH   SERVICES            PORT      TERMINATION   WILDCARD
grafana-a-service   grafana-a-service-grafana.apps.***.**.**.ibm.com          grafana-a-service   grafana                 None
```

http://grafana-a-service-grafana.apps.***.**.**.ibm.com      
<img width="287" height="240" alt="image" src="https://github.com/user-attachments/assets/f5b49dfd-3f23-451e-ba75-66f2e2971332" /><br>


8. Create several objects so that prometheus retrieves statistics from WAS.

```
# cat pmi.yaml 
apiVersion: v1
kind: Service
metadata:
  name: twas-metrics
  namespace: grafana
  labels:
    app: twas
spec:
  ports:
  - name: metrics
    port: 9084     <--- JVM port where metrics.ear is running.
---
apiVersion: v1
kind: Endpoints
metadata:
  name: twas-metrics
  namespace: grafana
subsets:
  - addresses:
      - ip: *.*.*.*   <--- WAS host address
    ports:
      - name: metrics
        port: 9084
---
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: twas-metrics
  namespace: grafana
spec:
  selector:
    matchLabels:
      app: twas
  endpoints:
  - port: metrics
    path: /metrics
    interval: 30s
# oc apply -f pmi.yaml 
service/twas-metrics created
endpoints/twas-metrics created
servicemonitor.monitoring.coreos.com/twas-metrics created
```

9. Create a datasource in grafana console.   
<img width="449" height="180" alt="image" src="https://github.com/user-attachments/assets/b250a0b3-3ae9-43e0-8764-e56418da77b3" /><br>

Specify the prometheus’s service name and port   
<img width="330" height="327" alt="image" src="https://github.com/user-attachments/assets/e4f81a2f-9dac-4b31-8ca6-e1f5f80aae6f" /><br>


Now we can view WAS statistics from grafana dashboard.   
<img width="786" height="578" alt="image" src="https://github.com/user-attachments/assets/168160d8-994a-4a41-84fb-b85dffdc755e" /> <br>   

In this example, metics.ear is running on server2. This application retrieves statistics from all JVMs and prometheus retreives them periodically.   
The equivalent data can be seen at http://server's host:9084/metrics    
<img width="686" height="116" alt="image" src="https://github.com/user-attachments/assets/1860274a-5be0-498b-a37b-17777001c9d2" />   

