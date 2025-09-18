# OpenShift High Availability Reference Architecture

This reference architecture document outlines strategies for deploying highly available applications on the Red Hat OpenShift platform, with a focus on maximizing uptime and resilience. It is structured by key layers and components, detailing their role in the system and how to achieve different levels of high availability.

---

## Layer 7: Application Layer

### Key Component: Message Broker, Database, Application

**What it represents:** This is the core of your application's business logic, where messages are processed, data is stored, and the application itself runs. These are the mission-critical services that handle the primary functions of your system.

**Key Components & Services:**

* **Deployments, StatefulSets:** Used to manage stateless and stateful applications, respectively.
* **OpenShift Operators (e.g., Strimzi):** Automate the entire lifecycle of complex applications like databases and message brokers, from deployment to upgrades and scaling.

**High Availability Considerations:**
Achieving HA for your core applications involves careful consideration of redundancy, data replication, and failover mechanisms.

**99% Uptime (Single Availability Zone)**

* **Architecture:** The Operator deploys a cluster with two or more replicas within a single AZ.

* **Diagram:**

```mermaid
graph TD
    subgraph "Availability Zone"
        subgraph "OpenShift Cluster"
            A[Application Replica]
            B[Application Replica]
            A -- "OCP Network" --> B
        end
    end
````



**99.9% Uptime (AZ Resilient)**

  * **Architecture:** The Operator deploys the cluster across three AZs, utilizing pod anti-affinity and rack awareness to ensure replicas are not co-located.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    subgraph "AZ 1"
        A[Application Replica]
    end
    subgraph "AZ 2"
        B[Application Replica]
    end
    subgraph "AZ 3"
        C[Application Replica]
    end
    A --- B
    A --- C
    B --- C
```



**99.99% Uptime (Highly Resilient)**

  * **Architecture:** A multi-AZ cluster with advanced monitoring, auto-scaling, and automated failover for critical components like a database primary.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    subgraph "Multi-AZ Cluster"
        subgraph "AZ 1"
            App1[Application]
        end
        subgraph "AZ 2"
            App2[Application]
        end
        subgraph "AZ 3"
            App3[Application]
        end
        subgraph "Automation & Monitoring"
            M[Metrics]
            CA[Cluster Autoscaler]
            DBFO[DB Failover]
        end
        M --> App1
        M --> App2
        M --> App3
        CA --> App1
        CA --> App2
        CA --> App3
        DBFO -- "Manages" --> App1
        DBFO -- "Manages" --> App2
        DBFO -- "Manages" --> App3
    end
```



**99.999% Uptime (Fault Tolerant)**

  * **Architecture:** Active/Active or Active/Passive replication to a cluster in another geographic region, managed by Red Hat Advanced Cluster Management (ACM).

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    subgraph "Region A"
        ClusterA[OpenShift Cluster]
    end
    subgraph "Region B"
        ClusterB[OpenShift Cluster]
    end
    ACM[Red Hat ACM]
    ClusterA <-->|"Data Replication"| ClusterB
    ACM -- "Manages" --> ClusterA
    ACM -- "Manages" --> ClusterB
```



-----

## Layer 7: Application Layer

### Key Component: Management UI / API

**What it represents:** This layer provides the interface for observability and control of your system. This includes user interfaces and APIs for monitoring application health, managing configurations, and interacting with the system.

**Key Components & Services:**

  * **Deployments, Services:** Used to deploy and expose the management UI and API with multiple replicas.
  * **OpenShift Web Console:** Provides a graphical user interface for managing and observing the OpenShift environment.

**High Availability Considerations:**
HA for management interfaces focuses on ensuring that even if one instance fails, administrators can still access and control the system.

**99% Uptime (Single Availability Zone)**

  * **Architecture:** Deployed with two replicas within a single AZ.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    subgraph "Availability Zone"
        subgraph "OpenShift Deployment"
            A[Web Console]
            B[Web Console]
        end
    end
