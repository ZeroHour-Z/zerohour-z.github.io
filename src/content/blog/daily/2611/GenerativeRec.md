---
title: "Generative Recommendationn"
publishDate: 2026-11-11
description: "Generative Recommendation 合辑"
tags:
  - daily
  - generative recommendation
  - llm
---

## Generative Recommendation 合辑

### OpenOneRec

https://arxiv.org/pdf/2512.24762

#### Motivation

![motivation](openonerec-technical-report/fig-01-clean.png)

- OneRec 只吃快手的推荐数据，与 LLM 的预训练数据接不上，享受不到 LLM 的 scaling，同时只能做推荐，听不懂自然语言，也不能解释为什么推荐，也不具备 LLM 通用能力
- 把 SID 对齐进 LLM 的工作（LC-Rec，OneRec-Think），下游任务单一，训完模型通用能力忘的很严重
- 没有能同时考推荐、通用能力和指令的 benchmark

- 做一个推荐的 foundation model，既能做 next-item 推荐，又能听懂自然语言具备通用 LLM能力。能解释为什么推荐，也具备 LLM 原本的数学和代码能力，再做个对应的 benchmark。

#### Method

![frame](openonerec-technical-report/fig-02.png)

1. **上方 itemic tokenizer（RQ-Kmeans）**。每个视频用 Qwen3-Embedding-8B 把视频的文本描述编成一个 4096 维向量，逐层做 k-means，每层 8192 个中心，最后变成三个橙色的 itemic token。只需要 3*8192=24576 个 emb。TIGER 用的 RQ-VAE 需要训一个编码器，每层 256 个 code 也少一点，碰撞的时候加第四层去重。k-means 不训练，8192 个 code，碰撞直接不去重，最后选热门的
2. **扩词表**。24576 个 emb 再加 <|sid_begin|> 和 <|sid_end|> 两个 emb，一共新加 24578 个 emb。新的 emb 初始化按旧的 emb 的均值和协方差做多元正态采样，直接 `model.resize_token_embeddings(...)` ，这样不会因为随机初始化跟原来差太多
3. **Qwen3 主干**。从已经做完指令微调和 RL 的 Qwen3 checkpoint 起步。结构完全不动，8B 是 36 层、hidden 4096、GQA（32 个 query 头、8 个 KV 头

#### Training

![training](openonerec-technical-report/fig-06-full.png)

![distillation](openonerec-technical-report/fig-07.png)

1. 预训练第一阶段：只训新的 emb，就是 itemic token，NTP 损失
2. 预训练第二阶段：所有参数解冻一起训。数据上，通用 62%，推荐 38%，NTP 损失	
3. 后训练 SFT：推理 65%，推荐 35%
4. 后训练蒸馏：
5. 后训练 RL：

### OMEGA: Collaborative Memory Augmentation for Generative Recommendation

https://arxiv.org/pdf/2608.01315

#### Motivation

- 生成式推荐模型，预测下一个物品时只看当前用户自己的序列，协同信息只靠模型本身记住
- 借鉴 LLM 的 in-context learning，在生成之前，先把兴趣相似的其他用户的行为当作上下文交给模型
- 难点在于检索要能对各种用户都检索得准，把记忆接进现有模型的方式要高效，不能拖慢推理

> 其实感觉生成式的话有的不训大模型，也不微调也直接拿来用，然后加 ICL 或者是直接提示词；有的训模型，包括全参数重训练或者是 PEFT 或者是指令微调。这篇就在后者基础上也上 ICL 吧。

#### Method

![frame](omega-2608.01315/omega_model.png)

1. 潜在上下文压缩（Latent Context Compression，离线）
    - 把所有用户的训练序列切成前缀目标对
    - 每个前缀先转成 SID token 序列，前面拼上 query token，然后过一遍生成式推荐的 encoder
    - 只取 query token 那 C 个位置的输出存进Global Collaborative Memory
    - 训练压缩模型时，decoder 只能看到这 C 个向量，所以它们被迫去概括整个前缀

2. 目标感知检索（Target-Aware Retrieval）
    - 有一个独立的小 HSTU 做检索器
    - 检索打分是 $(1-\alpha)\cos(o^q,o^c)+\alpha\cos(o^q,e_{t+1})$
    - 作用一是作为 “Index” 选出 top-K 条记忆，二是走 “Gating” 那条线，变成系数乘到记忆上

