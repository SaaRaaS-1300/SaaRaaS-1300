<h1 align="center">👋 Hi, I’m SaaRaaS · 那路</h1>

<p align="center">
  <a href="https://github.com/DenverCoder1/readme-typing-svg">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="./profile-art/welcome-still.svg">
      <img src="./profile-art/welcome.svg" width="435" alt="Welcome to my NEW World">
    </picture>
  </a>
</p>

<div align="center">
  <img src="img/img-1.jpg" width="845" style="background-color: pink; padding: 3px; border-radius: 10px;">
</div>

## 🌠 关于我 · About me

⚙️ **研究方向 · Research**  
我研究自然语言处理的理论基础、安全协议设计，以及**零知识证明**（ZKP）在可验证计算中的应用。

I study the theoretical foundations of natural language processing, security protocol design, and the use of **zero-knowledge proofs** (ZKPs) in verifiable computation.

⚔️ **专业兴趣 · Interests**  
我的兴趣包括数据科学、网络协议分析、区块链和密码学。  

My interests include data science, network protocol analysis, blockchain, and cryptography.

🧩 **近期探索 · Current focus**  
我在探索如何用语言模型生成形式化证明，以及如何验证模型推理过程中的计算。

I’m exploring how to use language models to generate formal proofs and how to verify the computations they perform during inference.

<p align="center">
  <a href="https://github.com/SaaRaaS-1300/InternLM2_horowag">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="./img/img-1.jpg">
      <img src="./img/holo.gif" width="414" alt="Holo takes a bite of a red apple.">
    </picture>
  </a>
  <br>
  <sub>🍎 Holo from <em>Spice and Wolf</em>, the character behind my <a href="https://github.com/SaaRaaS-1300/InternLM2_horowag">Horowag</a> models. · <a href="https://tenor.com/view/spice-and-wolf-holo-eating-apple-fixed-gif-21936565">GIF via shillbert on Tenor</a></sub>
</p>

<details>
<summary>🍎 给赫萝递个苹果 · Give Holo an apple</summary>

我用小说片段和动画对白微调了 1.8B 参数的 Mini-Horo，让它学赫萝的口吻。语音版 Horowag 则把回答译成日语，再用 VITS 念出来。  

I fine-tuned Mini-Horo, a 1.8B-parameter model, on passages from the novels and dialogue from the anime to capture Holo’s way of speaking. In the voice version of Horowag, her replies are translated into Japanese and read aloud with VITS.

[Mini-Horo](https://github.com/SaaRaaS-1300/InternLM2_horowag/tree/main/Horowag_Mini) · [Voice pipeline](https://github.com/SaaRaaS-1300/InternLM2_horowag/tree/main/Chatty_Horo_Voich)

</details>

## ✨ Selected work

<p align="center">
  <a href="https://github.com/SaaRaaS-1300/FlashProve-DCU"><img src="./profile-art/flashprove.svg" width="44%" alt="01 · FlashProve-DCU — explore the code"></a>&emsp;&emsp;<a href="https://arxiv.org/abs/2609.06226"><img src="./profile-art/scratchy.svg" width="44%" alt="02 · Scratchy — read my first-author paper"></a>
</p>

1. **[FlashProve-DCU](https://github.com/SaaRaaS-1300/FlashProve-DCU)** · I ported FlashProve’s prover to DCU hardware so a client can verify a model’s output token on its own CPU.
2. **[Scratchy](https://arxiv.org/abs/2609.06226)** · In my first-author paper, we turn the dependencies in a cryptographic argument into a visual scratchpad that helps a multimodal model write an EasyCrypt proof.

<details>
<summary>Compare the two workflows</summary>

<p align="center">
  <a href="./profile-art/research-map.svg">
    <picture>
      <source media="(max-width: 600px)" srcset="./profile-art/workflows-mobile.svg">
      <source media="(prefers-reduced-motion: reduce)" srcset="./profile-art/research-map.png">
      <img src="./profile-art/workflows.gif" width="100%" alt="FlashProve-DCU routes a token, a proof, the original prompt and public data to a CPU verifier. Scratchy turns a graph of games and a proof goal into a visual state, generates a proof script, and checks it with EasyCrypt.">
    </picture>
  </a>
</p>

<code>c</code> commitment ID · <code>v</code> public verification material · <code>π</code> inference proof  
<code>Γ ⊢ φ</code> goal under assumptions · <code>G₀, G₁</code> games · <code>I</code> invariant

</details>

<details>
<summary>🧪 787 → 788 · 改一个 token，证明还会通过吗？ · Predict the verdict</summary>

在一次 GPT-OSS-20B INT4 实验中，输入只有一个 token <code>[17]</code>。CPU 用 5.13 秒核验了输出 <code>787</code>。把声明的输出改为 <code>788</code>，同一份证明就被拒绝了。  
For input <code>[17]</code>, the CPU accepted <code>787</code> in 5.13 seconds. Claiming <code>788</code> with the same proof made the verifier reject it. [Reproduce the check](https://github.com/SaaRaaS-1300/FlashProve-DCU/blob/main/src/README.md)

</details>