```



**99.9% Uptime (AZ Resilient)**

  * **Architecture:** Deployed with three or more replicas across multiple AZs, with pod anti-affinity to prevent co-location.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    subgraph "AZ 1"
        A[Web Console]
    end
    subgraph "AZ 2"
        B[Web Console]
    end
    subgraph "AZ 3"
        C[Web Console]
    end
```



**99.99% Uptime (Highly Resilient)**

  * **Architecture:** Multi-AZ replicas with zero-downtime Canary or Blue/Green deployments, often managed via OpenShift GitOps.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    subgraph "OpenShift Deployment"
        Blue[Blue Pods]
        Green[Green Pods]
    end
    OG[OpenShift GitOps]
    OG -- "Manages" --> Blue
    OG -- "Manages" --> Green
    traffic(Traffic) --> Blue
    Blue -- "Gradual shift" --> Green
```



**99.999% Uptime (Fault Tolerant)**

  * **Architecture:** An Active/Active multi-region deployment managed by ACM with global load balancing to direct traffic to the healthy region.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    subgraph "Region A"
        ClusterA[OpenShift Cluster]
    end
    subgraph "Region B"
        ClusterB[OpenShift Cluster]
    end
    GLB[Global Load Balancer]
    GLB --> ClusterA
    GLB --> ClusterB
```



-----

## Layer 6: Presentation Layer

### Key Component: Data Serialization (e.g., Avro)

**What it represents:** This component defines the structure of your data in transit. It ensures that messages can be correctly understood and processed by producers and consumers, regardless of the application's programming language.

**Key Components & Services:**

  * **Deployments:** Used for packaging and running application components like a Schema Registry.

**High Availability Considerations:**
HA for data serialization focuses on ensuring the schema registry is always available to clients to validate message formats.

**99% Uptime (Single Availability Zone)**

  * **Architecture:** Deploy a Schema Registry with two replicas in a single AZ.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    subgraph "Availability Zone"
        subgraph "Schema Registry Deployment"
            A[Pod]
            B[Pod]
        end
    end
```



**99.9% Uptime (AZ Resilient)**

  * **Architecture:** Deploy a Schema Registry with three or more replicas across multiple AZs.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    subgraph "AZ 1"
        A[Pod]
    end
    subgraph "AZ 2"
        B[Pod]
    end
    subgraph "AZ 3"
        C[Pod]
    end
```



**99.99% Uptime (Highly Resilient)**

  * **Architecture:** Multi-AZ deployment with advanced health checks and auto-scaling to handle fluctuating load and component failure.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    subgraph "Multi-AZ Cluster"
        subgraph "Schema Registry Deployment"
            A[Pod]
            B[Pod]
            C[Pod]
        end
        CA[Cluster Autoscaler]
        CA -- "Manages" --> A
        CA -- "Manages" --> B
        CA -- "Manages" --> C
    end
```



**99.999% Uptime (Fault Tolerant)**

  * **Architecture:** A multi-region deployment of the registry, synchronized between regions to ensure consistency.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    subgraph "Cluster 1 (Region A)"
        A[Schema Registry]
    end
    subgraph "Cluster 2 (Region B)"
        B[Schema Registry]
    end
    A <-->|"Synchronization"| B
```



-----

## Layer 6: Presentation Layer

### Key Component: TLS/SSL Encryption

**What it represents:** This component secures data in transit, ensuring that communication between clients and services is encrypted. This is crucial for protecting sensitive information.

**Key Components & Services:**

  * **OpenShift Routes:** The primary way to expose applications securely to external traffic.
  * **cert-manager Operator:** Automates the management of TLS certificates within the cluster.

**High Availability Considerations:**
HA for TLS/SSL ensures that secure connections can always be established and that certificate management is automated and resilient.

**99% Uptime (Single Availability Zone)**

  * **Architecture:** Use the default Route with edge termination, where the TLS connection is terminated at the router.

  * **Diagram:**