3. 上下文感知融合（Context-Aware Memory Integration，在线）
    - 当前用户的序列照常过 encoder，得到 Q。
    - 然后 Attention，门控后的 K 条记忆作为 K 和 V
    - 输出长度和 Q 一样，所以后面的 decoder 不用改，照常生成 4 个 token 的 SID

### MiniOneRec

https://arxiv.org/pdf/2510.24431

> 照着 OneRec 来的，因为当时还没有 OpenOneRec。个人感觉 OpenOneRec 看起来更优雅一点，毕竟保留了大模型的能力。但是 MiniOneRec 方便复现

#### Motivation

- 解决了一个问题：OneRec 在公开数据集上 scaling 还好不好使？传统推荐参数都在 emb 表里，scale 不起来，但是 sid 了之后进入 transformer 了，就能 scale 了

#### Method

#### Idea

alignment 感觉作用不大

-------

### Decision-Oriented Recommendation Reranking: An Empirical Study of Its Promise and Limitations

https://arxiv.org/abs/2609.40241

建模重排：交互历史的文本描述作为状态，召回阶段的样本用 jev 输出候选概率

推理延迟与效果处于传统模型与大模型之间，小规模还行

### JevRec: Linguistic Encoding with Jev-like Decision Modeling for LLM-based Generative Recommendation

https://arxiv.org/pdf/2610.36937

这个有点意思

#### Motivation

![motivation](JevRec/motivation.png)

(a). 定长 sid 不好。
(b). 自然语言变长

#### Method

![frame](JevRec/frame.png)

1. Linguistic Encoding: 把物品文本变成与频次挂钩的变长 SID 
    - 先用共享的语义码本编码
    - 再根据交互频次决定保留多长的语言前缀  
    - 剪完了相同前缀会有碰撞，处理碰撞最后加一个 token

2. Decision Modeling: 模型是怎么定长度的
    - 输入用户历史：每个商品的 sid 前面都会贴一个紫色长度标签，告诉模型后面跟着的这个商品 sid 长度
    - 编码解码，decoder 输入 [START] 和长度提示 L
    - Length head 是类似 jev 模型的决策头来预测长度是3或4或5的概率
    - Content head 三种长度并行预测
    - Quota-based selection 是按照 Length head 输出的概率比例保留不同长度物品

 ### Jev-GR: Autoregressive Semantic ID Prediction with a Decision LLM for Generative Recommendation

 https://arxiv.org/pdf/2611.41084

 直接用决策大模型本身来做自回归语义 ID 预测

#### Motivation

1. 语义 ID 的相似不一定是用户的真实下一步需求，比如内容相似其实是共享前缀，但是实际可能是功能互补，也就是仅仅是寓意相似

2. jev 打分方式是把每个候选项分别拼接到上下文后面，逐个跑前向传播，再从候选专属状态里读出标量分数，在sid预测每一步都要把当前层所有合法子节点分别送进 llm 算一遍，开销太大了

----

### What Makes a Good Semantic ID for Generative Recommendation? A Reproducibility Study

https://arxiv.org/pdf/2609.24430

#### Motivation

![motivation](sid-repro/fig-01.png)

- TIGER 用 RQ-VAE 做 SID，生成的时候一个 token 一个 token 自回归。RPG 换成 OPQ，SID 做得很长，预测的时候又改成并行了。那 RPG 效果好，到底是 SID 做得好，还是并行预测好？
- 看图里两条绿色的线，RPG 和 DiffGRM 都用 OPQ，在 Video Games 上一个最高一个最低。光看用了什么量化方法也看不出来
- 干脆都接到 TIGER 上，只换 SID。看码本用得越均匀是不是越好，SID 做多长合适，量化完了原来相似的 item 还相不相似

#### Method

