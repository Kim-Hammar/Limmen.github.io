---
title: Network Calculus Model of a Service Mesh
updated: 2027-01-14 10:00
---

*Network calculus* is a mathematical framework for analyzing the performance of communication networks [1,2,3]. In classical queueing models, arrivals and service times are random. As a consequence, queueing-theoretic analysis yields mean values or distributions of performance metrics (e.g., response time and throughput). In network calculus, arrivals and service are instead described by deterministic bounds, which means that the analysis yields worst-case bounds on performance metrics.

The main concepts of network calculus are *flows*, *arrival curves*, and *service curves*. A flow (e.g., a stream of requests) is described by a cumulative function $$A(t)$$, which is the amount of work that has arrived in the time interval $$[0,t]$$. The flow has the arrival curve $$\alpha$$ if $$A(t)-A(s) \leq \alpha(t-s)$$ for all $$s \leq t$$, i.e., if the amount of work that arrives in any time interval of length $$t$$ is at most $$\alpha(t)$$. A common arrival curve is the *token bucket* $$\alpha(t)=\sigma+\rho t$$, which limits the long-term rate of the flow to $$\rho$$ and allows bursts of size $$\sigma$$. Similarly, a server has the (strict) service curve $$\beta$$ if it completes at least $$\beta(t)$$ work in any time interval of length $$t$$ during which it is busy. For example, a server that completes work at the constant rate $$C$$ has the service curve $$\beta(t)=Ct$$. Given the arrival curve of a flow and the service curve of a server, bounds on the backlog and the delay at the server can be derived from the distance between the two curves using min-plus algebra.

In this blog post I describe how the service mesh that we studied in [4] can be modeled with network calculus. This complements the previous posts, where the same system is modeled as a [layered queueing network](/layered-queueing-network-of-a-service-mesh) and as a [queueing Petri net](/petri-net-model-of-a-service-mesh).

## The service mesh

The system in [4] is a web application with a service mesh backend, which is implemented with Kubernetes and Istio. It provides two services to clients: an information service $$S_1$$ and a compute service $$S_2$$. A service request first arrives at a front node, which runs the web application and routes the request to the service mesh. The mesh consists of four nodes, each of which is a Kubernetes pod. Nodes 1 and 3 run the microservices $$M_1$$ (a web service) and $$M_2$$ (a CPU-intensive compute service). Nodes 2 and 4 run the microservice $$M_3$$ (a database). Service $$S_1$$ invokes $$M_1$$, which in turn invokes $$M_3$$, and service $$S_2$$ invokes $$M_2$$. Hence, a request for $$S_1$$ is processed either by nodes $$1 \rightarrow 2$$ or by nodes $$3 \rightarrow 4$$, and a request for $$S_2$$ is processed either by node 1 or by node 3.

The system is described by the following variables:

- the load $$L_i$$ of service $$S_i$$ (requests per second);
- the probability $$B_i$$ that a request for service $$S_i$$ is blocked at the front node;
- the probability $$P_i$$ that a request for service $$S_i$$ is routed to node 1 (otherwise it is routed to node 3); and
- the CPU allocation $$C_j$$ of node $$j$$, which can be scaled for nodes 1 and 3.

The performance metric of interest is the response time $$R_i$$ of service $$S_i$$.

## The network calculus model

Modeling a system with network calculus involves the following steps:

1. Identify the flows of the system and define an arrival curve for each flow.
2. Define a service curve or a maximum delay for each node that the flows pass through.
3. Compute how the arrival curve of each flow changes as the flow passes through the nodes. Network calculus provides rules for this computation, which are based on min-plus algebra.
4. Bound the delay at each node by applying the bounds of network calculus, which are functions of the arrival curve and the service curve of the node. Adding the bounds of the nodes that a request passes through gives a bound on the response time.

The first three steps define the model and are described in this section. The last step yields bounds on the response times and is described in the next section.