<!-- end list -->

```mermaid
graph LR
    User[End User] --> Encrypted(Encrypted Traffic)
    Encrypted --> Router[OpenShift Router]
    Router -->|Terminates TLS| Unencrypted(Unencrypted Traffic)
    Unencrypted --> App[Application Pod]
```



**99.9% Uptime (AZ Resilient)**

  * **Architecture:** Use a custom TLS certificate managed by the cert-manager Operator for automated renewal and management.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    User[End User] --> Encrypted(Encrypted Traffic)
    CertManager[cert-manager Operator] -- "Manages" --> Cert[TLS Certificate]
    Encrypted --> Router[OpenShift Router]
    Router -- "Uses" --> Cert
    Router --> App[Application Pod]
```



**99.99% Uptime (Highly Resilient)**

  * **Architecture:** Use re-encrypt or passthrough Routes with end-to-end mTLS (mutual TLS), managed by the OpenShift Service Mesh.

  * **Diagram:**


<!-- end list -->

```mermaid
graph LR
    User[End User] --> Encrypted(Encrypted Traffic)
    Encrypted --> SMG[Service Mesh Ingress Gateway]
    SMG --> SMC[Service Mesh Sidecar]
    SMC --> App[Application Pod]
```



**99.999% Uptime (Fault Tolerant)**

  * **Architecture:** Certificates are managed consistently across multi-cluster deployments using policies within ACM.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    ACM[Red Hat ACM] -- "Manages" --> P[Certificate Policies]
    P --> C1[Cluster A]
    P --> C2[Cluster B]
```



-----

## Layer 5: Session Layer

### Key Component: Authentication Service

**What it represents:** This component is responsible for verifying the identity of clients. It is a critical security and access control mechanism for the entire system.

**Key Components & Services:**

  * **OpenShift OAuth Server, Identity Providers:** OpenShift's built-in components for user authentication.

**High Availability Considerations:**
HA for the authentication service ensures that users can always log in and that their identity can be verified.

**99% Uptime (Single Availability Zone)**

  * **Architecture:** The default integrated OAuth server is used with two replicas.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    subgraph "Availability Zone"
        subgraph "OpenShift Cluster"
            A[OAuth Pod]
            B[OAuth Pod]
        end
    end
```



**99.9% Uptime (AZ Resilient)**

  * **Architecture:** Multiple identity providers are configured for redundancy, providing alternative login methods if one fails.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    User[End User] --> OpenShift[OpenShift Authentication]
    OpenShift -->|Primary| IdP1[Identity Provider 1]
    OpenShift -->|Secondary| IdP2[Identity Provider 2]
```



**99.99% Uptime (Highly Resilient)**

  * **Architecture:** The system federates with an external, multi-AZ Identity Provider (IdP) cluster like Keycloak.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    subgraph "External Multi-AZ IdP"
        A[Keycloak Node]
        B[Keycloak Node]
    end
    OpenShift[OpenShift Cluster] --> A
    OpenShift --> B
```



**99.999% Uptime (Fault Tolerant)**

  * **Architecture:** The system federates with a geo-redundant, multi-region external identity provider for maximum resilience against regional failures.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    OpenShift[OpenShift Cluster] --> IdP1[Region 1 IdP]
    OpenShift --> IdP2[Region 2 IdP]
```



-----

## Layer 4: Transport Layer

### Key Component: Kubernetes Service

**What it represents:** A Kubernetes Service provides a single, stable IP address and DNS entry point for a set of pods. It acts as an internal load balancer, abstracting away the dynamic nature of pod IP addresses.

**Key Components & Services:**

  * **OpenShift Services (ClusterIP, NodePort, LoadBalancer):** The native Kubernetes object for providing stable network access to pods.

**High Availability Considerations:**
HA for Kubernetes Services ensures that traffic can always be routed to the correct pods, even as they are created, destroyed, or moved.

