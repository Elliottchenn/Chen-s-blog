# swin transformer的疑惑

被要求了解swin transformer相关知识，先是简单看了一下水论文的程序猿的transformer理论讲解，可以讲的很凝练通透，在此之后就开始读swin 的论文，发现swin transformer是以vit为基础的，然后又去了解了vision transformer。

transformer框架是基于自然语言处理领域提出的，其核心的自注意力机制很难不被想到移用到cv领域，而对此初步尝试的模型vit便是基于patch作为token，将图像简单的划分为数个patch然后作为nlp的token，通过展平patch的像素点和rgb通道扩充维度，这样的尝试显然是有效的，但对于一张大分辨率图像来说，向量数过大必然造成计算困难，于是想到类似卷积的方法进行下采样。形成层次采样的架构

![img](https://i-blog.csdnimg.cn/blog_migrate/2caf18bd1e2e15c320dfece80d44e00b.png)

对比之下，先对图像划分窗口，对每个窗口单独使用自注意力机制，这一步是大大减少计算量的关键步骤，而后通过类似卷积的下采样（patch merging）缩小特征图大小，再反复步骤最后得到想要结果，我认为这一步是减小计算量的核心。

然而只对窗口采用自注意力机制必然会造成信息孤岛的情况，相同窗口之间无法获取信息，因而提出shifted windows的策略，即对窗口进行右下角移动使得窗口的结构与相邻窗口打通。

## 1.shifted windows+patch merging实现精准下采样提取特征

看到这里我一直很困惑，简单地移动一步也只是对窗口内的信息进行局部放大，本质上还是无法获取全局信息，于是问ai，ai回答说是一步步下采样后就可以获取全局信息，由此我再提出第二个疑问：既然全局信息是由下采样完成的，那提出siwn机制的意义显得不大，毕竟他只是扩大部分信息，最后的全部信息还是通过下采样后得到的全局图进行自注意力完成的。

后面不停追问下，实则不然，解决这个问题的关键不是简单的移动窗口或下采样，而是移动窗口＋下采样，只有两种机制**组合起来才有效**，在patch merging后合并的是相邻窗口，而在合并相邻窗口前进行相邻窗口attetnion，就会提取合并前的原始信息，如果只是简单的下采样后attention 那么这一步将会损失原始的关键信息，因此移动窗口在patch merging之前进行是为了打配合，这样可以同时摄取原始信息后合并得到新的特征，既能减少计算量又不会丢失关键信息。

## 2.patch 与windows的关系

前期一直绕晕的另一个点是没有理清像素点、patch和windows的关系，先看整体流程图

![img](https://i-blog.csdnimg.cn/blog_migrate/a4f797e311d6c1f3f8642dacce656932.png)

我一度以为patch partition和后续的patch merging只是通道数改变的区别，实则完全不同，前者是划分patch，后者是合并patch，或者说划分旧的window组成新的patch。

 ![image-20251014124127186](C:\Users\28705\AppData\Roaming\Typora\typora-user-images\image-20251014124127186.png)

在partition时还没有window的概念，在每一个patch的范围内展平像素点得到一个多维向量，从此以后**每个平面像素点不再代表像素点，而代表patch，一个多维向量**。

![image-20251014124815466](C:\Users\28705\AppData\Roaming\Typora\typora-user-images\image-20251014124815466.png)

而在merging步时同样需要完成类似展平的步骤，但这一步展平的不是像素点，而是**patch**，并且以2×2的**合并块**（图中写的是划分块，现在觉得叫合并块更合理）为单位，将合并块内的四个patch展平以及后续的压缩通道处理得到一个patch，此时原来相邻的四个合并块会在下一步merging时变成一个新的合并块。



[^]: 而实际上上述过程都和移动窗口没有关系，移动窗口是做自注意力机制机制中的单位

