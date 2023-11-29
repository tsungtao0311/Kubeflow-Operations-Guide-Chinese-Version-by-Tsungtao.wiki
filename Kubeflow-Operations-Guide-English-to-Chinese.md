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
在过去的一段时间里，机器学习被大家所接受和欢迎，在计算机领域得到了进一步的发展：  
> * 自动驾驶技术  
> * 计算机视觉的应用  
> * Amazon Echo在日常生活中的普及  
当今时代，很多智能工具都或多或少采用的深度学习的技术，但是对于一些开发来说，能够采用机器学习才是最为根本的。  
比如线性回归、决策树和神经元网络都是机器学习的基础算法。你可以认为机器学习是AI科学的一个子集。  
开一下机器学习、深度学习和人工智能AI的关系如下  
![image](https://github.com/tsungtao0311/Kubeflow-Operations-Guide-Chinese-Version-by-Tsungtao/assets/60370988/2353f9a5-8b90-48e6-a207-92b04dabd57c)
  
深度学习是机器学习的子集，神经网络使用其特殊的网络结构自动的学习一些对象的特征。具有代表性的例子是，计算机视觉、时间序列模型以及语音识别分类等。能够训练出比较好的神经网络模型经常离不开GPU的支持。    
AI并没有生命，也没有自我意识，由于媒体的过度解读，导致了市场对该技术的一些低于预期和失望的现象。由于这种错误的理解，曾导致AI的发展历史上经历了两次潮起潮落。根源问题都是人们对AI的过度期望和曲解。  
为什么我们还要继续？  
人工智能应该被解读为“机器学习的应用”。这个概念还可以从自动化角度来看，人工智能就是提供生产效率的某种算法。  
在2000年中期，由于GPU技术的提升，更好的数据集标注，比较合适的软件工具等，促进的深度学习的进一步研究。  
早期，机器学习更多关注在Apache Hadoop平台上。在Apache Hadoop聚焦在硬件GPU和分布式计算的时候，深度学习实践者更多采用Python开发环境，底层使用多GPU架构Stand-alone机器。  
之前的很多年，Spark是主要运行机器学习工作的技术方向，但是在最近，越来越多的应用并不是运行在Hadoop集群上，而是转移到基于GPU训练的容器中。DevOps、IT以及平台团队在与数据专家合作的过程中，更加倾向使用易于管理和维护的底层Infra的策略思想。  
更多的Team喜欢将业务迁移到Cloud上。因为运行在Cloud上，能够更好利用云环境带来的各种好处。  
目前日益增长的需求促使不同的技术汇聚到data lake数据湖的分析处理上，不论是本地的处理，基于云环境的，还是其他的环境资源。目前机器学习主要的面临的问题：  
> * 数据专家们更喜欢在自己的集群上，采用特定的工具和软件包进行工作  
> * 这些工具或方法通常在互操作上存在兼容和扩展性问题  
> * 数据专家也同样需要协同企业外部资源、数据以及模型一同工作  
> * 在大规模的组织体系中，基于Python的工具，往往由于不同Python环境管理问题引发不必要的问题  
> * 大多数时候数据专家希望构建容器，来实现工具和环境的可迁移性和可维护性，易用性。    
以上的种种原因，将导致维护一个平台去兼容不同的软件组件比以往更加困难。  
### It's Harder Than Ever to Run Enterprise Infrastructure  
虽然Hadoop和Spark依旧是数据存储和分析的主要工具，但是Kubernetes在本地、云上以及混合云上管理workload也已经出现在大众的视野。最近的两年里，我们已经看到了K8广泛被接受的事实。许多企业也同时加大了在传统技术领域对Infra领域的投资  
> * RDBMS  
> * Parallel RDBMs  
> * Hadoop  
> * Key-Value Stories  
> * Spark  
一些其他的因素让Infra管理更加复杂化。在开源软件接受度逐渐提升的今天，如果处理本地资源管理与混合了云上基础设施的维护这样的工作。于此同时，多平台多租户让架构的安全问题也日益现象。最终，我们也看到了对特殊硬件的需求比较突出，比如GPU和TPU。  
> * 本地部署，云端部署，混合部署变得更加流行  
> * 主流的云厂商也逐渐将自己的业务云化  
> * Docker逐渐成为容器的代名词  
> * 许多企业逐渐意识到Kubernetes一套强有力的容器调度平台  
Kubernetes是对底层Infra的一种统一抽象，可以让运行在其上的业务尽可能小的感知底层平台的差异，这样就保证了云业务的可移植性和底层无关性。  
### Identifying Next-Generation infrastructure (NGI) Core Principles  
在云架构的时代，大的云厂商的表现和意象影响着其他企业的架构发展趋势。在2018年，我们已经可以看到大的云厂商开始了Kubernetes的落地：  
> * Google kubernetes Engine (GKE)  
> * Amazon Elastic Kubernetes Service (EKS)  
> * Azure Kubernetes Service (AKS)  
三大云厂商推动了Kubernetes的发展和壮大，加速了kubernetes和kubeflow的应用。除此之外，容器的自动化管理和维护也是数据专家们想要实现的目标。  
同时，团队也需要平衡多租户的访问存储、计算资源的权限等问题，也需要一个灵活的方法去定制化机器学习应用，比如模型化、模型的部署等其他工作。  
### Kubernetes for Production Application Deployment  
Kubernetes是容器的编排系统，意在使应用可以高效、可扩展、产品级的方式运行在集群节点上。在Kubernetes生态系统里，POD是可被调度的最小单元体。许多POD可以分布在不同的工作节点上来实现应用的高可用。Kubernetes并不是一个完备的容器系统，在对容器的操作管理上，需要依赖外部的容器引擎，比如Docker等。  
容器镜像，是一个轻量级的、可独立运行的软件包，里面自包含了程序运行需要的所有依赖文件（代码本身、runtime、系统工具、系统库函数、相关的必要配置等）。一般情况下，我们说Docker就是泛指容器。Docker容器技术使得开发者更加容易的在不同的环境下开发、调试、测试，也同时保证了可移植性，不论是在本地笔记本电脑还是云环境，都可以平滑迁移。  
Docker和kuberenetes流行的主要原因是它们很好的解决了应用基础架构的中的兼容性、可靠性、和可扩展性的问题。K8的亮点在于，它可以帮助我们在大规模的服务器集群上很好的管理我们的容器。  
    #### What Are Containers?  
    容器和容器平台比传统的虚拟化技术有一定的优势：  
    > * 不需要GuestOS的帮助，在hostOS 内核就实现了资源隔离  
    > * 容器更高效、快速、轻量化  
    以及自包含运行环境，快速部署、高可扩展性、可迁移性等特性。  
Docker用于管理容器镜像和内部的容器。K8是用于调度封装了容器的POD，两个并不冲突。Docker提供了标准的容器打包、发布应用的标准。Kubernetes类似Mesos/Docker Swarm，关注于容器的调度与编排。  
在Kuberenetes的支持下，应用可以借助其功能实现横向以及纵向的Scale in/out,以及Scale up/down。  
同时，Kuberenetes也是为机器学习准备的一份礼物，它已经可以支持GPU、CPU的资源调度了，未来很快也会支持FPGA。如下我们看一下是如何支持GPU的  
![image](https://github.com/tsungtao0311/Kubeflow-Operations-Guide-Chinese-Version-by-Tsungtao/assets/60370988/a5ad4844-949a-4677-b151-4342a7ce838e)
  
在上图我们可以看到，容器应用需要通过驱动与底层资源进行交互，所以我们有时会发现，能在本地笔记本上运行的代码，却不能运行在远端Google Cloud上的原因。  
**Why don't we just plug all the needed drivers into our containers?**  
> > 首先要知道驱动是工作的OS的内核层。容器只是采用namespace进行隔离的进程，如果将驱动放到容器中，势必会对OS内核有所影响，容器需要更高的系统权限才能实现某些功能。  
> > 换句话说，如果让容器能够与底层各种硬件协同工作，需要封装很多驱动，那么就降低了容器的轻量级的设计初衷。而且容器安装的驱动需要足够多，才能适配所有的底层硬件，同时容器还需要特权才能与硬件交互。  
> > 在容器的设计思路中，让底层的OS内核去管理维护它自己的硬件才是合理的。  
kubernetes有多种Controller控制器，比如Btach Jobs、Deployment 等，可以满足用户大多数的应用开发需求。作为资源的管理系统，我们通过它可以得到：  
> * 统一的调配管理能力  
> * Job的相互独立   
> * 高可靠性保证的架构  
统一的管理能力是说，我们可以通过统一的管理接口，管理多个K8集群。Jobs isolation是说，模型的迁移、封装、转换、和开发到生产的流水线Pipeline相互之间以来很小，彼此独立。最后的高可靠性保证是说，它可以给我们提供足够的资源满足应用业务的各种需求。  
Kubernetes可以方便的扩展集群到数千节点，同时也不存在传统分布式系统需要面临的扩缩容的问题。  
虽然我们可以方便的实现容器和机器学习负载的部署调度，还有一些需要我们考虑的问题存在：  
> * 本地部署与云上部署的Cost对比  
> * 公司对数据安全的考量  
> * 其他方面的安全因素  
数据中心Infra的管理对IT或DevOps团队都是难点。本书将给你一些这方面的帮助和经验。  
Kuberenetes能够解决大多数团队面临的运维问题，但是它并不只是解决机器学习问题的平台。  
### Enter Kubeflow  
Kubeflow被设计为在Kubernetes上运行机器学习任务的工具，理由如下：  
> * 你想在不同的环境上运行你的机器学习模型  
> * 想使用‘jupyter notebook’管理机器学习的训练任务  
> * 想使用不在本地的一些硬件资源进行训练，比如GPU本机没有的情况下  
> * 从不同的库中合并机器学习代码  
最后一个理由的案例，我们有时会合并TensorFlow/agents去产生训练强化学习模型的数据集。通过kubeflow就可以创建连接两个任务的workflow工作流pipeline。  
因为有了机器学习平台，就可以实现“lab and the factory” 工作模式，我们可以无缝的从Lab开发模式转换到Factory模式（简单说，就是在Lab开发的模型，可以快速部署到验证环境上进行评估验证，在从验证测试的结果调参数后，有回到Lab开发环境进行训练），如下所示：  
![image](https://github.com/tsungtao0311/Kubeflow-Operations-Guide-Chinese-Version-by-Tsungtao/assets/60370988/ebd81a77-c349-4f71-8789-3462c925e80e)
  
kubeflow设计用于操作机器学习工作流，就如上图所示的。两个主要的提供的两个系统，1）notebook系统，2）Kubeflow pipeline。  
### What Problems Does Kubeflow Solve？  
简单来说，kubeflow 想基于Kubernetes简化部署机器学习workflow。问题是直接使用K8 API对于数据专家来说不太方便。  
将Python机器学习模型封装到容器中是很多人开始生产环境交付的开始。与之同时，越来越多的机器学习应用已经部署运行在K8平台上。这也是为什么出现kubeflow平台工具的一个简单原因。一般来说机器学习系统都是比较复杂的，有许多脚本组件组成，如果采用原生的K8 API实现的话，也需要开发更多的工作流组件去适配K8平台。  
我们希望数据专家更多的关注在开发、训练、部署模型上去，减少不必要的与Kubernetes平台API交互的过程。这就是kubeflow需要解决的问题：  
> * 更快的一致性部署  
> * 更好的控制端口和组件访问，让系统跟安全  
> * 节省Cost，控制超配资源  
> * 防止任务在结束时不能重新分配，从而节省Cost  
> * workflow工作流的调度和metadata的管理  
> * 集中式的监控和日志管理  
> * 结构化模型的迁移，安全可扩展  
kubeflow不仅可以运行Tensorflow开发的模型，还可以支持其他很多框架模型。  
在kubeflow的概念中，job可以是Jupyter Notebook程序，也可以是其他类型的Python 脚本将它们有序的通过pipeline 串联起来成的Job。同时也可以是封装到POD中的Python脚本。我们可以使用notebook CLI的方式，或者pipeline的方式构建我们的机器学习workflow job或是一系列的job去创建机器学习模型。  
对于任何一种workflows, 我们将通过Kubeflow管理底层的Infra level的资源，而不是去直接调用Kubernetes原生的API。Kubeflow是介于user和kubernetes之间的一层抽象，让用户更加方便的使用底层k8管理的资源去操作自己的多租户可扩展的机器学习平台。  
### Origin of Kubeflow  
2016年，Google宣布Cloud Machine Learning在GCP上的诞生。Cloud ML使用GKE，是如今Kubeflow的前身。2017年kubeCon正式宣布Kubeflow初始版。它包括：  
> * JupyterHub  
> * TFjob v1alpha1  
> * TFServing  
> * GPUs working on Kubernetes  
2018年0.1版问世：  
> * JupyterHub  
> * TFJob with distributed training support  
> * TFServing  
> * Argo  
> * Seldon Core  
> * Ambassador  
> * Better Kubernetes support  
2018秋0.2版：  
> * TFJob v1alpha2  
> * PyTorch and Caffe operators  
> * Central UI  
之后的时间里，它依旧在更新迭代完善。  
## Common Kubeflow Use Cases  
这章我们将介绍一些典型的kubeflow应用场景  
### Running Notebooks on GPUs  
远程使用kubeflow Jupyter notebook平台的体验与本地部署使用jupyter是很相似的。  
#### Advantages of notebooks on GPUs  
首先我们会问，为什么要使用kubeflow的远程jupyter notebook平台。我们知道机器学习是十分耗计算资源的。GPU已经成为机器学习计算的标准硬件资源。许多笔记本没有GPU，因此用户需要寻找适当的环境运行调试自己的模型。一般情况下，用户需要的环境需要包括：  
> * Jupyter Notebook  
> * Python Code  
> * Docker容器环境  
一般用户会安装集成以上环境到自己的电脑，但是大公司往往还要考虑一下因素：  
> * 安全  
> * 数据访问  
> * 驱动管理  
> * 模型集成  
自建的本地开发环境往往不符合大公司的管理策略。为了满足双方的需求，kubeflow就应运而生了。这套框架集成了‘Active Directory’和‘kerberos’。同时提供GPU计算资源和大规模的存储对象阵列和存储服务。  
### Shared Multitenant Machine Learning Environment  
在多租户共享相同硬件资源场景下，采用kubeflow是比较好的方案。  
每个数据专家的模型的workflow和数据都可能具有独立性，彼此没有任何依赖关系。那么在相同的底层硬件资源上，将每个workflow、数据进行适当的彼此隔离，那么我们就需要kubeflow这样的系统。在这种场景下，kubernetes使用kubeflow去跟踪哪部分code代码，被谁执行，运行在哪个机器上，使用了哪个GPU这些信息。kubernetes也会追踪哪些job在等待队列中，一旦有Job完成，将调度下一个等待队列中的Job这样的工作。  
多租户系统让devops团队工作变得简单，因为系统会帮助我们处理很多复杂的问题。DevOps团队更多的关注在Kubernetes集群的管理和Kubeflow应用的操作上。在此基础上，数据专家可以更加灵活的访问他们需要的资源，能够更快速的构建模型。  
### Building a Transfer Learning Pipeline  
下面通过机器视觉的例子更好的理解kubeflow可以解决的问题。例如一个团队需要使用迁移学习Pipeline来工作，因此他们需要构建一个自定义的机器视觉模型去检测一些特殊的对象。  
团队的基本规划是：  
> * 从Tensorflow model zoo找到一个简单合适的机器视觉模型  
> * 用自己的数据集去更新模型，使其更适合迁移学习  
> * 将模型代码移植到kubeflow上，使其利用GPU更好的工作  
之后团队开始按照Tensorflow 对象检测参考资料提供的对象检测实例notebook去实践。一旦他们能在本地运行起来这套notebook实例，他们便能够使用这套预构建的模型识别出图片中的事物。  
之后便是，通过使用他们自己的数据集，团队需要进一步定制化机器视觉模型，但是首先要做的就是先体验一下迁移学习是怎样工作的。Team会参考一些迁移学习的文档去学习更多构建自定义机器视觉模型的知识。  
一旦在自己的数据集上运行过迁移学习实例，也就不难在自定义的计算机视觉模型上运行标注过的产品级数据集了。  
一般情况下，用户首先在Goolge Cloud上运行Google Colab notebook的方式尝试运行实例模型，之后就会想要自己数据中心的GPU集群开始自己的开发活动。这时候，Team需要在本地的Kubernetes集群上搭建kubeflow,之后通过kubeflow notebook就像使用jupyter notebook一样在kubeflow上运行迁移学习模型。  
Team将pipeline迁移到kubeflow上的原因主要是：  
> * 解决多租户下用户访问敏感数据的问题  
> * 使用本地GPU节省Cost  
> * 解决多用户共享底层GPU资源的问题  
这个在kubeflow迁移学习案例场景允许DevOps team很方便的管理敏感的训练数据被不同用户拷贝的问题。为了完成模型化这个目标，数据科学Team需要尝试不同的超参数和选择不同的特征值，目的是产生更有效的模型。高效的team是要求更快的模型化和训练速度，那么GPU就可以帮助其节省很多时间，加速模型的构建。也就是说，通过本地的kubeflow平台，可以利用GPU的性能更快的训练和构建模型，从而降低Cost。  
通常情况下，我们利用Cloud上的GPU资源也是可以的，并经在云上的资源可以按需请求，资源的划分也是十分高效的。但是要认识到，利用Cloud上的GPU资源需要的成本，可能并没有自己购买GPU在本地使用节省Cost。这一点需要注意。  
使用本地GPU的kubeflow，可以让Team构建模型更加高效快速，同时也允许多个计算机视觉Job能够在不同的租户空间下同时运行，这就是Kubeflow带来的好处。  
### Deploying Models to Production for Application Integration  
一旦拥有了经过训练的模型，那么就会有一份模型文件在本地。之后我们需要做的是：  
> * 将模型文件拷贝到应用程序所在的服务器上,用于之后的集成工作  
> * 将模型加载到能够接受网络请求的服务器进程中  
如果将模型文件应用于单个应用程序，是很容易维护的。但是如果多个应用程序同时使用模型进行推理，维护起来就变得复杂了。  
首先遇到的问题是，更新模型的版本，那么我们需要同时更新很多机器上的模型文件，同时还需要确定具体哪些应用的模型是需要更新的。  
其次类似，如果想回滚模型的版本也会遇到上文类似的问题。之后我们看看在使用kubeflow的情况下，是如何解决以上的问题的。  
#### Advantages of deploying models to production on Kubeflow  
采用kubeflow之后，能够得到的主要的优势是，我们可以对待model文件像对待数据库表一样，但更新或回滚了Model文件的版本时，应用这个模型文件的所有client客户端都会统一的得到更新的结果。  
#### Team alignment for model deployment  
模型服务器模式让DevOps team更加容易的维护模型。应用管理Team在使用模型上也更加方便便捷，采用RestAPI的方式便可以轻松使用模型推理。  
采用Kubeflow这种工作模式，数据科研团队在训练出合适的模型后，模型的部署和维护都交由DevOps Team去负责，这样就提高了不同Team直接的合作和工作效率。  
## Components of kubeflow  
Kubeflow的逻辑组件：  
> * ML tools  
> * Application and scaffolding  
> * Platform/cloud  
它们之间的关系如图  
![image](https://github.com/tsungtao0311/Kubeflow-Operations-Guide-Chinese-Version-by-Tsungtao/assets/60370988/a059ffe7-e18f-4cac-a4b0-41242f2199a9)
  
这些组件协同工作为运行的机器学习Jobs提供可扩展的、安全的的平台系统。  
### Machine Learning Tools  
Kubeflow支持很多机器学习框架。理论上，Kubernetes对容器内的应用框架，和执行细节是无感的。但是Kubeflow让Kuberentes了解每个机器学习执行库的需求，比如是要求在多个kubernetes节点上并行训练，还是要求在特定的节点GPU上运行。  
当下kubeflow支持的训练框架如下：  
> * Tensorflow  
> * XGBoost  
> * Keras  
> * scikit-learn  
> * PyTorch  
> * MXNet  
> * MPI  
> * Chainer  
之后我们会简单介绍它们的使用：  
#### TensorFlow training and TFJob   
Tensorflow是Kubeflow首先支持的机器学习开发库。TFJob是一个自定义的Kubeflow组件，其包含一个CRD和一个of-operator controller控制器。TFJob CRD使得Kubernetes能够执行分布式Tensorflow Jobs。TFJob controller（tf-operator）是Kubeflow中支持应用程序和框架的一部分，用于在Kubernetes上支持机器学习库。  
#### Keras  
kubeflow也支持Keras,,以下是集中基础用法：  
> * 作为CRD，以单进程Job的形式运行  
> * 作为CRD，以GPU单进程的Job运行  
> * 以TFJob的形式，在单worker工作节点上执行  
> * 以TFJob的形式，在分布式的worker上执行  
> * 在CPU或GPU上一jupyter notebook执行  
> * 以kubeflow pipeline Job的形式执行  
通常情况下，User只想知道怎样快速的让J
![image](https://github.com/tsungtao0311/Kubeflow-Operations-Guide-Chinese-Version-by-Tsungtao/assets/60370988/6cb8040b-eaaa-45c8-9d68-7ea3c8712971)
Ob在kuberentes上运行起来，下面就将介绍如何在kubernetes上以Job的形式运行Keras job。如下  
  
运行上面的Yaml配置，Kuberentes将从容器仓库拉取相应的容器镜像，之后容器将以POD的形式在kubernetes上运行。  
上面我们忽略了使用Kubeflow的方式，直接以keras脚本以POD的形式直接在kuberenetes运行。尽管我们也能运行起来达到目的，但是却失去了kubeflow能够提供的workflow 编排功能和metadata采集能力，这也是kubeflow的优势所在。  
### Applications and Scaffolding  
在众多的限制和目标的情况下管理机器学习框架是一件很困难的事情。然而，Kubeflow为我们提供许多子应用和框架组件来支持机器学习workflow。  
从用户的角度来看，底层的一些scaffolding框架组件包括：  
> * Machine Learning framework operators  
> * Metadata  
> * PyTorch Serving  
> * Seldon Core  
> * TensorFlow Serving  
> * Istio  
> * Argo  
> * Promethus  
> * Spartakus  
上面许多组件都不会被用户直接使用，但是却是kubeflow的核心功能组件。比如Istio，通过对网络endpoint和资源访问控制的功能，支持对kubeflow分布式微服务架构的操作。Argo为kubeflow提供了持续的集成与部署功能。Promethus提供了对Kubeflow中系统的监控功能，同时支持对过去event事件的查询。  
下面的部分将进一步了解其他一些kubeflow的关键应用和组件。  
#### Kubeflow UI  
kubeflow UI是操作和管理Kubeflow平台的中台，如下  
![image](https://github.com/tsungtao0311/Kubeflow-Operations-Guide-Chinese-Version-by-Tsungtao/assets/60370988/aaaebbf0-b1b2-410b-a9ba-d5f3f6ed4bc7)
  
从Kubeflow UI可以可视化的执行诸如创建Pipelines、通过Katib运行超参数调优任务，以及创建Jupyter Notebook servers等工作。  
#### Jupyter Notebooks  
Jupyter Notebook作为Kubeflow平台的核心组件包含在其内的。notebook 是当前在机器学习领域比较流行的工具之一，以Web网页的形式集成了很多富文本元素，并且支持多种编程语言。该工具将note与编程开发紧密结合，在开发Code的过程中可以方便的嵌入文档信息，这样不仅能产生良好的文档交流体验，而且便于其他用户运行我们之前的Code。  
#### Jupyter Notebook Integration with Kubeflow  
Kubeflow应用的部署包含了对Jupyter Notebook创建和操作的集成。集成Jupyter Notebook的好处：  
> * 与Kubeflow其他组件可以很好的集成交互，比如在授权认证和访问权限方面  
> * 可以在不同用户间共享notebooks  
#### Operators for machine learning framework  
每个被Kubeflow所支持的机器学习框架都有自己的controller控制器。比如TFJob CRD可以让Kubernetes能够执行分布式Tensorflow Jobs。同时TFJob controller控制器（tf-opertor）也是能让Kuberentes使用机器学习相关库的基础应用框架的一部分。  
#### Metadata and artifacts  
该组件通过采集存储workflow产生的metadata数据，来跟踪管理ML工作流。这些metadata数据包括：excutions执行信息、models模型信息、datasets数据集、和其他相关信息。更多知识将在chapter-2中介绍  
该部分功能运行后，kubeflow-metadata API endpoint提供获取采集数据的查询功能。如下  
![image](https://github.com/tsungtao0311/Kubeflow-Operations-Guide-Chinese-Version-by-Tsungtao/assets/60370988/a56d0310-f53e-42b6-869e-3dcd87636742)
  
#### hyperparameter tuning  
超参数调优涉及到超参数的搜索空间以及在搜索空间中找到最优解集，以便之后为训练机器学习模型提供帮助。一般情况下，需要数据专家对超参数进行各种组合之后训练模型，目的是找到最优模型参数组合。  
在kubeflow实现超参数搜索的工具是Katib。Katib原来是Google内部的一个叫Vizier的工具，用来探知机器学习框架的不可知性。它允许我们在大量超参数上进心测试评估。目前，Katib也已经支持随机搜索空间，网格搜索，还有其他算法。  
#### Pipelines  
Kubeflow Pipelines使我们可以构建机器学习workflow，同时在Kuberenetes上以容器的形式把机器学习workflow以一个逻辑单元部署在kubeflow上。  
机器学习通常并不是单一的Python脚本或Jupyter Notebook Job。  
![image](https://github.com/tsungtao0311/Kubeflow-Operations-Guide-Chinese-Version-by-Tsungtao/assets/60370988/d6d8f573-38f1-46a9-b661-d0350e565a70)
  
在机器学习系统实践中，许多图中方框的功能都是一些sub-workflow。简单来说，数据采集和特征工程都可以是独立的sub-workflow由不同的Team通过不同的pipeline来实现。又如，模型评估是另一个组件，我们经常在训练结束后所要执行的任务。  
kubeflow pipeline简化了以上提到的各种sub-pipeline在Kubernetes上的编排任务。因此它是机器学习Team能够reconfig和deploy复杂的机器学习Pipeline，加速模型的构建。  
![image](https://github.com/tsungtao0311/Kubeflow-Operations-Guide-Chinese-Version-by-Tsungtao/assets/60370988/124ff690-6132-4f12-ab19-e5b3c6bee7fb)
  
#### Basic Kubeflow Pipeline Concepts  
Kubeflow pipeline是一个有向无环图。Pipeline包括必要的输入数据，以及序列上上一个组件的输入与下一个组件的接口数据的定义。  
Pipeline组件被定义为一个Docker镜像，镜像包含用户代码以及运行需要的必要软件依赖。以下案例我们来看一下：  
![image](https://github.com/tsungtao0311/Kubeflow-Operations-Guide-Chinese-Version-by-Tsungtao/assets/60370988/2d74f3ec-e3fb-4001-b15f-b1b40875c765)
  
如果我们在Pipeline UI中看一下这个流程图，你将看到：  
![image](https://github.com/tsungtao0311/Kubeflow-Operations-Guide-Chinese-Version-by-Tsungtao/assets/60370988/0654f07c-3b2f-4478-8093-a9f1900a7118)
  
Kubeflow Pipeline UI允许我们进一步定义在每次运行时的输入参数。Pipeline的保存结果包含Confusion Matrix（混淆矩阵）和Receiver operating charactoeristics ROC曲线。  
每一次运行pipleline,都将产生和保存metadata和artifacts数据。metadata数据保存在MySQL数据库，artifacts数据保存在MiniIO服务器或云存储系统上。MiniIO和MySQL的后端存储都是kubernetes PV。  
metadata数据允许kubeflow去跟踪特定的流程和Job。artifact数据可以让我们调查独立的Job运行的性能。  
### Machine Learning Model Inference Serving with KFServing  
一旦模型构建完成，需要将其注入到应用程序中使用。Kubeflow提供了多种方法来实现这一目的。方案包括：  
> * KFServing  
> * Seldon Core Serving  
> * Nvidia Triton Inference Serving  
> * TensorFlow Serving  
> * TensorFlow Batch Prediction  
以上不同的选项支持不同的机器学习库，每个库都有它们自己的特征集。每个库都有一个Docke Image镜像可以以Kubernetes Resource的形式运行在kuberenetes上，之后就可以加载相应的框架库支持的模型了。  
KFServing的设计思想是，model serving可以使用标准的操作在不同的框架下工作。对Model Serving系统的需求是，能够较为方便的运行在已有的Kuberenetes和Istio系统栈上，能够提供模型的可解释性，推理图操作，和其他模型的管理功能。  
KFServing核心价值：  
> * 以统一的数据平面和预构建模型服务器来在不同组织间提供模型的标准化  
> * 单一方式部署、监控推理服务/服务器，能够扩展推理工作负载  
> * 能够显著提高数据专家部署产品级模型的效率  
注：什么是Model Inference模型的推理，机器学习模型接受向量化的输入，执行模型逻辑，产生模型的输出，这个输出就是model inference模型的推理。  
一般情况下，特定推理服务器会有一些跟特定框架相关的Features。  
许多Teams，可能会使用多种不同的机器学习框架，这就需要有更多的灵活性让不同框架模型都能够适配于模型推理系统架构。在这种情况下，就需要考虑使用类似KFServing或Seldon COre这样的组件了。  
### Platforms and Clouds  
Kubeflow可以部署在任何可以运行Kubernetes的地方，比如公有云，本地Kubernetes集群，甚至是单节点Kubernetes集群。  
#### Public Clouds  
TBD  
#### Managed kubernetes in the cloud  
TBD  
#### On-Premise  
在On-premise上部署kubeflow与在公有云上是需要根据具体需求具体分析的。因为on-premise集群的使用不按使用时间计费，但是本地资源扩容是个收到限制的。之后本书将对比不同场景下需要使用on-premise还是On-cloud。  
#### Local  
这种就是在桌面电脑或单击服务器上，采用baremetal或VM的方式部署运行kubeflow,目的是进行简单的开发，验证和评估。一般典型的场景是，kubernetes采用minikube来部署，之后在部署kubeflow,一般12G内存，4CPU资源分配给minikube就够了，这是最小化验证环境的速度解决方案。  
## Summary  
TBD  
  

***
  
# CHAPTER - 2 Kubeflow Architecture and Best Practices  
本章将介绍kubeflow的最佳实践，包括kubeflow在特定平台上的安装，在KFServing上部署模型。以此来更好的理解整个系统。  
## Kubeflow Architecture Overview  
![image](https://github.com/tsungtao0311/Kubeflow-Operations-Guide-Chinese-Version-by-Tsungtao/assets/60370988/2b64b649-9690-4fa7-accb-e952f21741a8)
  
从以上图中可以看到Kubeflow的整体架构。图中展示了User用户通过Kubeflow CLI或kubectl工具从请求kubeflow组件到操作kubeflow系统的流程。  
我们通过机器学习workflow创建的Job或Job序列去构建机器学习Model，而workflow本身是由kubeflow来建立的。一个Job的定义，我们认为是一系列pipeline Connected Jobs中的一个，或是单一Jupyter Notebook或是单一Python Script。一个Job也可以是运行在POD容器中的一个Python脚本。  
一些组件并没有在这里列出来，但是也会被Kubeflow底层所使用，比如Istio、Argo、Promethus等。Istio用来保证在kubeflow不同组件间提供网络endpoint的RBAC，以及交互的security。Argo为kubeflow提供CICD的类似功能。Promethus提供组件的监控，以及event事件的查询功能。  
Kubeflow是由服务网格中多个独立的组件构成的，提供全面的机器学习平台服务。IStio其中帮助支持Kubeflow分布式微服务架构的操作，如安全交互、服务发现、负载均衡、失败恢复、Metrics、和监控功能。  
操作kubeflow集群的基础是对资源的访问控制。kubeflow构建在kubernetes和Istio的安全基础框架之上，如下图：  
![image](https://github.com/tsungtao0311/Kubeflow-Operations-Guide-Chinese-Version-by-Tsungtao/assets/60370988/445716f7-d13b-4270-bd70-a5ef035b98ae)
  
### Kubeflow and Kubernetes  
第一章中，我们了解到kubeflow架构如何解决在机器学习平台层面不使用kubernetes API来解决问题。kubeflow架构和组件在kubernetes之上与管理交互的Istio一起协同工作去操作kubeflow系统。  
开源kubeflow项目中会附带一些安装脚本，将用于在特定云厂商环境上创建一套新的Kubernetes集群。其他的场景下，安装脚本仅仅将Kubeflow部署于已有的Kubernetes集群上。一些场景下，Kubeflow 允许kubernetes资源的动态分配（GCP、GPU Pools）。大多数On-premise环境上，Kubernetes的worker数量会是固定的非动态的。  
kubeflow会利用底层的kuberentesAPI 完成容器的编排功能。kubeflow专注于机器学习任务的操作，而kubernetes将着眼于安全、可扩展性、高可靠性等机器学习不关注的任务上。  
### Ways to Run a Job on Kubeflow  
有三种运行机器学习Job的方法：  
**CLI**  
> 通过kubectl，可以运行包含Python脚本的容器，其中的脚本可以写回metadata数据到kubeflow系统  
**Pipelines**  
> 通过kubeflow Pipelines，可以在文件中或UI构建操作流程的DAG有向无环图，去调度编排在kubeflow上的Jobs  
**Notebooks**  
> 通过notebooks组件，可以创建一个notebook服务器用来运行notebooks。在同一个notebook服务器上，可以同时运行不同code的notebook。  
### Machine Learning Metadata Service  
在kubeflow上的机器学习workflow/Job的metadata都会被采集存储到Metadata Service中。metadata service的后端是MySQL数据库。  
保存的metadata数据允许kubeflow跟踪特定的实验过程和Jobs，而artifacts可以让我们能够了解performance的信息。  
kubeflow中，meatadata信息包括：  
> * Executions  
> * Models  
> * Datasets  
单独来说，在kubeflow中，artifacts指的是pipeline packages、view试图、large-scale Metrics。  
kubeflow UI允许我们在每次运行Job时，可以定义不同的input。同时输出包含confusiton matrix(混淆矩阵)和ROC曲线图。  
kubeflow pipeline 每次运行都保存metadata和artifacts数据。从pipeline来的metadata都是被保存到kubeflow 机器学习Metadata Service。  
### Artifact Storage  
artifacts指的是pipeline packages、view试图、large-scale Metrics（时间序列）。存储到Artifact storage的artifact数据与metadata有所不同，会被存储到MinIO或Cloud存储中。  
### Istio Operations in Kubeflow  
Istio是kubeflow的基础功能的一部分，实现服务到服务之间的交互安全，采用了高级别的认证授权机制。  
同时kubeflow也在policy layer规则策略层采用Istio，用于支持quotas配额和访问控制。Istio也为automatic logs、metrics、和网络流量跟踪，提供ingress和egress。  
从图2-2中可以看到，用户的request是如何与不同的安全和Istio组件交互的，以及用户与Kubeflow服务的交互流程。（1）用户的request首先被认证Proxy截获，同时与鉴权系统交互（比如Auth Provider，IAM On AWS，或Active Directory和LDAP on-premise等），一旦用户完成认证（2），user request将发往Istio Gateway。如果user request没有携带Json Web Token（JWT），将会被重定向到Open ID Connect （OIDC） provider 帮助添加JWT到请求。  
重定向可能发生在多个地方。一种方式，JWT可以在到达Istio Gateway之前添加，这种Case前提是Kubeflow采用了类似Identity-Aware Proxy（IAP）。在IAP中，user request会经过Goole Cloud Load Balancer（GCLB），GCLB将从定向该request使用户可以登录。Cookie将缓存在Client端，并附加给之后的子request中。之后的子请求都将被GCLB自动添加JWT。  
另一种Kubeflow架构（with Dex），IStio被配置为重定向不带JWT的request，发往类似Dex的鉴权服务。  
Istio Gateway将JWT header token添加进request中。需要注意的是，所有相关的user request经过service mesh的时候都需要携带这个JWT header token。  
Istio Gateway填Jwt token到请求后，之后的request都要经过Istio RBAC的检查，用于验证在给定namespace下的访问权限等。如果RBAC是DENY,则该request会被返回error response。  
如果RBAC的返回是allow,该请求之后会被发往对应的controller控制器，2-2图中，request被送往notebook controller控制器。  
目标controller将通过Kubernetes的RBAC验证授权级别，之后在指定的namespace中创建资源。在2-2图中，notebook控制器会在Namespace中创建notebook POD。  
user之后的其他相关操作都会经过以上的步骤。在kubeflow 1.0中，profiles控制器用来管理profiles的创建，之后会详细介绍。profiles控制器也对profile应用适当的Istio策略。  
#### Istio and KFServing  
第一章中介绍了KFServing，它也使用Istio作为管理模型的基础组建。  
下图介绍KFServing和IStio  
![image](https://github.com/tsungtao0311/Kubeflow-Operations-Guide-Chinese-Version-by-Tsungtao/assets/60370988/f369e244-d8b4-463d-b6ab-0b61333b7b36)
  
kubeflow使用IStio的特定场景：  
> * 通过认证和授权实现Kubeflow中服务与服务交互的安全功能  
> * traffic的自动metrics,追踪traces，logs日志  
在第8章，将进一步了解KFServing，以及scale out扩容推理服务。在这样的Case下，如服务通过统一的endpoint对外提供服务，后端的服务器需要扩展更多，那么service mesh就值得关注了。这组微服务需要被统一机制的安全保证，被监控，被链接访问。在这种场景下，Istio对我们来说就很重要了。  
### Kubeflow Multitenancy Architecture  
这个多租户的概念可以这样理解，多用户可以共享使用同一套kubeflow，或者在同一套kubernetes集群上能够部署多套kubeflow。  
如果出去安全考虑，需要绝对的隔离机制，我们需要在独立的namespace中部署独立的kubeflow。为了便于实现多租户场景，Users将使用他们自己的namespace，并在此namespace下部署Pods、SVC、deployments和Jobs等。Control plane 安全机制将在namespace级别提供支持。  
Multitenancy允许我们在同一套集群上共享资源，同时允许多用户通过合理的调度来访问集群。相比独自占用计算资源的场景来说，多租户资源的机制会有一定的额外性能管理开销。下面来看一下多租户的优点：  
### Multitenancy and Isolation   
multitenancy的其他属性：  
> * 隔离用户的存储和workload  
> * LB负载均衡  
> * 用户共享单一的机器资源  
建立共享的kubernetes集群的好处：  
> * 资源调度  
> * 与Kerberos和Active Directory的安全集成  
> * 支持GPU  
> * 更有效的使用昂贵资源   
> * node-level用户访问权限，使Jobs有更高的执行权限  
### Multiuser Architecture  
kubeflow由许多web应用构成，比如kubeflow dashboard、Jupyter Notebook、Pipeline UI等，同时也有多个API（pipeline和Katib API），用户可以在本地机器上远程访问。为了提供安全，多用户部署，必须先要解决两个问题：  
> * 我们必须检验用户身份  
> * 必须基于授权级别限制用户访问kubeflow和服务。  
同时，多用户架构的目标是，让用户使用相同的身份和RBAC可以访问Web应用的同时，也可以通过kubectl 访问API等。  
Kubeflow采用的插件架构来解决认证授权的问题，让系统集成其他solution更加方便。  
kubeflow集群有两个用户访问路线：  
> * kubeflow核心Dashboard  
> * kubectl CLI   
dashboard允许通过UI的方式访问kubeflow的各种工具。kubectl通过命令行的方式访问KubernetesAPI与kubeflow进行工作。  
kubectl的认证授权通过kuberenetes API 实现的。browser访问的授权一般通过代理（Istio Gateway,Google Cloud IAP）获取JWT token，并注入到HTTP header中。  
### Multiuser Authorization Flow  
kubeflow 1.0，Web应用的授权依旧采用kubernetes RBAC。  
kubeflow使用SubjectAccessReview API 去请求Kubernetes RBAC授权，从而检查User是否有权限执行某些操作而不用考虑当前使用的授权模式。一旦检查通过，请求将通过Web应用凭证来创建。  
其他的Web应用授权可以通过Kubernetes impersonation,使用impersonation Header的方法。这种Case下，检查将通过在impersonated identity上的kubernetes API完成。这种方法仅使用一个request,它将通过所有的Kubernetes授权，因为一部分检查并不适用SubjectAccessReview API 方法。  
### Kubeflow Profiles  
kubeflow中的multitenancy是基于用户namespace实现的，使用kubernetes RBAC策略进行访问权限管理。Profiles管理用户以及他们访问特定资源的权限，Binding管理着哪些用户可以修改namespace。  
kubeflow profile自定义资源为用户控制所有的策略、Roles、和bindings，并保持一致性。有些时候，你希望管理Kubernetes以外的资源或策略，kubeflow则提供了插件接口来满足该需求。一个kubeflow的profile拥有一个同名的kubernetes namespace，及其与其关联的kubernetes资源。  