**99% Uptime (Single Availability Zone)**

  * **Architecture:** A standard ClusterIP Service provides a stable internal endpoint.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    Service[ClusterIP Service] --> Pod1[Pod]
    Service --> Pod2[Pod]
```



**99.9% Uptime (AZ Resilient)**

  * **Architecture:** The Service targets pods that are distributed across multiple AZs, ensuring availability even if one AZ is lost.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    Service[Service] --> PodA[Pod A]
    Service --> PodB[Pod B]
    subgraph "AZ 1"
        PodA
    end
    subgraph "AZ 2"
        PodB
    end
```



**99.99% Uptime (Highly Resilient)**

  * **Architecture:** The service is integrated with OpenShift Service Mesh for advanced traffic management features like retries and circuit breakers.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    Client[Client] --> Service[Kubernetes Service]
    Service --> SM[Service Mesh]
    SM --> App[Application Pods]
```



**99.999% Uptime (Fault Tolerant)**

  * **Architecture:** Use Submariner, managed by ACM, to create a single Service that spans multiple regional clusters.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    subgraph "Cluster 1"
        Service1[Service]
    end
    subgraph "Cluster 2"
        Service2[Service]
    end
    Submariner[Submariner]
    Service1 <-->|Connects| Submariner
    Service2 <-->|Connects| Submariner
```



-----

## Layer 4: Transport Layer

### Key Component: Headless Service

**What it represents:** A Headless Service provides unique DNS records for each individual pod, rather than a single stable IP. This is crucial for stateful applications where pods need to discover and communicate with their peers directly.

**Key Components & Services:**

  * **OpenShift Headless Services:** A specific type of Kubernetes Service that enables direct pod-to-pod communication.

**High Availability Considerations:**
HA for Headless Services ensures that peer discovery within a stateful cluster is always functional.

**99% Uptime (Single Availability Zone)**

  * **Architecture:** A standard Headless Service is used for a single-AZ stateful cluster.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    Service[Headless Service]
    Service --> DNS1[Pod 1 DNS]
    Service --> DNS2[Pod 2 DNS]
```



**99.9% Uptime (AZ Resilient)**

  * **Architecture:** The Headless Service resolves pods that are distributed across multiple AZs.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    Service[Headless Service]
    Service --> PodA[Pod A]
    Service --> PodB[Pod B]
    subgraph "AZ 1"
        PodA
    end
    subgraph "AZ 2"
        PodB
    end
```



**99.99% Uptime (Highly Resilient)**

  * **Architecture:** The same as the 99.9% level, as the core function of discovery within a single cluster remains consistent.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    Service[Headless Service]
    Service --> PodA[Pod A]
    Service --> PodB[Pod B]
    subgraph "AZ 1"
        PodA
    end
    subgraph "AZ 2"
        PodB
    end
```



**99.999% Uptime (Fault Tolerant)**

  * **Architecture:** Not applicable, as inter-cluster discovery is managed by other tools like Submariner.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    Cluster1[Cluster 1] <--> Submariner[Submariner]
    Cluster2[Cluster 2] <--> Submariner
```



-----

## Layer 4: Transport Layer

### Key Component: Health Probes

**What it represents:** Health probes are a mechanism to determine if a pod is ready to accept traffic and if it is still alive. They are essential for Kubernetes to manage the lifecycle of pods and handle failures.

**Key Components & Services:**

  * **OpenShift Pods (Liveness/Readiness Probes):** The native Kubernetes probes that ensure application readiness and health.

**High Availability Considerations:**
HA for health probes involves configuring them accurately to ensure that the system can quickly and reliably detect failures and route traffic away from unhealthy pods.

**99% Uptime (Single Availability Zone)**

  * **Architecture:** Basic liveness and readiness probes check for the existence of the application process.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    Pod[Pod] --> Readiness[Readiness Probe]
    Pod --> Liveness[Liveness Probe]
