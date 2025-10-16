Welcome to the NVIDIA GPU Drivers Kernel-RT.

**Goal**: The goal of this document is to provide a proof of concept to see if the NVIDIA GPU Operator will compile and run the NVIDIA gpu drivers when a realtime kernel is running on the OpenShift worker nodes.

**Disclaimer**:  This document does not indicate that this configuration is support by Red Hat or NVIDIA but rather demonstrates the technological possibility of running the drivers in a kernel-rt environment.

## Environment

The environment this was tested on was the following:

 * OpenShift 4.19.11 cluster
 * Two worker nodes consisting of R760xa with two NVIDIA L40S GPUs each
 * NFD operator installed and and configured
 * NVIDIA GPU Operator installed 

## Workflow

The first step to trying this test was to create a MachineConfig that will install the realtime kernel on our workers.  We can use the following yaml file to achieve that.

~~~bash
$ cat <<EOF > machineconfig-realtime-kernel.yaml
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfig
metadata:
  labels:
    machineconfiguration.openshift.io/role: "worker"
  name: 99-worker-kernel-rt
spec:
  kernelType: realtime
EOF
~~~

We can then create the MachineConfig on the cluster.

~~~bash
$ oc create -f machineconfig-realtime-kernel.yaml 
machineconfig.machineconfiguration.openshift.io/99-worker-kernel-rt created
~~~

Each worker node will reboot and we can monitor this through the following command.

~~~bash
$ oc get mcp
NAME     CONFIG                                             UPDATED   UPDATING   DEGRADED   MACHINECOUNT   READYMACHINECOUNT   UPDATEDMACHINECOUNT   DEGRADEDMACHINECOUNT   AGE
master   rendered-master-5e7c05365dad5cb1e5f96a9c14f6cee9   True      False      False      3              3                   3                     0                      29d
worker   rendered-worker-213acfcc255f377939857a512e933ff0   False     True       False      2              0                   0                     0                      29d
~~~

Once all the workers have finished updating we can validate by opening a debug pod to confirm the realtime kernel is installed.   

~~~bash
$ oc debug node/nvd-srv-29.nvidia.eng.rdu2.dc.redhat.com
Starting pod/nvd-srv-29nvidiaengrdu2dcredhatcom-debug-gzqd8 ...
To use host binaries, run `chroot /host`
Pod IP: 10.6.135.8
If you don't see a command prompt, try pressing enter.
sh-5.1# chroot /host
sh-5.1# uname -a
Linux nvd-srv-29.nvidia.eng.rdu2.dc.redhat.com 5.14.0-570.39.1.el9_6.x86_64+rt #1 SMP PREEMPT_RT Sat Aug 23 04:24:15 EDT 2025 x86_64 x86_64 x86_64 GNU/Linux
~~~

Next we need to add the following under the driver section of the gpu-cluster-policy.

~~~bash
    env:
    - name: IGNORE_PREEMPT_RT_PRESENCE
      value: "1"
~~~

The complete file used looked like the following.

~~~bash
$ cat <<EOF > gpu-rt-cluster-policy.yaml 
apiVersion: nvidia.com/v1
kind: ClusterPolicy
metadata:
  name: gpu-cluster-policy
