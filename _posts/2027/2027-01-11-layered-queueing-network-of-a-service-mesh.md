---
title: Layered Queueing Network of a Service Mesh
updated: 2027-01-11 10:00
---

A *queueing network* models a system as a set of service stations, each of which consists of a queue and one or more servers. Classical queueing networks rely on restrictive assumptions about how jobs (e.g., service requests) are served, e.g., that a job occupies a single station at a time [1]. While these assumptions enable analytical solutions, they mean that classical queueing networks cannot capture important aspects of modern distributed systems, such as *simultaneous resource possession* (e.g., a thread that is held while it waits for a reply from a database) [2], limits on software resources (e.g., thread pools and locks), and parallel execution with synchronization. *Extended queueing networks* address these limitations by adding modeling elements to the classical queueing network [3]. For example, an extended queueing network can model passive resources (e.g., thread pools), which a job holds while it visits other stations, as well as jobs that are split into parallel jobs and later joined.

A *layered queueing network* (LQN) is a specific type of extended queueing network, which is designed for modeling distributed software systems [4,5,6]. In a classical queueing network, a server only serves requests. In an LQN, a server can also act as a client of other servers while it serves a request. This leads to a layered structure, where requests propagate downwards through the layers and replies propagate upwards. The main elements of an LQN are *tasks*, *entries*, *activities*, and *processors*. A task represents a software server, e.g., a process with a pool of threads. It has a queue and a multiplicity, which is the number of requests that it can serve concurrently. Each task offers one or more entries, which correspond to the different services that it provides. The work performed by an entry is described by activities, each of which has a service demand, i.e., a mean processing time. Each task runs on a processor, which represents the hardware resource (CPU) that the task needs to execute. Entries interact through calls. When a call is synchronous, the caller is blocked until it receives a reply. As a consequence, a request can hold resources in several layers at the same time. 

In this blog post I describe how the service mesh that we studied in [7] can be modeled as an LQN and how the model can be solved.

## The service mesh

The system in [7] is a web application with a service mesh backend, which is implemented with Kubernetes and Istio. It provides two services to clients: an information service $$S_1$$ and a compute service $$S_2$$. A service request first arrives at a front node, which runs the web application and routes the request to the service mesh. The mesh consists of four nodes, each of which is a Kubernetes pod. Nodes 1 and 3 run the microservices $$M_1$$ (a web service) and $$M_2$$ (a CPU-intensive compute service). Nodes 2 and 4 run the microservice $$M_3$$ (a database). Service $$S_1$$ invokes $$M_1$$, which in turn invokes $$M_3$$, and service $$S_2$$ invokes $$M_2$$. Hence, a request for $$S_1$$ is processed either by nodes $$1 \rightarrow 2$$ or by nodes $$3 \rightarrow 4$$, and a request for $$S_2$$ is processed either by node 1 or by node 3.

The system is described by the following variables:

- the load $$L_i$$ of service $$S_i$$ (requests per second);
- the probability $$B_i$$ that a request for service $$S_i$$ is blocked at the front node;
- the probability $$P_i$$ that a request for service $$S_i$$ is routed to node 1 (otherwise it is routed to node 3); and
- the CPU allocation $$C_j$$ of node $$j$$, which can be scaled for nodes 1 and 3.

The performance metric of interest is the response time $$R_i$$ of service $$S_i$$.

## The LQN model

Figure 1 shows an LQN model of the service mesh. In the figure, $$\{m\}$$ denotes the multiplicity of a task or a processor, $$\langle r \rangle$$ denotes the number of replicas of a task, $$[D]$$ denotes the service demand of an activity, and $$(y)$$ denotes the mean number of calls that an activity makes per invocation. The model has four layers, which are described below.

![Fig. 1](/assets/blog/2027/lqn/service_mesh_lqn.png "Layered queueing network (LQN) model of the service mesh in [7]."){: .center}

*Fig. 1: Layered queueing network (LQN) model of the service mesh in [7].*