```



**99.9% Uptime (AZ Resilient)**

  * **Architecture:** Probes check dependent services (e.g., database connection) to be truly "ready".

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    Pod[Pod] --> Readiness[Readiness Probe]
    Readiness --> DB[Database]
```



**99.99% Uptime (Highly Resilient)**

  * **Architecture:** Probes include application-specific logic, and startup probes are used for applications that are slow to start.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    Pod[Pod] --> Startup[Startup Probe]
    Startup --> Liveness[Liveness Probe]
    Liveness --> AppLogic[Application-Specific Logic]
```



**99.999% Uptime (Fault Tolerant)**

  * **Architecture:** Probes are fine-tuned with aggressive timings to ensure the fastest possible failover detection.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    Pod[Pod] --> Probe[Fine-tuned Probe]
    Probe -- "Aggressive Timings" --> Failover[Failover]
```



-----

## Layer 3: Network Layer

### Key Component: CNI Plugin

**What it represents:** The Container Network Interface (CNI) plugin manages pod IP addressing and routing within the cluster, enabling pod-to-pod communication.

**Key Components & Services:**

  * **OpenShift SDN (OVN-Kubernetes):** The default CNI plugin for OpenShift, providing networking for pods and services.

**High Availability Considerations:**
HA for the CNI plugin relies on the underlying resilience of the routing mesh to ensure network connectivity.

**99% Uptime (Single Availability Zone)**

  * **Architecture:** The default OVN-Kubernetes installation provides basic network resilience.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    subgraph "Availability Zone"
        CNI[OVN-Kubernetes] --> Pod1[Pod 1]
        CNI --> Pod2[Pod 2]
    end
```



**99.9% Uptime (AZ Resilient)**

  * **Architecture:** OVN-Kubernetes runs on a multi-AZ cluster, with the CNI's routing mesh handling failures.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    subgraph "Multi-AZ Cluster"
        subgraph "AZ 1"
            P1[Pod 1]
        end
        subgraph "AZ 2"
            P2[Pod 2]
        end
        CNI[OVN-Kubernetes]
        CNI --> P1
        CNI --> P2
    end
```



**99.99% Uptime (Highly Resilient)**

  * **Architecture:** Same as the 99.9% level, as the CNI's resilience is a core part of the platform's design.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    subgraph "Multi-AZ Cluster"
        subgraph "AZ 1"
            P1[Pod 1]
        end
        subgraph "AZ 2"
            P2[Pod 2]
        end
        CNI[OVN-Kubernetes]
        CNI --> P1
        CNI --> P2
    end
```



**99.999% Uptime (Fault Tolerant)**

  * **Architecture:** Submariner is used to connect the networks of multiple regional clusters, providing inter-cluster networking.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    C1[Cluster 1] --> Submariner[Submariner]
    C2[Cluster 2] --> Submariner
```



-----

## Layer 3: Network Layer

### Key Component: Ingress Controller

**What it represents:** The Ingress Controller manages external access to services, routing incoming HTTP/HTTPS traffic to the correct application pods.

**Key Components & Services:**

  * **OpenShift Ingress Controller (HAProxy-based):** The default component for routing external traffic into the cluster.

**High Availability Considerations:**
HA for the Ingress Controller is critical for ensuring that external traffic can always reach the application.

**99% Uptime (Single Availability Zone)**

  * **Architecture:** The default deployment includes two replicas of the Ingress Controller.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    IC1[Ingress Controller Pod]
    IC2[Ingress Controller Pod]
```



**99.9% Uptime (AZ Resilient)**

  * **Architecture:** The Ingress Controller pods are distributed across multiple AZs using anti-affinity rules to prevent a single-AZ failure from taking them all down.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    subgraph "AZ 1"
        IC1[Ingress Controller]
    end
    subgraph "AZ 2"
        IC2[Ingress Controller]
    end
    subgraph "AZ 3"
        IC3[Ingress Controller]
    end
```