1. **怎么单独比 SID**
    - 先按各篇论文自己的 tokenizer 和解码方式复现一遍，就是上面那张图
    - 然后把每个方法做好的 item 到 SID 的映射拿出来。用户历史和 target 都按这套映射换掉，重新训一个 TIGER。比如同一个 item 在两套 SID 里分别是 `[7,3,1]` 和 `[2,5,8]`，那它在输入和输出里都得一起换
    - 推理的时候统一做前缀树约束。已经生成了 `[7,3]`，下一步只能选物品库里接在 `[7,3]` 后面的 token。最后去掉历史里出现过的 item，不够 K 个用热门的补

2. **码本利用率**

    ![codebook](sid-repro/fig-03.png)

    - TIGER、RQ-Kmeans、LETTER 开和不开 diversity loss，一共四组，都是 3 层，每层 256 个 code
    - 左图看第一层每个 code 分到了多少 item，分得越均匀归一化熵越接近 1。第二三层大家都接近 1 了，主要看第一层
    - 右图看 NDCG@10，每个数据集最好的那个记成 1。看 VG 那一列，LETTER 加了 diversity loss，左图从红点到了绿点，码本确实用得更均匀了，右图反而掉了

3. **SID 做多长**
    - RQ-VAE 和 RQ-Kmeans 每多做一层，就把前面没表示完的残差再量化一次。OPQ 是把 emb 旋转后切成几份，每份分别量化，切几份就有几个 token
    - 三种都试了 2、3、4、6、8、12、16 个 token。SID 长了碰撞会少一点，但放到 TIGER 里，原来生成 3 步就能拿到一个 item，现在得连续生成对 16 步

4. **SID 有没有保留原来 emb 的语义**

    ![neighbors](sid-repro/fig-07.png)

    - 黑色五角星是同一个 item，先拿文本 emb 算 cosine 找 top-20，红色三角。再拿 SID 找一次 top-20，蓝色圆点。两边都有的是紫色菱形
    - SID 怎么算相似？RQ-Kmeans 看有几位公共前缀，OPQ 看对应位置有几位不同。比如 `[1,2,3]` 和 `[4,2,3]`，按前缀算第一位就分开了，按 OPQ 算只差了一位
    - Jaccard 看两边找回来的是不是同一批 item，RBO 更看重排在前面的几个。把原来的 20 个邻居倒过来排，Jaccard 还是 1，RBO 就掉了

码本利用率高，推荐效果不一定好
RQ 系列总体偏好较短的 SID
OPQ 适合稍长的 SID，6 个 token 时达到最优
SID 太长虽然能减少碰撞，但增加了自回归生成的难度
- OPQ 的 Jaccard 最高，原始 embedding 空间里最相似的那批物品，量化之后保留下来的最多
- RQ-Kmeans 的 RBO 最高，原始 embedding 空间里排在最前面的相似物品，量化之后排序保留得最好

### Better Rankers, Worse Retrievers: The Hidden Cost of RL Post-Training in Generative Recommendation

https://arxiv.org/pdf/2611.22838

#### Motivation

![motivation](better-rankers-worse-retrievers/fig-02.png)

- 生成式做召回，先出几百个 item，后面还要过精排。第三行直接端到端生成
- MiniOneRec 做完 GRPO，Hit@10 涨了，Hit@500 反而掉了。右边绿色的星星往前挪了，红色的直接掉出候选集了

#### Method

![rollout](better-rankers-worse-retrievers/fig-03.png)

1. **MiniOneRec 的 GRPO 怎么给 reward**
    - Qwen2.5-1.5B-Instruct 做完 SFT，输入用户历史的 SID，beam search 出 16 个 item，作为一组 rollout。每个 item 是 3 个 token，每层 256 个 code
    - 左图用户买了打印机，下一单买了彩墨。彩墨给 1，黑墨、打印纸、相纸都给负的，排得越靠前罚得越重。组内做完标准化，1 个正 advantage，剩下 15 个都是负的
    - **如果彩墨没在这 16 个里面，整组 reward 全是 0**，这条样本就没有策略梯度了

2. **黑墨是怎么掉出 top-500 的**
    - 固定黑墨这个 item，看它在所有用户的 rollout 里拿了多少次正的、多少次负的。作者先给 SFT 模型生成的每组候选算 advantage，按 item 加起来，叫 rollout record
    - 黑墨和打印机很搭，很容易进买过打印机的人的 top-16。但有人下一单买纸，有人买彩墨，只要买的东西也进了这组，黑墨就要跟着挨罚。模型参数和 SID 的 emb 又是所有用户共用的，别的相似用户这边黑墨的分也可能跟着降
    - 右图这个用户下一单真买了黑墨，但黑墨本来就排在 16 名外面，这条样本自己又没梯度。反倒是长尾夹、标签纸很少进别人的 top-16，没怎么被罚，慢慢就排到黑墨前面去了