Figure 1 shows a network calculus model of the service mesh. The model consists of four flows of requests, which pass through the front node and the nodes of the mesh. Each flow is described by an arrival curve. The front node and the database nodes are described by the maximum delay that they add to a request, and nodes 1 and 3 are described by service curves. The different parts of the model are described below.

![Fig. 1](/assets/blog/2027/nc/service_mesh_nc.png "Network calculus model of the service mesh in [4]."){: .center}

*Fig. 1: Network calculus model of the service mesh in [4].*

**Flows.** Flow $$(i,j)$$ is the stream of requests for service $$S_i$$ that are routed to node $$j \in \{1,3\}$$. When it arrives at the front node, the flow has the token-bucket arrival curve $$\sigma_{ij}+\rho_{ij}t$$. The burst $$\sigma_{ij}$$ is the maximum number of requests of the flow that can arrive at the same time. The rate $$\rho_{ij}$$ is determined by the load $$L_i$$, the blocking probability $$B_i$$, and the routing probability $$P_i$$ of the service, i.e.,

$$
\rho_{i1} = (1-B_i)P_iL_i, \quad \rho_{i3} = (1-B_i)(1-P_i)L_i.
$$

**Front node.** The front node delays a request for service $$S_i$$ by at most $$D_{F,i}$$ seconds. In general, if a flow with arrival curve $$\alpha(t)$$ passes through a node that delays it by at most $$D$$ seconds, then the flow leaves the node with the arrival curve $$\alpha(t+D)$$. The reason is that the requests that leave the node during a time interval of length $$t$$ have arrived during a time interval of length at most $$t+D$$. Hence, flow $$(i,j)$$ leaves the front node with the arrival curve $$\sigma_{ij}+\rho_{ij}(t+D_{F,i})$$. In other words, the front node does not change the rate of the flow, but it increases the burst from $$\sigma_{ij}$$ to $$\sigma_{ij}+\rho_{ij}D_{F,i}$$.

**Nodes 1 and 3.** Node $$j \in \{1,3\}$$ is a server that processes the two flows $$(1,j)$$ and $$(2,j)$$. The work of the server is measured in core-seconds, and a request for service $$S_i$$ requires at most $$D_{M_i}$$ core-seconds. Multiplying the arrival curves of the two flows with these demands and adding them gives the arrival curve of the work at the node, which is $$\alpha_j(t)=b_j+r_jt$$, where

$$
r_j = \sum_{i=1}^{2}\rho_{ij}D_{M_i}, \quad b_j = \sum_{i=1}^{2}(\sigma_{ij}+\rho_{ij}D_{F,i})D_{M_i}.
$$

Here $$r_j$$ is the rate at which work arrives at the node (core-seconds per second) and $$b_j$$ is the burst (core-seconds). The node has the service curve $$\beta_j(t)=C_jt$$, i.e., the CPU allocation $$C_j$$ is the rate at which the node completes work.

**Nodes 2 and 4.** A request for service $$S_1$$ that is processed by node $$j \in \{1,3\}$$ makes at most $$N_{\mathrm{db}}$$ calls to the database on node $$j+1$$. Each call delays the request by at most $$D_{M_3}$$ seconds.

## Response time bounds

Bounds on the response times $$R_1$$ and $$R_2$$ can be derived from the model in two steps. The first step is to bound the delay at nodes 1 and 3, which are the only nodes in the model where requests queue. The second step is to add the delays of the nodes that a request passes through.

**General bound.** Consider a flow with arrival curve $$\alpha$$ that is processed by a server with service curve $$\beta$$. A *busy period* is a period during which the server always has work. During a busy period of length $$t$$, at most $$\alpha(t)$$ work arrives and at least $$\beta(t)$$ work is completed. Hence, a busy period cannot be longer than

$$
\tau^{*} = \inf\big\{t > 0 : \alpha(t) \leq \beta(t)\big\},
$$

