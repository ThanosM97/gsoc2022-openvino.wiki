Training a GAN from scratch is an intricate procedure [[1]](#1), especially on complex datasets. In addition, the current state of the art models [[2]](#2)[[3]](#3) showcase a trend of scaling up to achieve better performance. So the question is whether or not it is possible to generate quality images using a smaller model. In Romero *et al.* (2014), the authors propose a Knowledge Distillation framework for network compression. In this framework the knowledge of a pre-trained teacher network (big model) is used to train a student network (small model), which is then able to achieve comparable results with the former’s, while requiring significantly fewer parameters. In Chang *et al.* (2020) [[5]](#5), the authors adopted this framework and proposed a black-box knowledge distillation method designed for GANs (Figure REF). Their proposed model, TinyGAN, successfully distils BigGAN, by achieving competitive performance, while reducing the number of parameters by a factor of 16.


<p align="center">
<img src="https://user-images.githubusercontent.com/41332813/178452693-4840094b-43cc-4e1f-a96e-eff92c7bf416.png" alt="KD:TinyGAN" width="600"/>
</p>
<p align="center"> Illustration of the proposed pipeline and the distillation objectives in Chang et al. (2020) <a href="#5">[5]</a>. </p>


**References**

<a id="1">[1]</a> Salimans, Tim, et al. "Improved techniques for training gans." Advances in neural information processing systems 29 (2016).

<a id="2">[2]</a> J. Deng, W. Dong, R. Socher, L.-J. Li, K. Li and L. Fei-Fei, ImageNet: A Large-Scale Hierarchical Image Database. IEEE Computer Vision and Pattern Recognition (CVPR), 2009

<a id="3">[3]</a> Kang, Minguk, et al. "Rebooting acgan: Auxiliary classifier gans with stable training." Advances in Neural Information Processing Systems 34 (2021): 23505-23518.

<a id="4">[4]</a> Romero, Adriana, et al. "Fitnets: Hints for thin deep nets." arXiv preprint arXiv:1412.6550 (2014).

<a id="5">[5]</a> Chang, Ting-Yun, and Chi-Jen Lu. "Tinygan: Distilling biggan for conditional image generation." Proceedings of the Asian Conference on Computer Vision. 2020.