**99.99% Uptime (Highly Resilient)**

  * **Architecture:** The number of Ingress Controller replicas is increased, and HAProxy settings are fine-tuned for faster failover.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    IC1[Ingress Controller]
    IC2[Ingress Controller]
    IC3[Ingress Controller]
    IC4[Ingress Controller]
```



**99.999% Uptime (Fault Tolerant)**

  * **Architecture:** A Global Load Balancer is used to direct traffic to the healthy Ingress Controller in the correct region.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    GLB[Global Load Balancer] --> RegionA[Region A]
    GLB --> RegionB[Region B]
    RegionA --> IC1[Ingress Controller]
    RegionB --> IC2[Ingress Controller]
```



-----

## Layer 3: Network Layer

### Key Component: Global DNS / Load Balancer

**What it represents:** This component routes traffic to the correct cluster, especially in a multi-cluster or multi-region setup. It is a key element for achieving disaster recovery.

**Key Components & Services:**

  * **OpenShift Multi-cluster Management (ACM):** Manages applications and policies across multiple clusters.

**High Availability Considerations:**
HA at this layer is about ensuring that if one cluster or region fails, traffic can be seamlessly redirected to a healthy one.

**99% Uptime (Single Availability Zone)**

  * **Architecture:** Not applicable, as this level focuses on a single cluster.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    OCP[OpenShift Cluster]
```



**99.9% Uptime (AZ Resilient)**

  * **Architecture:** Not applicable, as this level focuses on a single cluster.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    subgraph "AZ 1"
        OCP1[OCP]
    end
    subgraph "AZ 2"
        OCP2[OCP]
    end
    subgraph "AZ 3"
        OCP3[OCP]
    end
```



**99.99% Uptime (Highly Resilient)**

  * **Architecture:** Not applicable, as this level focuses on a single cluster.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    subgraph "Highly Resilient Cluster"
        OCP[OpenShift Cluster]
    end
```



**99.999% Uptime (Fault Tolerant)**

  * **Architecture:** ACM is used to manage application placement, and an external global DNS is used for DNS-based failover between clusters.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    ACM[Red Hat ACM] -->|Manages| C1[Cluster 1]
    ACM -->|Manages| C2[Cluster 2]
    DNS[Global DNS] -- "Failover" --> C1
    DNS -- "Failover" --> C2
```



-----

## Layer 2 & 1: Data Link & Physical Layers

### Key Component: Worker Nodes

**What it represents:** Worker Nodes provide the compute, memory, and networking resources for your application pods. They are the foundation of the OpenShift cluster.

**Key Components & Services:**

  * **OpenShift Worker Nodes, Machine API:** The components that provide the computational resources.

**High Availability Considerations:**
HA for worker nodes ensures that the cluster has enough resources to function, even if some nodes fail.

**99% Uptime (Single Availability Zone)**

  * **Architecture:** Multiple worker nodes are deployed within a single AZ.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    subgraph "Availability Zone"
        WN1[Worker Node]
        WN2[Worker Node]
    end
```



**99.9% Uptime (AZ Resilient)**

  * **Architecture:** MachineSets are used to deploy worker nodes across three AZs, providing AZ-level resilience.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    subgraph "AZ 1"
        WN1[Worker Node]
    end
    subgraph "AZ 2"
        WN2[Worker Node]
    end
    subgraph "AZ 3"
        WN3[Worker Node]
    end
```



**99.99% Uptime (Highly Resilient)**

  * **Architecture:** A multi-AZ setup is configured with Cluster Autoscaler to dynamically handle node failures and increased load.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    subgraph "Multi-AZ Cluster"
        subgraph "AZ 1"
            WN1[Worker Node]
        end
        CA[Cluster Autoscaler] --> WN1
    end
