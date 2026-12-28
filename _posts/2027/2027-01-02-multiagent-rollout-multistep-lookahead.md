---
title: Multiagent rollout with multi-step lookahead
updated: 2027-01-02 10:00
---

Rollout is a general methodology for improving a given control policy through online lookahead optimization and simulation. The method was originally developed by Bertsekas and has been applied to broad range of practical problems, such as the problem of adapting control policies in networked systems [6].


When the control signal is multi-dimensional (i.e., it consists of several components), the lookahead optimization in rollout quickly becomes intractable, since the number of joint controls grows exponentially with the number of components. *Multiagent rollout*, which was introduced by Bertsekas [1,2], overcomes this problem by optimizing the control components one at a time. Conceptually, we can think of each control component as being optimized by a separate *agent*. This decomposition reduces the computational complexity of the lookahead optimization from exponential to linear in the number of components, while preserving the cost improvement property of rollout.

Since the goal of multiagent rollout is to reduce the computational complexity, it is generally used with one-step lookahead, which is also the case considered by Bertsekas [1,2]. From a theoretical point of view, however, a natural question is what happens when the lookahead horizon is extended to multiple steps. In particular, does the performance guarantee improve with the lookahead horizon, as it does for standard rollout? This post describes an analysis of this question, which is based on joint work with Yuchao Li [3]. In short, the answer is yes, but only under an additional condition, which can be enforced at the expense of additional computation.

## Rollout

We use the notation of [3]. Consider an infinite-horizon discounted problem with state $$b \in B$$ and control $$u \in U$$, where $$U$$ is a finite set. (In [3], $$b$$ is the belief state of a POMDP, but the analysis below only uses general properties of discounted problems.) The Bellman operators $$T$$ and $$T_{\mu}$$, where $$\mu$$ is a policy, are defined as

$$
\begin{aligned}
(TJ)(b) &= \min_{u \in U}\left[\hat{g}(b,u) + \alpha \sum_{z \in Z}\hat{p}(z \mid b,u)J\big(F(b,u,z)\big)\right], \\
(T_{\mu}J)(b) &= \hat{g}\big(b,\mu(b)\big) + \alpha \sum_{z \in Z}\hat{p}\big(z \mid b,\mu(b)\big)J\Big(F\big(b,\mu(b),z\big)\Big),
\end{aligned}
$$

where $$J$$ is a bounded function on $$B$$, $$\hat{g}$$ is the (bounded) stage cost, $$\alpha \in (0,1)$$ is the discount factor, $$z$$ is the observation, and $$F(b,u,z)$$ is the next state. Both operators are monotone, i.e., $$J \leq J'$$ implies that $$TJ \leq TJ'$$ and $$T_{\mu}J \leq T_{\mu}J'$$. They also have the constant shift property, i.e., $$T_{\mu}^{\ell}(J+ce)=T_{\mu}^{\ell}J+\alpha^{\ell}ce$$ for any constant $$c$$, and similarly for $$T$$. Here $$e$$ denotes the unit function $$e(b)\equiv 1$$, and inequalities between functions are meant to be pointwise. The cost function $$J_{\mu}$$ of a policy $$\mu$$ satisfies $$J_{\mu}=T_{\mu}J_{\mu}$$.

The starting point of rollout is a *base policy* $$\mu$$ and an approximation $$\tilde{J}_{\mu}$$ of its cost function, which is typically obtained through simulation. The *rollout policy* $$\tilde{\mu}$$ with lookahead horizon $$\ell \geq 1$$ is defined as

$$
\tilde{\mu}(b) \in \arg\min_{u \in U}\left[\hat{g}(b,u) + \alpha \sum_{z \in Z}\hat{p}(z \mid b,u)(T^{\ell-1}\tilde{J}_{\mu})\big(F(b,u,z)\big)\right].
$$

In other words, the rollout policy selects the first control of a sequence that minimizes the cost of the first $$\ell$$ stages plus the terminal cost $$\tilde{J}_{\mu}$$. The fundamental property of rollout is *cost improvement*: the rollout policy performs at least as well as the base policy, up to an error that depends on the quality of the approximation $$\tilde{J}_{\mu}$$. Specifically, we have [3, Prop. 1]