**Layer 1 (clients).** Each service $$S_i$$ has a client task with a single entry $$c_i$$, at which requests arrive with rate $$\lambda = L_i$$. The client tasks and their hosts have infinite multiplicity. Hence, they cause no queueing and act as pure sources of requests. Each request makes on average $$1-B_i$$ calls to entry $$S_i$$ of the web application. This models blocking. Specifically, a fraction $$B_i$$ of the requests never enters the system, which means that the carried load of service $$S_i$$ is $$(1-B_i)L_i$$.

**Layer 2 (front node).** The web application is a task with $$m_F$$ threads and $$r_F$$ replicas, which runs on a processor with $$c_F$$ cores. It has one entry per service. Entry $$S_i$$ executes the activity $$\mathrm{route}_i$$, which has service demand $$D_{F,i}$$ and makes on average $$P_i$$ calls to entry $$S_i$$ of pod 1 and $$1-P_i$$ calls to entry $$S_i$$ of pod 3. Hence, the routing probabilities enter the model as mean numbers of calls.

**Layer 3 (nodes 1 and 3).** Pod $$j \in \{1,3\}$$ is a task with $$m_j$$ threads and $$r_j$$ replicas. It has two entries. Entry $$S_1$$ executes the activity $$M_1$$, which makes on average $$N_{\mathrm{db}}$$ calls to the database in the layer below. Entry $$S_2$$ executes the activity $$M_2$$, which makes no further calls. The CPU allocation $$C_j$$ is modeled as a speedup: the processor of pod $$j$$ has a single server and the service demands of the two activities are $$D_{M_1}/C_j$$ and $$D_{M_2}/C_j$$, respectively. Since both entries belong to the same task, the two services compete for the same threads and the same processor. As a consequence, the response time of one service depends on the load of the other service, which is consistent with the causal graph in [7].

**Layer 4 (nodes 2 and 4).** Pod $$j \in \{2,4\}$$ is a task with $$m_j$$ threads and $$r_j$$ replicas, which runs on a processor with $$c_j$$ cores. It has a single entry $$S_1$$, which executes the database activity $$M_3$$ with service demand $$D_{M_3}$$.

**Calls and replication.** All calls in the model are synchronous. This means that a thread of the web application is held while a request is processed in layer 3. Similarly, a thread of pod 1 or pod 3 is held during each database call. Each call is annotated with a fan-out $$O$$ and a fan-in $$I$$, which describe how the replicas of the caller are connected to the replicas of the callee. Each replica of the caller calls $$O$$ replicas of the callee and each replica of the callee is called by $$I$$ replicas of the caller. In Fig. 1, these values are set so that every replica of a task is connected to every replica of the tasks that it calls.

## Solving the model

Solving the model means computing the mean response time of entry $$S_i$$ of the web application, which corresponds to the response time $$R_i$$ of service $$S_i$$. This cannot be done by treating the LQN as a classical queueing network. The reason is that a request holds a thread in every layer that it has passed through, which violates the assumptions behind the analytical solutions of classical queueing networks [1]. The standard approach is instead to decompose the LQN into a set of classical queueing networks, one for each layer of servers, and to solve these networks iteratively [4,5,6]. To simplify the presentation, I assume below that each task has a single replica. The general case is handled in the same way, since the replicas of a task are statistically identical.

**From the LQN to queueing networks.** The decomposition is based on the observation that each task has two roles. It is a server for the tasks in the layer above, and it is a customer of its processor and of the tasks in the layer below. Following this observation, the LQN in Fig. 1 can be mapped to the four queueing networks in Fig. 2.

![Fig. 2](/assets/blog/2027/lqn/service_mesh_qns.png "The queueing networks that are obtained by decomposing the LQN in Fig. 1."){: .center}

*Fig. 2: The queueing networks that are obtained by decomposing the LQN in Fig. 1.*