```



**99.999% Uptime (Fault Tolerant)**

  * **Architecture:** Multiple independent, multi-AZ clusters are deployed in different geographic regions for maximum resilience.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    subgraph "Region A"
        C1[Multi-AZ Cluster]
    end
    subgraph "Region B"
        C2[Multi-AZ Cluster]
    end
```



-----

## Layer 2 & 1: Data Link & Physical Layers

### Key Component: Persistent Storage

**What it represents:** Persistent storage provides the underlying disk for stateful data, ensuring that data persists beyond the lifecycle of a pod.

**Key Components & Services:**

  * **OpenShift Data Foundation (ODF), PVs/PVCs:** OpenShift's components for providing persistent storage.

**High Availability Considerations:**
HA for persistent storage is crucial for stateful applications, as it ensures data is not lost during a failure and is always accessible.

**99% Uptime (Single Availability Zone)**

  * **Architecture:** ODF is deployed in a compact, single-AZ mode.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    subgraph "Availability Zone"
        ODF[ODF Cluster]
    end
```



**99.9% Uptime (AZ Resilient)**

  * **Architecture:** ODF is deployed across three AZs, providing synchronous replication within the region.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    subgraph "AZ 1"
        ODF1[ODF Node]
    end
    subgraph "AZ 2"
        ODF2[ODF Node]
    end
    subgraph "AZ 3"
        ODF3[ODF Node]
    end
    ODF1 <-->|"Synchronous Replication"| ODF2
    ODF2 <-->|"Synchronous Replication"| ODF3
    ODF1 <-->|"Synchronous Replication"| ODF3
```



**99.99% Uptime (Highly Resilient)**

  * **Architecture:** A multi-AZ ODF with performance tuning and robust backup policies is used, often with OpenShift API for Data Protection (OADP).

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    ODF[Multi-AZ ODF] --> Backup[Backup & Restore]
    Backup --> OADP[OpenShift API for Data Protection]
```



**99.999% Uptime (Fault Tolerant)**

  * **Architecture:** ODF's regional Disaster Recovery (Metro-DR) capability is used for asynchronous replication to a DR cluster in another region.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    Source[Source Cluster] -->|"Asynchronous Replication"| DR[DR Cluster]
    ODF_S[ODF Source] -->|"Metro-DR"| ODF_DR[ODF DR]
```



-----

## Layer 2 & 1: Data Link & Physical Layers

### Key Component: Physical Network

**What it represents:** The physical network is the foundational infrastructure that connects all the nodes and storage systems.

**Key Components & Services:**

  * **N/A (Infrastructure):** This is a component of the underlying infrastructure, not a part of OpenShift itself.

**High Availability Considerations:**
HA for the physical network is about having redundant hardware and diverse paths to prevent a single point of failure.

**99% Uptime (Single Availability Zone)**

  * **Architecture:** Redundant Top-of-Rack (ToR) switches are used to connect nodes.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    SW1[ToR Switch 1] -- "Redundant Links" --> SW2[ToR Switch 2]
    SW1 --> WN[Worker Nodes]
    SW2 --> WN
```



**99.9% Uptime (AZ Resilient)**

  * **Architecture:** A datacenter with multiple independent network paths between AZs is utilized.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    subgraph "Datacenter"
        AZ1[AZ 1] -- "Independent Network Paths" --> AZ2[AZ 2]
    end
```



**99.99% Uptime (Highly Resilient)**

  * **Architecture:** Bonded network interfaces on worker nodes are used for link redundancy.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    WN[Worker Node] -->|Bonded Interface| SW1[Switch 1]
    WN -->|Bonded Interface| SW2[Switch 2]
```



**99.999% Uptime (Fault Tolerant)**

  * **Architecture:** Diverse network paths connect different geographic regions to prevent a single network failure from isolating a region.

  * **Diagram:**


<!-- end list -->

```mermaid
graph TD
    RegionA[Region A] -- "Diverse Paths" --> RegionB[Region B]
```



```
```
