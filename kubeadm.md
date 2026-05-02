===================================== **Deploying Multiple Cluster using kubeadm** ==================================================

**using kubernetes documentation or google kubeadm installation on ubuntu**
== https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/
== here you'll find proper documentation/requirements before installing k8s on VM/ec2

======================== **Run on all 3 or as many nodes you have (including master and all worker)** ====================================
Step 1. sudo swapoff -a  (Disable swap) == *The default behavior of a kubelet is to fail to start if swap memory is detected on a node. This means that swap should either be disabled or tolerated by kubelet.*

Step 2. Install container runtime (docker,crio,containerd)
**=== sudo apt update
**=== sudo apt install -y docker.io
**=== sudo systemctl enable docker

Step 3. Install kubernetes tools(kubeadm, kubelet and kubectl)
==**kubeadm**: the command to bootstrap the cluster.
==**kubelet**: the component that runs on all of the machines in your cluster and does things like starting pods and containers.
==**kubectl**: the command line util to talk to your cluster.

=================================== **Commands for Installing kubeadm, kubectl and kubelet** =============================================
1. ===  sudo apt-get update
# apt-transport-https may be a dummy package; if so, you can skip that package
sudo apt-get install -y apt-transport-https ca-certificates curl gpg

2. # If the directory `/etc/apt/keyrings` does not exist, it should be created before the curl command, read the note below.
# sudo mkdir -p -m 755 /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.35/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

3. # This overwrites any existing configuration in /etc/apt/sources.list.d/kubernetes.list
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.35/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list

4. sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl

5. sudo systemctl enable --now kubelet
==========================================================================================================================================

Step 4. Initialize MASTER NODE (Run ONLY on master:)
sudo kubeadm init
=== After this, you will get a JOIN COMMAND like:
kubeadm join <IP>:6443 --token abc... --discovery-token-ca-cert-hash sha256:xyz...
*VERY IMPORTANT copy this command*

Step 5. Configure kubectl (on MASTER node) **You'll get this command after init kubeadm**
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

Step 6. Install CNI (Networking) **this command you'll get also in after **kubeadm init**
*Without this, pods won't run! and you'll see cluster status:not ready*
Use: kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml

Step 7. Join Worker Nodes
== Run the JOIN command(that you get after kubeadm init(token)) on: worker-node-1,worker-node-2 etc(as many worker nodes you have in cluster)
**if worker node is stuck or fail while connecting to cluster/master node, then add rule in master/control plane VM Security group and add 6443 port anywhere ipv4** [Port 6443(API Server port) is Blocked (Most Common), The worker can't reach the control plane's API server]
Step 8. Verify Cluster On MASTER:
kubectl get nodes
Output:
master        Ready
worker-1      Ready
worker-2      Ready