- Network $$\mathcal{Q}_1$$ is an open network with a single station, which represents the web application and its $$m_F$$ threads. The customers are the service requests, which arrive with rate $$\lambda_{F,i}=(1-B_i)L_i$$ for service $$S_i$$.
- Network $$\mathcal{Q}_2$$ is a closed network, where the customers are the $$m_F$$ threads of the web application. A thread alternates between being idle and serving a request. When it serves a request for service $$S_i$$, it executes on the processor of the front node and calls pod 1 with probability $$P_i$$ and pod 3 with probability $$1-P_i$$.
- Network $$\mathcal{Q}_3$$ consists of two closed networks, where the customers are the $$m_1$$ threads of pod 1 and the $$m_3$$ threads of pod 3, respectively. When a thread of pod $$j \in \{1,3\}$$ serves a request, it executes on the processor of node $$j$$. If the request is for service $$S_1$$, the thread also makes on average $$N_{\mathrm{db}}$$ calls to pod $$j+1$$.
- Network $$\mathcal{Q}_4$$ consists of two closed networks, where the customers are the threads of pods 2 and 4, which execute on the processors of nodes 2 and 4, respectively.

Hence, each task appears in two networks. For example, pod 1 is a station with $$m_1$$ servers in $$\mathcal{Q}_2$$ and a population of $$m_1$$ customers in $$\mathcal{Q}_3$$. The fact that the networks $$\mathcal{Q}_2$$, $$\mathcal{Q}_3$$, and $$\mathcal{Q}_4$$ are closed captures the limits of the thread pools. For example, since $$\mathcal{Q}_2$$ has $$m_F$$ customers, at most $$m_F$$ requests can be queued or in service at pods 1 and 3 at any time.

**Solving the queueing networks.** The four networks cannot be solved independently, since the parameters of each network depend on the solutions of the others. In particular, the service time of a task station (denoted by $$T$$ in Fig. 2) is the mean time that a thread of the task is held by a request, which includes the time that the thread waits for replies from the layer below. For example, the service time of pod 1 in $$\mathcal{Q}_2$$ includes the delays at node 1 and pod 2, which are given by the solution of $$\mathcal{Q}_3$$. This is how the decomposition accounts for simultaneous resource possession. Similarly, the mean time that a thread is idle between two requests (denoted by $$Z$$ in Fig. 2) depends on how long the thread is held by each request. The model is therefore solved iteratively. Starting from an initial guess of the service times (e.g., the service times without queueing), each network is solved with *mean value analysis* (MVA) [8], which is an efficient algorithm for computing the mean queue lengths and the mean delays in a queueing network. The solutions are then used to update the service times and the idle times, after which the networks are solved again. This procedure is repeated until the values converge, at which point the response time $$R_i$$ of service $$S_i$$ is given by the mean response time of the web application in $$\mathcal{Q}_1$$.

## References

[1] F. Baskett, K. M. Chandy, R. R. Muntz, and F. G. Palacios, "Open, Closed, and Mixed Networks of Queues with Different Classes of Customers," Journal of the ACM, vol. 22, no. 2, pp. 248–260, 1975.

[2] P. A. Jacobson and E. D. Lazowska, "Analyzing Queueing Networks with Simultaneous Resource Possession," Communications of the ACM, vol. 25, no. 2, pp. 142–151, 1982.

[3] C. H. Sauer and E. A. MacNair, "Simulation of Computer Communication Systems," Prentice-Hall, 1983.

[4] G. Franks, T. Al-Omari, M. Woodside, O. Das, and S. Derisavi, "Enhanced Modeling and Solution of Layered Queueing Networks," IEEE Transactions on Software Engineering, vol. 35, no. 2, pp. 148–161, 2009.

[5] J. A. Rolia and K. C. Sevcik, "The Method of Layers," IEEE Transactions on Software Engineering, vol. 21, no. 8, pp. 689–700, 1995.

[6] C. M. Woodside, J. E. Neilson, D. C. Petriu, and S. Majumdar, "The Stochastic Rendezvous Network Model for Performance of Synchronous Client-Server-like Distributed Software," IEEE Transactions on Computers, vol. 44, no. 1, pp. 20–34, 1995.

[7] K. Hammar and R. Stadler, "[Online Identification of IT Systems through Active Causal Learning](https://ieeexplore.ieee.org/document/11703783)," IEEE Transactions on Network and Service Management, 2026.

[8] M. Reiser and S. S. Lavenberg, "Mean-Value Analysis of Closed Multichain Queuing Networks," Journal of the ACM, vol. 27, no. 2, pp. 313–322, 1980.
