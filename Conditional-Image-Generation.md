<p align="center">
<img src="https://user-images.githubusercontent.com/41332813/187072216-de9bf672-aab7-4967-9c92-c92bed32189c.jpg" alt="CGAN" width="600"/>
</p>
<p align="center"> Overview of a Conditional GAN </p>


Image Generation is a task of Computer Vision that has been long researched in the literature. Studies leverage Generative Adversarial Networks (GANs) [[1]](#1), which using only a random noise vector as input can produce synthetic images. Recent models [[2]](#2) are able to generate images that are indistinguishable from real ones, even in complex datasets such as ImageNet [[3]](#3). Although this is an interesting task, a more practical one, and also more complex, is the task of Conditional Image Generation. It refers to the task of Computer Vision, in which a generative model is used to synthesize realistic-looking images based on input conditions. The conditions could be attributes, text descriptions, or class labels, among others. Recent advances in this topic present models [[4]](#4)[[5]](#5) that are able to generate high-quality and high-fidelity images, but at the expense of millions of parameters that require substantial computational resources.


**References**

<a id="1">[1]</a> Goodfellow, Ian, et al. "Generative adversarial nets." Advances in neural information processing systems 27 (2014).

<a id="2">[2]</a> Sauer, Axel, Katja Schwarz, and Andreas Geiger. "Stylegan-xl: Scaling stylegan to large diverse datasets." arXiv preprint arXiv:2202.00273 1 (2022).

<a id="3">[3]</a> J. Deng, W. Dong, R. Socher, L.-J. Li, K. Li and L. Fei-Fei, ImageNet: A Large-Scale Hierarchical Image Database. IEEE Computer Vision and Pattern Recognition (CVPR), 2009.

<a id="4">[4]</a> Kang, Minguk, et al. "Rebooting acgan: Auxiliary classifier gans with stable training." Advances in Neural Information Processing Systems 34 (2021): 23505-23518.

<a id="5">[5]</a> Brock, Andrew, Jeff Donahue, and Karen Simonyan. "Large scale GAN training for high fidelity natural image synthesis." arXiv preprint arXiv:1809.11096 (2018).