$$
J_{\tilde{\mu}} \leq J_{\mu} + \alpha^{\ell}\epsilon e,
$$

where

$$
\epsilon = \inf_{c \in \mathbb{R}} \lVert \tilde{J}_{\mu} + ce - J_{\mu} \rVert \quad \text{subject to} \quad T(\tilde{J}_{\mu}+ce) \leq \tilde{J}_{\mu}+ce,
$$

and $$\lVert \cdot \rVert$$ is the maximum norm. Hence, the error decays exponentially with the lookahead horizon $$\ell$$. Moreover, if the cost function approximation is exact, i.e., if $$\tilde{J}_{\mu}=J_{\mu}$$, then $$\epsilon=0$$ and we obtain the classical cost improvement property $$J_{\tilde{\mu}} \leq J_{\mu}$$ [1].

## Multiagent rollout

Now suppose that the control has $$N$$ components, i.e., $$u=(u^1,\dots,u^N)$$, where each component $$u^i$$ takes values in a finite set $$U^i$$ and is selected by a separate agent. (In [3], $$u^i \in \{0,1\}$$ is the decision of whether to recover replica $$i$$ in a replicated system.) In this case, the minimization over $$U=U^1 \times \cdots \times U^N$$ in the definition of the rollout policy involves a number of controls that grows exponentially with $$N$$. Moreover, the minimization requires complete coordination among the agents.

The key idea of multiagent rollout, as defined by Bertsekas [1,2], is to reformulate the problem so that the control components are selected sequentially rather than jointly. This is done by introducing the intermediate states

$$
(b,u^1), (b,u^1,u^2), \dots, (b,u^1,\dots,u^{N-1}),
$$

where agent $$i$$ selects its control $$u^i$$ in the intermediate state $$(b,u^1,\dots,u^{i-1})$$. This reformulation reduces the complexity of the control space at the expense of additional states, an idea that goes back to Bertsekas and Tsitsiklis [4, Section 6.1.4]. The reformulated problem is equivalent to the original problem, since any joint control that can be selected in one problem can also be selected in the other, with the same cost.

Multiagent rollout is obtained by applying rollout with one-step lookahead to the reformulated problem, using $$\mu$$ as the base policy. To define the resulting policy, let

$$
Q(b,u) = \hat{g}(b,u) + \alpha \sum_{z \in Z}\hat{p}(z \mid b,u)\tilde{J}_{\mu}\big(F(b,u,z)\big)
$$

denote the expression that is minimized by rollout with one-step lookahead. The multiagent rollout policy $$\tilde{\mu}=(\tilde{\mu}^1,\dots,\tilde{\mu}^N)$$ is defined by the sequence of minimizations

$$
\tilde{\mu}^i(b) \in \arg\min_{u^i \in U^i}Q\Big(b,\big(\tilde{\mu}^1(b),\dots,\tilde{\mu}^{i-1}(b),u^i,\mu^{i+1}(b),\dots,\mu^{N}(b)\big)\Big), \quad i=1,\dots,N.
$$

That is, agent $$i$$ optimizes its own control component, given the rollout controls of the preceding agents and assuming that the subsequent agents use the base policy. As a consequence, the number of controls that are evaluated is $$\sum_{i=1}^N \lvert U^i \rvert$$ rather than $$\prod_{i=1}^N \lvert U^i \rvert$$, i.e., it grows linearly with the number of agents instead of exponentially.

Remarkably, this reduction in computation does not come at the expense of the cost improvement property. Bertsekas showed that if $$\tilde{J}_{\mu}=J_{\mu}$$, then the multiagent rollout policy satisfies $$J_{\tilde{\mu}} \leq J_{\mu}$$ [1,2]. In the case where $$\tilde{J}_{\mu}$$ is an approximation, we have [3, Prop. 3]

$$
J_{\tilde{\mu}} \leq J_{\mu} + \hat{\epsilon}e,
$$

