Welcome to the Kubeflow-Operations-Guide-Chinese-Version-by-Tsungtao wiki!  
![image](https://github.com/tsungtao0311/Kubeflow-Operations-Guide-Chinese-Version-by-Tsungtao/assets/60370988/724e52d9-825b-4edb-9cc8-1011911b01f2)
  
# Chapter 1 - Introduction to Kubeflow  
Kubeflow是一种K8原生的开源软件平台，用于开发、调度、部署、运行可扩展的、跨主机可移植性良好的机器学习模型。它同时也是基于Google内部的机器学习pipelines打造的云原生平台。Goole这个下项目初衷是让ML workflow在K8平台上的部署任务更加简单，加强可移植性和扩展性。  
本书将介绍ML的企业级演进，架构的变化，以及Kubeflow是如何满足现代企业应用需求的。  
随着ML市场的增长，K8 adoption的需求变化，在多云和混合云上管理Kubeflow也将成为主流和被重点讨论的方向。随着业务的增长，workflow必将从本地小规模资源需求部署开始，逐渐迁移到云上，如果想构建于K8平台的机器学习工具，那么Kubeflow就是我们很好的着手点，让我们开始吧。  
## Machine Learning on Kubernetes  
kubeflow起初只是以一种基础的方式提供机器学习框架能够在K8上运行的方法。Kubernetes能够快速的成为Infrastructure管理层的两个主要的驱动力是，K8本身良好的迭代开发，同时被企业级的机器学习技术领域所接受。  
下面我们简单的了解一下机器学习产业的发展历程：  
### The Evolution of Machine Learning in Enterprise  
当今时代，很多智能工具都或多或少采用的深度学习的技术，但是对于一些开发来说，能够采用机器学习才是最为根本的。  
比如线性回归、决策树和神经元网络都是机器学习的基础算法。你可以认为机器学习是AI科学的一个子集。  
开一下机器学习、深度学习和人工智能AI的关系如下  
![image](https://github.com/tsungtao0311/Kubeflow-Operations-Guide-Chinese-Version-by-Tsungtao/assets/60370988/2353f9a5-8b90-48e6-a207-92b04dabd57c)
更多关于机器学习的历史这里就不做详细翻译了，感兴趣的读者可以自己阅读原文资料。  
目前日益增长的需求促使不同的技术汇聚到data lake数据湖的分析处理上，不论是本地的处理，基于云环境的，还是其他的环境资源。目前机器学习主要的面临的问题：  
> * 数据专家们更喜欢在自己的集群上，采用特定的工具和软件包进行工作  
> * 这些工具或方法通常在互操作上存在兼容和扩展性问题  
> * 数据专家也同样需要协同企业外部资源、数据以及模型一同工作  
> * 在大规模的组织体系中，基于Python的工具，往往由于不同Python环境管理问题引发不必要的问题  
> * 大多数时候数据专家希望构建容器，来实现工具和环境的可迁移性和可维护性，易用性。  
以上的种种原因，将导致维护一个平台去兼容不同的软件组件比以往更加困难。  
### It's Harder Than Ever to Run Enterprise Infrastructure  
Kubernetes已经逐渐开始管理本地，云上，混合云上的workload了。  
### Identifying Next-Generation infrastructure (NGI) Core Principles  
2018我们看到主要的几个Cloud厂商已经将K8作为Infra的一部分对外提供服务了。    