> 假如模型只是把更多概率给了头部，后面所有 item 的概率等比例缩小，排名其实不变。问题在于黑墨被罚了很多次，长尾夹没被罚。

![frame](better-rankers-worse-retrievers/fig-05.png)

3. **Out-of-Rollout Anchoring**
    - 虚线上面 16 个照常做 GRPO。下面额外找 16 个不在 rollout 里的 item，也就是橙框。8 个跟上面某个 item 前两个 token 一样，另外 8 个共享第一个 token，每步重新抽
    - 比如上面有 `[7,3,1]`，下面就可以抽 `[7,3,9]` 和 `[7,8,4]`。全库随机抽的话，大概率抽不到跟这次推荐有关的东西
    - 同一段用户历史，拿冻结的 SFT 和正在训的模型分别给这 16 个 item 打分。每个 item 的 3 个 token 的 log prob 加起来，**只在下面这 16 个 item 里做 softmax**，得到 $q_0$ 和 $q_\theta$
    - loss 就是 $L_{\mathrm{GRPO}} + 0.1\,D_{\mathrm{KL}}(q_0 \Vert q_\theta)$。哪怕上面 16 个没中 target，下面这个 KL 也照样能算

### Understanding Generative Recommendation with Semantic IDs from a Model-scaling View

https://arxiv.org/pdf/2509.25522

#### Motivation

![motivation](sid-scaling/fig-01.png)

- 左边 TIGER 这类方法其实用了两次模型。前面的 LLM 读商品描述，过 RQ-VAE 得到 SID。后面的推荐模型（RS）只看用户交互过的 SID，预测下一个 SID
- 把前面提取 emb 的 LLM 从 77M 换到 11B，最后交给推荐模型的还是 3 个 token，前面多学到的语义能传过去多少也有限制。反过来 SID 不变，只把后面的 Transformer 做大，也有限
- 右边把商品描述按交互顺序拼起来给 LLM，直接生成下一个商品的标题。这样 scale 起来，LLM 原来就懂的商品语义有作用，另外从交互序列里学到的协同信息也有作用

#### Method

1. **先把左边三个模块分开 scale**
    - 推荐模型。固定 Flan-T5-Large 提取 emb，RQ-VAE 做 3 层，每层 256 个 code。后面从头训的 Transformer 从 0.3M 做到 3.1B，也试了给 Qwen3 扩词表预测 SID。在这三个 Amazon 数据集上，Transformer 到 13M 左右再往上加，收益就很小了
    - 文本 encoder。Flan-T5 从 77M 换到 11B，每次重新做 SID，再训推荐模型，效果也没怎么涨
    - RQ-VAE。那是不是 3 个 token 不够用？固定每层 256 个 code 加层数，或者固定 3 层加每层的 code 数。两种都试了，还是没解决后面模型做大了不涨的问题

2. **把量化之前的 emb 加回来**

    ![inject semantic embedding](sid-scaling/fig-13.png)

    - 左边 LLM Encoder 出来的两条线。下面照常走 RQ-VAE，比如 item 189 编成 `[9,19,76]`，这三个 token 各自查表拿到一个 emb
    - 上面那条线直接拿 Flan-T5-XXL 输出的连续向量，过一个可训练的 MLP 对齐维度，同一个向量分别加到这三个 token 的 emb 上。decoder 还是预测下一个 SID
    - 再做一组，把上面这条线换成在同一批交互序列上训出来的 SASRec item emb。这样就能看额外补一份协同信息和补一份文本语义有什么区别

    ![embedding ablation](sid-scaling/fig-06.png)

    - 纵轴是比原来多出来的 Recall@5。蓝色和绿色加的是 SASRec emb，基本没涨。橙色和红色加的是 LLM emb，三个数据集上都涨了，而且 21M 的红柱子比 13M 的橙柱子高

