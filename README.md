# cloud-pak-deployer-storage-fusion

This repo is using [Cloud pak deployer](https://ibm.github.io/cloud-pak-deployer).

This repo has two purposes:
1. Build the Cloud pak deployed in Openshift making it available to deploying Cloud paks.
2. Containing the configuration that will be used by the Cloud pak deployer

## Instructions

1. Run the following commands to setup resources - ONCE, no Job - cloud pak deployer
```bash
oc create -f https://raw.githubusercontent.com/bganslandt/cloud-pak-deployer-storage-fusion/openrag-wxo-540/resources/resources.yaml
```
2. Add your entitlement key in a secret using the following command. You will need to insert your IBM entitlement registry key where indicated.
```bash
oc create secret generic cloud-pak-deployer-input -n cloud-pak-deployer --from-literal entitlement-key="<your entitlement key>"
```
3. Remove old config and run the Job:
```bash
oc delete job cloud-pak-deployer -n cloud-pak-deployer
oc create -f https://raw.githubusercontent.com/bganslandt/cloud-pak-deployer-storage-fusion/openrag-wxo-540/resources/job.yaml
```
4. Logs can be followed with
```bash
oc logs -f -n cloud-pak-deployer job/cloud-pak-deployer
```
5. tail latest detailed log inside cpd pod
```bash
oc -n cloud-pak-deployer exec $(oc get po -n cloud-pak-deployer -oname | findstr "debug") -it -- /bin/bash
cd /Data/cpd-status/log/ && echo '===> LOGS: ===' && ls -lArt && echo '==============' && tail -n 50 -f $(ls -Art | grep -v 'cloud-pak-deployer.log' | tail -1)
```

# Related commands:

1. list licensed components
```bash
oc get cm cpd-applied-entitlements -o json
oc get ibmlicensingdefinition
```

2. delete a specific entitlement, e.g. addonidspark
```bash
oc delete ibmlicensingdefinition addonidspark -n aigov2
```


3. see what is waiting
```bash
oc get wo -n aigov2
oc get wo wo -n aigov2 -o jsonpath='{.status.progressMessage}{"\n"}{.status.deployingStatus.status}{"\n"}'
oc get wo wo -n aigov2 -o jsonpath='{.status.componentStatus.unverifiedComponents}'
```