which is the first time at which the two curves intersect. Since a request is completed no later than the end of the busy period in which it arrives, $$\tau^{*}$$ is also a bound on the delay of a request at the server.

**Bound at nodes 1 and 3.** Applying the general bound to node $$j \in \{1,3\}$$, which has the arrival curve $$\alpha_j(t)=b_j+r_jt$$ and the service curve $$\beta_j(t)=C_jt$$ (see Fig. 2), we obtain that a request is delayed at the node by at most

$$
\tau_j^{*} = \frac{b_j}{C_j-r_j}
$$

seconds. Recall that $$b_j$$ and $$r_j$$ are the burst and the rate of the work that arrives at the node and that $$C_j$$ is the CPU allocation. The bound requires that $$r_j < C_j$$, i.e., that the node is not overloaded.

![Fig. 2](/assets/blog/2027/nc/service_mesh_nc_bounds.png "Arrival curve and service curve of node j."){: .center}

*Fig. 2: Arrival curve $$\alpha_j$$ and service curve $$\beta_j$$ of node $$j \in \{1,3\}$$. The curves intersect at time $$\tau_j^{*}$$, which bounds the delay of a request at the node.*

**End-to-end bounds.** A request for service $$S_i$$ is delayed by at most $$D_{F,i}$$ seconds at the front node and by at most $$\tau_j^{*}$$ seconds at the node $$j \in \{1,3\}$$ that it is routed to. A request for service $$S_1$$ is additionally delayed by at most $$N_{\mathrm{db}}$$ database calls, each of which takes at most $$D_{M_3}$$ seconds. Adding these delays gives

$$
\begin{aligned}
R_1 &\leq D_{F,1} + \max_{j \in \{1,3\}}\tau_j^{*} + N_{\mathrm{db}}D_{M_3},\\
R_2 &\leq D_{F,2} + \max_{j \in \{1,3\}}\tau_j^{*}.
\end{aligned}
$$

Note that these bounds hold for the response time of every request, whereas the models in the previous posts describe the mean response time.

**Remark (relation to system theory).** Network calculus is often described as a system theory for queueing systems [3]. In classical system theory, the output of a linear system is the convolution of its input and its impulse response. A similar relation holds in network calculus if addition is replaced by minimum and multiplication is replaced by addition, which is known as min-plus algebra. Specifically, the departures $$A^{*}$$ of a server with service curve $$\beta$$ satisfy $$A^{*} \geq A \otimes \beta$$, where $$A$$ is the arrival function and

$$
(A \otimes \beta)(t) = \inf_{0 \leq s \leq t}\big\{A(t-s)+\beta(s)\big\}
$$

is the min-plus convolution. Hence, the service curve plays the role of the impulse response. A key result that follows from this relation concerns the composition of servers. If a flow passes through two servers with the service curves $$\beta_1$$ and $$\beta_2$$, then the two servers can be analyzed as a single server with the service curve $$\beta_1 \otimes \beta_2$$, which generally gives a smaller delay bound than adding the bounds of the two servers. This result is not needed for the model in this post. The reason is that a request passes through only one node that is described by a service curve, namely node 1 or node 3. The other nodes add a bounded delay, in which case the composition reduces to adding the delays.

## References

[1] R. L. Cruz, "A Calculus for Network Delay, Part I: Network Elements in Isolation," IEEE Transactions on Information Theory, vol. 37, no. 1, pp. 114–131, 1991.

[2] R. L. Cruz, "A Calculus for Network Delay, Part II: Network Analysis," IEEE Transactions on Information Theory, vol. 37, no. 1, pp. 132–141, 1991.

[3] J.-Y. Le Boudec and P. Thiran, "Network Calculus: A Theory of Deterministic Queuing Systems for the Internet," Springer, 2001.

[4] K. Hammar and R. Stadler, "[Online Identification of IT Systems through Active Causal Learning](https://ieeexplore.ieee.org/document/11703783)," IEEE Transactions on Network and Service Management, 2026.