where $$\hat{\epsilon}$$ is defined in the same way as $$\epsilon$$ above, except that the operator $$T$$ in the constraint is replaced by $$T_{\tilde{\mu}}$$. (Since $$TJ \leq T_{\tilde{\mu}}J$$ for all $$J$$, we have $$\epsilon \leq \hat{\epsilon}$$.)

## Multistep lookahead

Multiagent rollout can be extended to a lookahead horizon $$\ell > 1$$ by replacing the terminal cost $$\tilde{J}_{\mu}$$ with an $$(\ell-1)$$-step lookahead, in which the controls are also selected one agent at a time. To define this extension, let $$\tilde{T}$$ denote the operator defined by the one-agent-at-a-time minimization, i.e., $$(\tilde{T}J)(b)$$ is the minimum attained by agent $$N$$ in the sequence of minimizations above when the function $$\tilde{J}_{\mu}$$ in the definition of $$Q$$ is replaced by $$J$$. The multiagent rollout policy with lookahead horizon $$\ell$$, which we denote by $$\tilde{\mu}_{\ell}$$, is then defined by the same sequence of minimizations with $$\tilde{J}_{\mu}$$ replaced by $$\tilde{T}^{\ell-1}\tilde{J}_{\mu}$$. In particular, $$\tilde{\mu}_1$$ is the multiagent rollout policy defined in the previous section, and we have

$$
T_{\tilde{\mu}_{\ell}}(\tilde{T}^{\ell-1}\tilde{J}_{\mu}) = \tilde{T}^{\ell}\tilde{J}_{\mu}.
$$

Does the error bound of $$\tilde{\mu}_{\ell}$$ decay exponentially with $$\ell$$? The argument behind the exponential decay for standard rollout does not directly carry over, since it relies on exact minimization over the control space $$U$$ at every lookahead step, whereas $$\tilde{\mu}_{\ell}$$ minimizes over one control component at a time. To see what can be said, we note two properties of the operator $$\tilde{T}$$. First, since each agent can select the control of the base policy, we have $$\tilde{T}J \leq T_{\mu}J$$ for all $$J$$. Second, adding a constant to $$J$$ does not change the controls selected by the agents, which means that $$\tilde{T}(J+ce)=\tilde{T}J+\alpha ce$$.

Suppose that the infimum in the definition of $$\hat{\epsilon}$$ is attained at $$\hat{c}$$ and let $$\hat{J}_{\mu}=\tilde{J}_{\mu}+\hat{c}e$$. (The case where the infimum is not attained can be handled by a limiting argument.) By the definition of $$\hat{\epsilon}$$, we have $$\hat{J}_{\mu} \leq J_{\mu}+\hat{\epsilon}e$$ and $$\tilde{T}\hat{J}_{\mu} \leq \hat{J}_{\mu}$$. Using the first property of $$\tilde{T}$$ together with the monotonicity and the constant shift property of $$T_{\mu}$$, we obtain

$$
\tilde{T}^{\ell}\hat{J}_{\mu} \leq T_{\mu}^{\ell}\hat{J}_{\mu} \leq T_{\mu}^{\ell}(J_{\mu}+\hat{\epsilon}e) = J_{\mu}+\alpha^{\ell}\hat{\epsilon}e,
$$

where the equality also uses that $$T_{\mu}J_{\mu}=J_{\mu}$$. Now suppose that the following condition holds:

$$
\tilde{T}^{\ell}\hat{J}_{\mu} \leq \tilde{T}^{\ell-1}\hat{J}_{\mu}. \tag{*}
$$

Then, by the monotonicity of $$T_{\tilde{\mu}_{\ell}}$$, we have

$$
T_{\tilde{\mu}_{\ell}}(\tilde{T}^{\ell}\hat{J}_{\mu}) \leq T_{\tilde{\mu}_{\ell}}(\tilde{T}^{\ell-1}\hat{J}_{\mu}) = \tilde{T}^{\ell}\hat{J}_{\mu},
$$

