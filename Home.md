> 🎉欢迎访问我们的Chatbot项目主页！

## 目录

* [关于界面(Gradio)](https://github.com/Wozzilla/Chatbot-Client/wiki/关于界面)
* [关于分布式](https://github.com/Wozzilla/Chatbot-Client/wiki/关于分布式)

## 关于本项目

* 本项目是**云南大学·2020级智能科学与技术**的实训项目，目标为构建一个聊天机器人，拥有完整的前后端，并且能够进行语音输入输出。
* 截至2024年1月18日，借助开源项目和相关论文的研究成功，结合我们的工作，已完成上述目标。

## 关于模型

* NLG: ChatGLM3-6B
* ASR: Whisper
* TTS: Bert-VITS2 (FastSpeech2因语音合成效果太过生硬且不支持多语言，后被放弃，但我们仍然保留了对FastSpeech2的支持)

## 关于Wozzilla项目组

* Wozzilla项目组是一个来自YNU(云南大学~横滨国立大学~)信息学院的一个兴趣小组，由五名成员组成，为了一个共同的项目目标聚在一起，共同完成了本项目。
* 无论是组织名Wozzilla还是模型名Waltz，均包含了'W','Z','L'三个字母——这是五个成员的姓氏首字母。

## References

### Documentation

* [Gradio Interface Docs](https://www.gradio.app/docs/interface)
* [Web开发技术 \| MDN](https://developer.mozilla.org/zh-CN/docs/Web)

### Papers

* [Vaswani, Ashish, et al. "Attention is all you need." Advances in neural information processing systems 30 (2017).​](https://arxiv.org/abs/1706.03762)
* [Radford, Alec, et al. "Robust speech recognition via large-scale weak supervision." International Conference on Machine Learning. PMLR, 2023.](https://arxiv.org/abs/2212.04356)​
* [Du, Zhengxiao, et al. "Glm: General language model pretraining with autoregressive blank infilling." arXiv preprint arXiv:2103.10360 (2021).](https://arxiv.org/abs/2103.10360)​
* [Hu, Edward J., et al. "Lora: Low-rank adaptation of large language models." arXiv preprint arXiv:2106.09685 (2021).​](https://arxiv.org/abs/2106.09685)
* [Dettmers, Tim, et al. "Qlora: Efficient finetuning of quantized llms." arXiv preprint arXiv:2305.14314 (2023).​](https://arxiv.org/abs/2305.14314)
* [Zhang, Qingru, et al. "Adaptive budget allocation for parameter-efficient fine-tuning." arXiv preprint arXiv:2303.10512 (2023).​](https://arxiv.org/abs/2303.10512)
* [Kong, Jungil, et al. "VITS2: Improving Quality and Efficiency of Single-Stage Text-to-Speech with Adversarial Learning and Architecture Design." arXiv preprint arXiv:2307.16430​](https://arxiv.org/abs/2307.16430)
* [Ren, Yi, et al. "Fastspeech 2: Fast and high-quality end-to-end text to speech." arXiv preprint arXiv:2006.04558​](https://arxiv.org/abs/2006.04558)
* [Aghajanyan, Armen, Luke Zettlemoyer, and Sonal Gupta. "Intrinsic dimensionality explains the effectiveness of language model fine-tuning." arXiv preprint arXiv:2012.13255 (2020).​](https://arxiv.org/abs/2012.13255)