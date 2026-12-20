#downstream
================

1.想解决WebRTC的广播问题
作为一个树状的广播类应用的网络上的建模的原型机，以node、axon以及axon-rpc构造，主旨是实验这种网络拓扑之间的断线协调，解决选举和拜占庭网络分割等问题，有中心协调器，不是纯粹的P2P

2.这只是一个圆形，启动20多个节点来实验调度的协议以及算法

3.用node实验通之后，就迁移到以socket.io以及webrtc的平台上去

4.最终的目的在于使得某个用户在不凭借中心服务器的带宽的情况下，可以做到对外部进行32k~64k/s左右的广播

5.拓扑结构是一个树形网络，总是从叶子节点选取新的中继节点以简化问题

---

> **License notice (2026-12-20):** this repository is licensed under the **MIT + NO CLAUDE License (MITNC-1.0)** — see [LICENSE](LICENSE). It supersedes earlier license statements in this README. Third-party components keep their original licenses. Upstream license: https://github.com/the-shop/mitnc