spec:
  vgpuDeviceManager:
    config:
      default: default
    enabled: true
  migManager:
    config:
      default: all-disabled
      name: default-mig-parted-config
    enabled: true
  operator:
    defaultRuntime: crio
    initContainer: {}
    runtimeClass: nvidia
    use_ocp_driver_toolkit: true
  dcgm:
    enabled: true
  gfd:
    enabled: true
  dcgmExporter:
    config:
      name: ''
    serviceMonitor:
      enabled: true
    enabled: true
  cdi:
    default: false
    enabled: false
  driver:
    licensingConfig:
      nlsEnabled: true
      configMapName: ''
    kernelModuleType: open
    certConfig:
      name: ''
    kernelModuleConfig:
      name: ''
    upgradePolicy:
      autoUpgrade: true
      drain:
        deleteEmptyDir: false
        enable: false
        force: false
        timeoutSeconds: 300
      maxParallelUpgrades: 1
      maxUnavailable: 25%
      podDeletion:
        deleteEmptyDir: false
        force: false
        timeoutSeconds: 300
      waitForCompletion:
        timeoutSeconds: 0
      kernelModuleType: auto
    repoConfig:
      configMapName: ''
    virtualTopology:
      config: ''
    enabled: true
    useNvidiaDriverCRD: false
    env:
    - name: IGNORE_PREEMPT_RT_PRESENCE
      value: "1"
  devicePlugin:
    config:
      name: ''
      default: ''
    mps:
      root: /run/nvidia/mps
    enabled: true
  gdrcopy:
    enabled: true
  kataManager:
    config:
      artifactsDir: /opt/nvidia-gpu-operator/artifacts/runtimeclasses
  mig:
    strategy: single
  sandboxDevicePlugin:
    enabled: true
  validator:
    plugin:
      env:
        - name: WITH_WORKLOAD
          value: 'false'
  nodeStatusExporter:
    enabled: true
  daemonsets:
    rollingUpdate:
      maxUnavailable: '1'
    updateStrategy: RollingUpdate
  sandboxWorkloads:
    defaultWorkload: container
    enabled: false
  gds:
    enabled: false
  vgpuManager:
    enabled: false
  vfioManager:
    enabled: true
  toolkit:
    installDir: /usr/local/nvidia
    enabled: true
~~~

Then create the gpu cluster policy on the cluster.

~~~bash
$ oc create -f gpu-rt-cluster-policy.yaml 
clusterpolicy.nvidia.com/gpu-cluster-policy created
~~~~

After a few minutes all the pods should be running and we can verify.

~~~bash
$ oc get pods -n nvidia-gpu-operator
NAME                                           READY   STATUS      RESTARTS   AGE
gpu-feature-discovery-v8nwq                    1/1     Running     0          10m
gpu-feature-discovery-x2h2c                    1/1     Running     0          10m
gpu-operator-7c78bd979-tlg9l                   1/1     Running     0          43m
nvidia-container-toolkit-daemonset-668xg       1/1     Running     0          10m
nvidia-container-toolkit-daemonset-8tmtc       1/1     Running     0          10m
nvidia-cuda-validator-lg85p                    0/1     Completed   0          8m45s
nvidia-cuda-validator-xbn7x                    0/1     Completed   0          8m45s
nvidia-dcgm-exporter-672jd                     1/1     Running     0          10m
nvidia-dcgm-exporter-wdfzz                     1/1     Running     0          10m
nvidia-dcgm-hq72d                              1/1     Running     0          10m
nvidia-dcgm-k7ggc                              1/1     Running     0          10m
nvidia-device-plugin-daemonset-2g4f4           1/1     Running     0          10m
nvidia-device-plugin-daemonset-qs8pv           1/1     Running     0          10m
nvidia-driver-daemonset-9.6.20250826-1-df6vf   3/3     Running     0          10m
nvidia-driver-daemonset-9.6.20250826-1-p9k8m   3/3     Running     0          10m
nvidia-node-status-exporter-4thkk              1/1     Running     0          10m
nvidia-node-status-exporter-klntl              1/1     Running     0          10m
nvidia-operator-validator-kxkrt                1/1     Running     0          10m
nvidia-operator-validator-q2zmf                1/1     Running     0          10m
~~~

Finally we can confirm the GPUs are visible by using `nvidia-smi` in a remote shell into the NVIDIA daemonset driver container.

~~~bash
$ oc rsh -n nvidia-gpu-operator nvidia-driver-daemonset-9.6.20250826-1-df6vf
sh-5.1# nvidia-smi
Thu Oct 16 15:41:02 2025       
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 580.82.07              Driver Version: 580.82.07      CUDA Version: 13.0     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  NVIDIA L40S                    On  |   00000000:61:00.0 Off |                    0 |
| N/A   26C    P8             34W /  350W |       0MiB /  46068MiB |      0%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+
|   1  NVIDIA L40S                    On  |   00000000:E1:00.0 Off |                    0 |
| N/A   26C    P8             34W /  350W |       0MiB /  46068MiB |      0%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|  No running processes found                                                             |
+-----------------------------------------------------------------------------------------+
~~~