> 前面把提取 emb 的 LLM 换大，没怎么涨。把这个大模型算出来的 emb 绕过 RQ-VAE 直接给推荐模型就涨了

3. **直接用文本做生成式推荐（Text-based GR）**

    ![frame](sid-scaling/fig-07.png)

    - 把最近最多 20 个 item 的文本描述按顺序拼进 prompt，问用户接下来会买什么。Qwen3 冻结，只训 LoRA，输出下一个商品的标题
    - 标题也能建前缀树。比如库里只有 iPhone 15 和 iPhone 16 两个以 iPhone 开头的标题，已经生成 iPhone 之后，beam search 就只能沿着这两个标题往下走
    - 把 Qwen3 的 0.6B、1.7B、4B、8B、14B 和 LoRA 的 rank 8、16、24、32、40 交叉配置跑，分别看冻结参数量和可训练参数量对 Recall 的影响

4. **怎么判断大一点的 LLM 有没有学到协同信息**
    - 再拿 SASRec 的 item emb 过 MLP，这次是跟对应商品的文本 token emb 拼接起来。把可训练的 LoRA 参数量固定在约 50M，换不同大小的 Qwen3，看加了 SASRec 还能多涨多少
    - 同一个 SASRec 给小模型补得多，给大模型补得少。所以推测：大模型自己已经从交互序列里学到了一部分 SASRec 能提供的信息

### Grounded Token Initialization for New Vocabulary in LMs for Generative Recommendation

https://arxiv.org/pdf/2604.02324v2

#### Motivation

![motivation](gti-2604.02324/fig-02.png)

扩词表新的 emb 怎么初始化？

- 最简单的做法是把原来词表里所有 token 的 emb 求个均值，给每个新 token 都填上这个值。比如两件衣服的 SID 分别是 `[a12,b35,c78,d6]` 和 `[a12,b35,c21,d9]`，后两位明明不一样，刚开始查完表送进 Transformer 的四个向量却完全一样
- 左图 (a)，彩色圆点是原来的词，空心三角是新加的 SID token。直接做推荐 SFT，走下面红色这条线，训完三角还是挤在一起。右上 (b) 把新 token 的 emb 矩阵拿去做 SVD，红线很快掉下去，说明这些向量的差异主要集中在很少几个方向上
- 那能不能在做推荐之前，先让 Qwen 读得懂这些 SID，也能根据商品描述把 SID 写出来？绿线走的就是这一步

#### Method

![frame](gti-2604.02324/fig-01.png)

1. **两套 emb**
   - 商品标题和描述拼起来，过 Qwen3-Embedding-0.6B 得到 1024 维向量。RQ-VAE 做 4 层量化，每层 256 个 code，每个 code 在码本里是 32 维
   - 真正做推荐的是另一个 Qwen3-0.6B。给它扩词表，4 层一共加 4 × 256 = 1024 个 SID token，每个 token 在 Qwen 里要有一个 1024 维的 emb。GTI 要学的是这 1024 行，商品分到哪个 SID 已经定好了

2. **Grounded Token Initialization（GTI）**
   - 图中间下面蓝底。拿每件商品现成的标题、描述和 SID，正反各构造一条指令
   - Text → SID。问「哪件衣服是黑色方领、泡泡袖的连衣裙？」答 `[a12,b35,c78,d6]`
   - SID → Text。问「描述一下 `[a12,b35,c78,d6]` 这件衣服」答「黑色方领泡泡袖连衣裙」

3. **只训新加的 token emb**
   - 用正常的 next token prediction 算 loss，反传的时候给 embedding 矩阵的梯度加一个 mask，原来词表的行乘 0，新加的行乘 1，Transformer 冻住
   - 比如好几件裙子的 SID 都有 `a12`，每件裙子的描述都会给同一行 emb 提供梯度，模型看到的是整串 SID 和整段描述的对应关系
   - 训完保留这几行 emb，走图右边，接着做下游推荐 SFT。推理时照常生成 SID，不需要先把历史里的每件商品翻译成文字

> LC-Rec 也做文本和 SID 的双向对齐。但是 LC-Rec 把对齐任务和推荐任务混着训，GTI 把大模型冻住，单独让这几行新 emb 去适应

