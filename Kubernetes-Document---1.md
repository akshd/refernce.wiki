OverView Of K8: 

* The abstractions in Kubernetes allow you to deploy containerized applications to a cluster without tying them specifically to individual machines.
* Kubernetes automates the distribution and scheduling of application containers across a cluster in a more efficient way. * * Kubernetes is an open-source platform and is production-ready.
* Kubernetes is a production-grade, open-source platform that orchestrates the placement (scheduling) and execution of application containers within and across computer clusters.
* The Master is responsible for managing the cluster. The master coordinates all activities in your cluster, such as scheduling applications, maintaining applications' desired state, scaling applications, and rolling out new updates.
* A node is a VM or a physical computer that serves as a worker machine in a Kubernetes cluster. Each node has a Kubelet, which is an agent for managing the node and communicating with the Kubernetes master.
* A Kubernetes cluster that handles production traffic should have a minimum of three nodes.
*  The master schedules the containers to run on the cluster's nodes. The nodes communicate with the master using the Kubernetes API, which the master exposes. End users can also use the Kubernetes API directly to interact with the cluster.