where the equality holds because adding the constant $$\hat{c}$$ to $$\tilde{J}_{\mu}$$ does not change the controls selected by the agents. A classical result states that if a bounded function $$J$$ satisfies $$T_{\pi}J \leq J$$ for some policy $$\pi$$, then $$J_{\pi} \leq J$$ [5, Prop. 1.2.4]. Applying this result with $$\pi=\tilde{\mu}_{\ell}$$ and $$J=\tilde{T}^{\ell}\hat{J}_{\mu}$$, we obtain

$$
J_{\tilde{\mu}_{\ell}} \leq \tilde{T}^{\ell}\hat{J}_{\mu} \leq J_{\mu}+\alpha^{\ell}\hat{\epsilon}e.
$$

Hence, under condition $$(\ast)$$, the error decays exponentially with the lookahead horizon $$\ell$$, just as for standard rollout.

## When does the condition hold?

For $$\ell=1$$, condition $$(\ast)$$ is the inequality $$\tilde{T}\hat{J}_{\mu} \leq \hat{J}_{\mu}$$, which holds by the definition of $$\hat{c}$$. (In this case, the bound above is consistent with the bound $$J_{\tilde{\mu}} \leq J_{\mu}+\hat{\epsilon}e$$ of the previous section, since $$\alpha\hat{\epsilon} \leq \hat{\epsilon}$$.) In standard rollout, the counterpart of condition $$(\ast)$$ for $$\ell > 1$$ follows from the inequality $$T\hat{J}_{\mu} \leq \hat{J}_{\mu}$$ and the monotonicity of the Bellman operator $$T$$. However, the operator $$\tilde{T}$$ is not monotone in general, since the controls selected by the preceding agents depend on $$J$$. For this reason, condition $$(\ast)$$ is not guaranteed for multiagent rollout when $$\ell > 1$$.

The condition can be guaranteed by modifying multiagent rollout to include additional computation and coordination. In the extension described above, each agent uses the controls of the base policy $$\mu$$ in place of the controls of the subsequent agents at every lookahead step. Suppose instead that the policy $$\tilde{\mu}_{\ell}$$ with $$\ell > 1$$ uses either the controls of $$\mu$$ or the controls of $$\tilde{\mu}_{\ell-1}$$, whichever gives the lower value of the minimized expression. With this modification, the counterpart of condition $$(\ast)$$ follows by induction on $$\ell$$. The price is a further increase in the computational cost, since computing the control of $$\tilde{\mu}_{\ell}$$ at a given state then also requires computing the controls of $$\tilde{\mu}_{\ell-1},\dots,\tilde{\mu}_1$$ at the same state.

## Conclusion

Multiagent rollout can be extended to multistep lookahead, and its error bound then decays exponentially with the lookahead horizon, provided that condition $$(\ast)$$ holds. Guaranteeing this condition requires additional computation and coordination among the agents. This runs counter to the purpose of multiagent rollout, which is to reduce the computation and coordination required for control selection. Moreover, the computational cost of the lookahead optimization grows exponentially with $$\ell$$; cf. [3, Prop. 2]. For these reasons, one-step lookahead is the case of main interest in most practical applications of multiagent rollout, and the extension to multistep lookahead is mainly of theoretical interest.

## References

[1] D. Bertsekas, "Rollout, Policy Iteration, and Distributed Reinforcement Learning," Athena Scientific, 2021.

[2] D. Bertsekas, "Multiagent Reinforcement Learning: Rollout and Policy Iteration," IEEE/CAA Journal of Automatica Sinica, vol. 8, no. 2, pp. 249–272, 2021.

[3] K. Hammar and Y. Li, "Recovery Control in Replicated Systems through Autonomous Multiagent Rollout," [arXiv:2607.11187](https://arxiv.org/abs/2607.11187), 2026.

[4] D. Bertsekas and J. Tsitsiklis, "Neuro-Dynamic Programming," Athena Scientific, 1996.

[5] D. Bertsekas, "Dynamic Programming and Optimal Control: Vol. II," 4th ed., Athena Scientific, 2012.

[6] K. Hammar, Y. Li, T. Alpcan, E. C. Lupu, and D. Bertsekas, "[Adaptive Network Security Policies via Belief Aggregation and Rollout](https://ieeexplore.ieee.org/document/11592598)," IEEE Transactions on Information Forensics and Security, 2025.
