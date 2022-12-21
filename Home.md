### Note:本主页内容主要在知乎上进行更新，未同步更新至github,还请谅解。知乎连接：https://zhuanlan.zhihu.com/p/79680981
Welcome to the pages-for-RL-and-ADP wiki!
### 强化学习/自适应动态规划资料整理 
前言：过去几年学习强化学习（Reinforcement Learning，RL）的过程中，得到不少博客，文章，公开课等的指导，受益良多。现在把自己看过的参考资料（网上能找到的）系统地归纳一下，作为几年来自己学习的一个总结。若能帮助到别人，也是一件好事。以下资料（以强化学习为主，机器学习等为辅）仅小结了强化学习丰富研究内容的冰山一角，仅供参考，欢迎补充。本文为个人总结，主要是以model-free RL方面的研究为主，将会持续更新。

### 1. books for RL and ML

* Richard S. Sutton and Andrew G. Barto 写的[Reinforcement Learning: An Introduction，second edition](http://www.incompleteideas.net/book/the-book.html)，本书全面介绍了强化学习基础。以及[书中实验复现](https://github.com/ShangtongZhang/reinforcement-learning-an-introduction);
* Csaba Szepesvári写的[Algorithms for Reinforcement Learning](https://sites.ualberta.ca/~szepesva/RLBook.html)，适合作为入门以及日常handbook使用;
* Sham M. Kakade 等人的新书稿，尚未完成（目前是2019年10月27日的更新版本）：[Reinforcement Learning: Theory and Algorithms](https://rltheorybook.github.io/)，其内容将会覆盖最近提出的各种重要RL及DRL方法，侧重理论介绍，是本好书。和Kakade发的论文一样，属于精品.
* Stephen Boyd 等人写的[Applied Linear Algebra](https://web.stanford.edu/~boyd/vmls/) 和 [Convex Optimization](https://web.stanford.edu/~boyd/cvxbook/)
* Trevor Hastie等人写的[Statistical Learning with Sparsity:The Lasso and Generalizations](http://web.stanford.edu/~hastie/StatLearnSparsity/index.html); 
* Lan Goodfellow等人写的[Deep Learning](http://www.deeplearningbook.org/)；
* D.P. Bertsekas写过很多关于优化、动态规划和强化学习的书，Nonlinear Programming，Neuro Dynamic Programming，Reinforcement Learning and Optimal Control等都是不错的书。书籍介绍参见作者的[个人主页](http://web.mit.edu/dimitrib/www/books.htm)
* Christopher M. Bishop写的[Pattern Recognition and Machine Learning](https://www.microsoft.com/en-us/research/people/cmbishop/prml-book/) 
* Shai Shalev-Shwartz， Shai Ben-David 的合著，[Understanding Machine Learning: From Theory to Algorithms](https://www.cse.huji.ac.il/~shais/UnderstandingMachineLearning/index.html)
* 周志华等，[《机器学习理论导引》](https://cs.nju.edu.cn/zhouzh/)，又称‘宝箱书’。内容包括1、可学性，2、假设空间复杂度，3、泛化界，4、稳定性，5一致性，6、收敛率，7遗憾界，又称‘七种武器’。

### 2. 综述

* 策略评价算法综述：[Christoph Dann, Gerhard Neumann and Jan Petters, Policy Evaluation with Temporal Differences: A Survey and Comparison，Journal of Machine Learning Research 15 (2014) 809-883](http://jmlr.csail.mit.edu/papers/v15/dann14a.html)，并且在github上有对应的[代码实现](https://github.com/chrodan/tdlearn)。
* AC方法综述：[Ivo Grondman, Lucian Bus¸oniu, Gabriel A. D. Lopes, and Robert Babuˇska,  A Survey of Actor-Critic Reinforcement Learning: Standard and Natural Policy Gradients，IEEE TRANSACTIONS ON SYSTEMS, MAN, AND CYBERNETICS—PART C: APPLICATIONS AND REVIEWS, VOL. 42, NO. 6, NOV 2012.](https://ieeexplore.ieee.org/document/6392457/)
* 深度强化学习综述：[Yuxi Li, Deep Reinforcement Learning: an Overview, arXiv, 26 Nov 2018](https://arxiv.org/abs/1701.07274).
* 批次强化学习中的特征选择与学习：[De-Rong Liu Hong-Liang Li Ding Wang, Feature Selection and Feature Learning for High-dimensional Batch Reinforcemen Learning: A Survey，International Journal of Automation and Computing，12(3), June 2015, 229-242.](https://link.springer.com/article/10.1007/s11633-015-0893-y)
* 连续动作空间策略搜索，[Sigaud, Olivier and Freek Stulp. Policy search in continuous action domains: an overview, Neural Networks , 2018](https://arxiv.org/pdf/1803.04706.pdf)
* 贝叶斯强化学习，[Mohammad Ghavamzadeh, Shie Mannor, Joelle Pineau and Aviv Tamar，Bayesian Reinforcement Learning: A Survey，arXiv, 14 Sep 2016](https://arxiv.org/abs/1609.04436)
* 逆强化学习（inverse RL）:  [Saurabh Arora and Prashant Doshi, A Survey of Inverse Reinforcement Learning: Challenges, Methods and Progress, arXiv, 18 Jun 2018.](https://arxiv.org/abs/1806.06877)

### 3. 课程

* Andrew Ng 在Cousera的[机器学习](https://www.coursera.org/learn/machine-learning)，以及网易云课堂上的[深度学习](https://mooc.study.163.com/smartSpec/detail/1001319001.htm)，他原先在斯坦福大学录的cs229机器学习很经典。
* David Silver的[强化学习](https://www.bilibili.com/video/av24060851)
* Stephen Boyd 的[凸优化](https://www.bilibili.com/video/av8907218/)，[课程主页](https://web.stanford.edu/~boyd/cvxbook/);
* Hung-yi Lee的机器学习：[课程主页](http://speech.ee.ntu.edu.tw/~tlkagk/courses_ML17.html)，[b站机器学习2019视频](https://www.bilibili.com/video/av46561029/)
* Dimitri P. Bertsekas的[强化学习与最优控制](http://web.mit.edu/dimitrib/www/RLbook.html)
* 林田轩的[机器学习基石](https://www.bilibili.com/video/av12463015/)
* 斯坦福大学[cs229机器学习](http://cs229.stanford.edu/syllabus.html)
* 伯克利大学[cs294深度强化学习](https://www.bilibili.com/video/av21501169/),[cs204-112 fal-2018课程主页](http://rail.eecs.berkeley.edu/deeprlcourse-fa18/)
* 伯克利大学[cs287先进机器人](https://people.eecs.berkeley.edu/~pabbeel/cs287-fa15/)

### 4.博客等

* OpenAI 的[Spinning Up in RL](https://spinningup.openai.com/en/latest/index.html), 其内容是从强化学习到深度强化学习的educational resource，内容相当全面，资料涵盖了从基本概念到关键论文再到动手实践方方面面。
* [lilianweng 的博客](https://spinningup.openai.com/en/latest/index.html)内容是对机器学习中重要方法的survey。下面两个是RL方面很好的博客（1）[RL基础](https://lilianweng.github.io/lil-log/2018/02/19/a-long-peek-into-reinforcement-learning.html)；（2）[策略梯度总结](https://lilianweng.github.io/lil-log/2018/04/08/policy-gradient-algorithms.html)
* 张楚珩的知乎专栏[强化学习前沿](https://zhuanlan.zhihu.com/reinforcementlearning)，解读RL重要和前沿论文。
* [田渊栋的知乎专栏](https://zhuanlan.zhihu.com/yuandong)，其内容是研究生活、想法等的分享，对于想要从事研究工作的人很有参考价值.
* [Sébastien Bubeck的博客](https://blogs.princeton.edu/imabandit/author/sebastien-bubeck/)内容是对各种学习、优化算法介绍，链接Sebastien Bubeck
* ECKai 的[多智能体强化学习入门系列](https://zhuanlan.zhihu.com/p/53474965)，梳理清晰，紧抓核心，链接ECKai：多智能体强化学习入门（一）——基础知识与博弈。
* [深度强化学习实验室(DeepRL-Lab)的DRL总结](https://github.com/NeuronDance/DeepRL)， 包括："[1]全面的深度强化学习书籍、资料、综述等学习资源; [2]. 阐述深度强化学习的基本原理、前沿算法、场景应用、竞赛分析、论文分享等专业知识; [3]. 分享最前沿的业界动态和行业发展趋势。[4]. 成为所有深度强化学习领域的研究者与爱好者交流平台"（以上四点，引用自其GitHub主页），支撑团队强大，总结相当全面，可以当DRL日常浏览资料。

### 5. python学习，强化学习代码实现、预训练Agent及工具箱

* [OpenAI baseline](https://github.com/openai/baselines)
* [rllab](https://github.com/rll/rllab)
* [Stable Baselines](https://github.com/Stable-Baselines-Team/stable-baselines)
* [RL Baselines Zoo](https://github.com/araffin/rl-baselines-zoo)
* DQN Adventure: DQN系列，[从DQN到Rainbow](https://github.com/higgsfield/RL-Adventure)
* RL-Adventure-2: [Policy Gradients系列](https://github.com/higgsfield/RL-Adventure-2)
* 策略评价算法系列，[Temporal Difference Learning Algorithms for Policy Evaluation](https://github.com/chrodan/tdlearn)
* [S-RL Toolbox: Reinforcement Learning (RL) and State Representation Learning (SRL) Toolbox for Robotics],(https://github.com/araffin/robotics-rl-srl)
* Petros Christodoulou 的[Deep-Reinforcement-Learning-Algorithms-with-PyTorch](https://github.com/p-christ/Deep-Reinforcement-Learning-Algorithms-with-PyTorch)，囊括了DRL中DQN、DDPG、PPO系列算法的Pytorch实现.
* UC 伯克利大学的Bair研究小组的[并行深度强化学习开源项目 in Pytorch](https://github.com/astooke/rlpyt)，用于解决中小规模的RL问题（例如OpenAI Five 打DOTA，用100个GPU并行训练）,[简介博客](https://bair.berkeley.edu/blog/2019/09/24/rlpyt/).
* 骆昊的[Python-100-Days](https://github.com/jackfrued/Python-100-Days)，学python的好教材.

### 6.个人或研究团队主页

个人：
* [Richard S. Sutton](http://www.incompleteideas.net/)，提出TD等一系列重要算法及RL理论构建.
* [D.P. Bertsekas](http://web.mit.edu/dimitrib/www/home.html)，在动态规划等领域造诣深.
* [David Silver](http://www0.cs.ucl.ac.uk/staff/D.Silver/web/Home.html), 与DeepMind团队一起打造AlphaGO，提出DDPG等一系列重要DeepRL算法.
* [Pieter Abbeel](https://people.eecs.berkeley.edu/~pabbeel/)，RL在机器人控制等的应用.
* [Andrew Ng](https://www.andrewng.org/)，其研究集中于机器学习，深度学习，NLP，机器人控制，和Abbeel一起提出IRL。
* [Shalabh Bhatnagar](https://www.csa.iisc.ac.in/~shalabh/)，提出TD-AC等重要算法，RL理论构建.
* [F.L. Lewis](http://www.uta.edu/utari/acs/)，研究集中在自适应动态规划（近似动态规划）和RL领域.
* [Sergey Levine](https://people.eecs.berkeley.edu/~svlevine/)，RL在机器人控制等的应用.
* [Jan Peters](https://www.ias.informatik.tu-darmstadt.de/Member/JanPeters)，RL理论及在机器人控制中的应用.
* [John N. Tsitsiklis](http://web.mit.edu/jnt/www/home.html)，AC理论的构建者之一.
* [Csaba Szepesvári](https://sites.ualberta.ca/~szepesva/)，RL理论构建，他的书Algorithms for Reinforcement Learning很实用.
* [A-M. Farahmand](http://academic.sologen.net/), 博士期间在阿尔伯塔大学RL研究小组专门研究强化学习正则化理论. 
* [Benjamin Van Roy](https://web.stanford.edu/~bvr/)，His research focuses on the design, analysis, and application of reinforcement learning algorithms，尤其从统计理论角度分析、设计强化学习算法.
* [Ronald Parr](https://users.cs.duke.edu/~parr/)，提出LSPI，[LSPI matlab实现](https://www2.cs.duke.edu/research/AI/LSPI/)，[python实现](https://github.com/rhololkeolke/lspi-python)
* [Bo Liu](http://www.eng.auburn.edu/~bzl0056//), 提出proximal TD，ROTD等.
* [John Schulman](http://joschu.net/)，提出TRPO，PPO.
* [Shane Gu](http://sg717.user.srcf.net/)，其研究集中于Deep RL领域，如将DQN扩展到连续动作空间情形.
* [Matthew W. Hoffman](http://mlg.eng.cam.ac.uk/hoffmanm/).
* [Sham M. Kakade](https://homes.cs.washington.edu/~sham/), 提出Natural Policy Gradient等.
* [Martha White.](http://homes.sice.indiana.edu/martha/research.html)
* [Michael L. Littman](http://cs.brown.edu/~mlittman/).
* [Philip S. Thomas](https://people.cs.umass.edu/~pthomas/)，其研究集中于RL算法的安全性及实用性.
* [Remi Munos](http://researchers.lille.inria.fr/~munos/)
* [Thomas Degris](http://people.bordeaux.inria.fr/degris/index.html)，提出off-policy AC.
* [Shun-ichi Amari](https://dblp.uni-trier.de/pers/hd/a/Amari:Shun=ichi), 提出Natural gradient.

### 7.国外团队：
* [DeepMind](https://deepmind.com/about)
* UC 伯克利大学的[Bair研究小组](https://bair.berkeley.edu/index.html#header)
* [OpenAI](https://openai.com/)
* 强化学习大学（其实是阿尔伯塔大学的称呼）的[RLAI 研究小组](https://spaces.facsci.ualberta.ca/rlai/)
* Yoshua Bengio 领导的[MILA小组](https://mila.quebec/en/)
* 牛津大学WhiRL团队[Whiteson Research Lab](http://whirl.cs.ox.ac.uk/)，他们在IJCAI上发表的 A Survey of RL Informed by Natural Language很有意思，RL+NLP可能是RL下一个突破点。

### 8.具有挑战性的环境及比赛 
* 强化学习泛化性能baseline：[Procgen Benchmark](https://github.com/openai/procgen)
对应比赛[neurips-2020-procgen-competition](https://www.aicrowd.com/challenges/neurips-2020-procgen-competition/)

