# 1-各版本情况对比(Version Comparison)

|       | 语种支持（可互相跨语种合成） | GPT训练集时长 | SoVITS训练集时长 | 推理速度 | 参数量 | 功能 |
|-------|---------|---------|---------|---------|---------|---------|
| v1  | 中日英   | 约2k小时   | 约2k小时   | baseline   | 90M+77M | baseline   |
| v2  | 中日英韩粤   | 约2.5k小时  | vq encoder约2k小时(v1冻结)，一共5k小时 | 翻倍  | 90M+77M | 新增语速调节，无参考文本模式，更好的混合语种切分 |
| v3 | 中日英韩粤 | 约7k小时 | vq encoder约2k小时(v1冻结)，一共7k小时 | 约等于v2 | 330M+77M | 大幅增加zero shot相似度；情绪表达、微调性能提升 |
| v4 | 同v3 | 同v3 | 同v3 | 同v3 | 同v3 | 修复了v3非整数倍上采样可能导致的电音问题，原生输出48k音频防闷 |
| v2Pro | 同v2 | 同v3 | 同v3 | 同v3 | 133M+77M | 大幅增加zero shot相似度；情绪表达、微调性能提升；比v2显存占用稍高一点点，超v4的性能，v2的硬件成本和速度 |
| v2ProPlus | 同v2 | 同v3 | 同v3 | 同v3 | 152M+77M | 大幅增加zero shot相似度；情绪表达、微调性能提升；比v2Pro显存占用稍高一点点，超v4的性能，v2的硬件成本和速度 |
| v5 | 同v4 | 同v4 | 同v4 | 约4倍v2 | 同v4 | 基于v4，使用同款SoVITS 5k小时训练集对SoVITS扩散模型进行精致蒸馏后训练，大幅提升音色相似度；更新新版vocoder大幅降低高频镜像混叠伪影 |

|       | Language Support (Cross-language synthesis) | GPT Training Dataset Duration | SoVITS Training Dataset Duration | Inference Speed | Number of Parameters | Features |
|-------|---------|---------|---------|---------|---------|---------|
| v1  | Chinese, Japanese, English | about 2k hours | about 2k hours | baseline   | 90M+77M | baseline   |
| v2  | Chinese, Japanese, English, Korean, Cantonese | about 2.5k hours | vq encoder about 2k hours (frozen from v1)，5k hours in total | doubled | 90M+77M | Added speed control, reference-free mode, better mixed-language slices |
| v3v4 | Chinese, Japanese, English, Korean, Cantonese | about 7k hours | vq encoder about 2k hours (frozen from v1)，7k hours in total | ~v2 | 330M+77M | Significant enhancement in zero-shot similarity; improvements in emotional expression and fine-tuning performance. |
| v2Pro | ~v2 | ~v3v4 | ~v3v4 | ~v2 | 133M+77M | Significant enhancement in zero-shot similarity; improvements in emotional expression and fine-tuning performance. Slightly higher VRAM usage than v2, surpassing v4's performance, with v2's hardware cost and speed. |
| v2ProPlus | ~v2 | ~v3v4 | ~v3v4 | ~v2 | 152M+77M | Significant enhancement in zero-shot similarity; improvements in emotional expression and fine-tuning performance. Slightly higher VRAM usage than v2Pro, surpassing v4's performance, with v2's hardware cost and speed. |
| v5 | Chinese, Japanese, English, Korean, Cantonese | about 7k hours | vq encoder about 2k hours (frozen from v1)，7k hours in total | about 4× faster than v2 | 330M+77M | Built on v4, the SoVITS diffusion model is further trained through refined distillation using the same 5k-hour SoVITS dataset, significantly improving voice similarity; the updated vocoder greatly reduces high-frequency imaging and aliasing artifacts. |

# 2-SoVITS的V2VITS路线/V4V5Diffusion路线 如何选择

2 - How to Choose Between the SoVITS V2 VITS and V4/V5 Diffusion Architectures

（1）V2(Pro(Plus)) VITS路线 (V2Pro(Plus) VITS Architecture)

适合音质没那么高的训练集（含参考音频）。音质不够高包括但不限于：被压缩得比较严重；16k以下频谱有频段缺失；但较多混响、背景噪音等。

Suitable for lower-quality training datasets, including reference audio. Quality issues include, but are not limited to, heavy compression, missing frequency bands below 16 kHz, excessive reverberation, and background noise.

V2Pro(Plus)的和V3V4V5使用的同款GPT，更容易出丰富、拟真的情感情绪表达，但无参考模式稳定性比V2差点。

V2 Pro (Plus) uses the same GPT model as V3/V4/V5, making it easier to generate rich and realistic emotional expressions, although it is slightly less stable than V2 in reference-free mode.

如果是决定微调（而不是直接拿底模不微调Zero Shot合成）的话，那么SoVITS音色相似度方面，V2和V2Pro(Plus)差异不会有多少

If you plan to fine-tune the model rather than use the base model directly for zero-shot synthesis, there will be little difference in SoVITS speaker similarity between v2 and v2 Pro/Plus.

V2ProPlus的Zero Shot音色相似度比V2Pro略高点，略微更吃性能。

V2 Pro Plus offers slightly higher Zero-Shot speaker similarity than v2 Pro, but is also slightly more computationally demanding.

（2）V4/V5 diffusion路线 (V4/V5 Diffusion Architecture)

适合高音质训练集（第一项中没提到的低音质现象）。如果是录音棚大佬当然是无脑V4V5路线了。

Suitable for high-quality training datasets without the quality issues described above. If you have studio-quality recordings, the V4/V5 architecture is the clear choice.

比V2VITS路线更忠实于参考音频。高音质训练集下总体合成音质比V2上限更高。

Compared with the V2 VITS architecture, it reproduces the reference audio more faithfully and offers a higher ceiling for overall synthesis quality when trained on high-quality data.

V4版本的SoVITS可供用户微调，微调场景下音色相似度和V5不会有多少区别；

The V4 SoVITS model is available for user fine-tuning. After fine-tuning, its speaker similarity does not differ significantly from V5.

V5版本的SoVITS，Zero Shot(不微调直接推) TTS音色相似度最高

The v5 SoVITS model provides the highest speaker similarity for Zero-Shot TTS without fine-tuning.

    Dev版本仅供刷榜和基模研究用，32步cfg推理太慢了不建议普通用户使用；

    The Dev version is intended only for benchmark evaluations and base-model research. Its 32-step CFG inference is too slow for general users.

    Turbo版本为dev版本的4步nocfg DMD蒸馏，用户可使用Turbo版本进行高速Zero Shot推理；

    The Turbo version is a 4-step, CFG-free model distilled from the Dev version using DMD, enabling high-speed zero-shot inference.

    基于v5版本的少量样本微调暂未进行研究和实验。

    Few-shot fine-tuning based on v5 has not yet been studied or tested.

# 3-SeedTTS ZeroShot TTS eval testset CN

|                    | WER   | SIM   |
| ------------------ | ----- | ----- |
| v1                 | 0.025 | 0.526 |
| v2                 | 0.017 | 0.549 |
| v3(8steps)         | 0.014 | 0.702 |
| v4(8steps)         | 0.013 | 0.735 |
| v2Pro              | 0.016 | 0.709 |
| v2ProPlus          | 0.016 | 0.737 |
| v5turbo(4steps)    | 0.016 | 0.782 |
| v5turbo(8steps)    | 0.016 | 0.783 |
| v5dev(32steps-cfg1.3) | 0.017 | 0.805 |
| GT                 | 0.013 | 0.755 |

这是啥：字节豆包团队发的SeedTTS论文工作给的中文测试集benchmark。GT指测试集原始说话人的真实说话语音(目标文本)。

What is this?

This is the Chinese TTS testset benchmark from the SeedTTS paper work released by the ByteDance Seed team. GT refers to the real speech of the original speaker in the test set.

我咋测的：用的https://github.com/BytedanceSpeech/seed-tts-eval 这里面官方给的相似度模型和ASR模型跑的

How did I test it?

I used the official similarity model and ASR model provided in https://github.com/BytedanceSpeech/seed-tts-eval to run the evaluation.

这个benchmark有啥用：测合成发音和目标发音的匹配度（WER），和音色相似度（SIM）。测不了自然性、情感丰富性和音质，前2个要人工打分。同时测试集的音色也有局限性。分数仅供参考，如果需要准确的结论请你用自己的实际场景训练集去微调和测试集去测试。论文里的分数、业界的情报和媒体宣传都是浮云，请永远相信，只有你自己的测试结论才是最真实的。

What’s the purpose of this benchmark?

It measures the pronunciation matching (WER) and timbre similarity (SIM) between synthesized and target speech. It cannot evaluate naturalness, emotional richness, or audio quality—the first two require human scoring. Additionally, the timbre in the test set has limitations. The scores are for reference only. If you need accurate conclusions, fine-tune using your own training data and test it on your own evaluation set. The scores in the paper, industry insights, and media hype are all just noise—always trust your own test results as the only reliable truth.

GT指标和"WER"这个英文都是从SeedTTS论文https://arxiv.org/pdf/2406.02430v1 的table10里抄的。

The "GT" metric and the term "WER" are taken from Table 10 in the SeedTTS paper: https://arxiv.org/pdf/2406.02430v1.

SIM音色相似度是和prompt求的。

SIM (voice similarity) is computed between the test audio and the prompt audio.

GT的作用是什么？

What does GT represent?

GT反应了benchmark的测量精度。WER基于语音识别（ASR）的结果，ASR模型自带误差（识别出错误文本），源说话人说话没有口吃，因此GT的WER是最优的，低于GT的WER对于反应TTS稳定性没有意义；SIM基于模型声纹鉴定（SV）的结果，源说话人正常连续说话，自己就是最像源说话人自己的，超过GT的SIM指标对于反应TTS音色相似度同样没有意义。

GT reflects the measurement accuracy of the benchmark. WER (Word Error Rate) is based on the results of automatic speech recognition (ASR). Since ASR models inherently have errors (incorrect transcription), and the original speaker does not stutter, the WER of GT is optimal. A WER lower than GT's has no meaningful implications for assessing the stability of TTS (Text-to-Speech). Similarly, SIM (Similarity) is based on the results of speaker verification (SV). The original speaker speaks naturally and continuously, so their own voice is the most similar to themselves. A SIM score exceeding GT's is likewise meaningless for evaluating the timbre similarity of TTS.

因此，对于对比观察benchmark的用户来说，低于0.013的WER，可以自动截断到0.13。如果有人说某模型WER值到达了0.007~0.008，因此比0.013的WER模型更稳定：这说明这个人在忽悠你；相似度同理。

Therefore, for users comparing benchmarks, a SIM score exceeding 0.75 can be automatically truncated to 0.75, and a WER lower than 0.013 can be truncated to 0.013. If someone claims that a model achieves a WER of 0.007–0.008 and is therefore more stable than a model with a WER of 0.013, they are misleading you. The same logic applies to similarity.

为什么合成的语音的WER可能会低于GT的WER：这说明TTS模型的训练集包含了用于测量WER指标的ASR模型（中文是魔搭paraformer large，英文是whisper large）的相似训练集的比例较高。可能2个情况导致：

Why might the WER of synthesized speech be lower than GT's WER? This indicates that the training dataset of the TTS model includes a proportion of data similar to the training set of the ASR model used for measuring WER (Paraformer Large for Chinese, Whisper Large for English). Two possible scenarios could lead to this:

（1）TTS合成出来情感、语调起伏特别平淡，比GT更平淡，那么ASR识别TTS合成出来的语音难度更低；

  The synthesized speech from the TTS model has particularly flat emotion and intonation, even flatter than GT, making it easier for the ASR system to recognize.

（2）TTS模型训练集时长特别大，自然更容易命中ASR的相似训练子集

  The TTS model's training dataset is exceptionally large, increasing the likelihood of overlapping with subsets similar to the ASR model's training data.

但这样的WER指标升级（指在WER已经小于GT的情况下继续降低WER）对于衡量TTS的稳定性是否提升没有意义。

However, such "improvements" in WER (where WER is already lower than GT's) are meaningless for evaluating whether the stability of TTS has actually improved.

事实上，参与SeedTTS评测的V2Pro/V2ProPlus/V3/V4/V5使用相同的GPT模型，该模型根本上影响代表合成稳定度的WER指标(SoVITS模型不影响)，但WER指标一样能从0.013~0.017不等，最低0.013就是和GT一致的水平。ASR识别错导致WER指标高我是无力吐槽的。

In fact, V2Pro, V2ProPlus, V3, V4, and V5 use the same GPT model in the SeedTTS evaluation. This model is the primary determinant of WER, which reflects synthesis stability, while the SoVITS model has no impact on it. Even so, their WER scores range from 0.013 to 0.017, with the lowest score of 0.013 matching the ground-truth level. I honestly have no words for WER being inflated by ASR transcription errors.

为什么合成的语音的SIM可能会高于GT的SIM：SIM本身也不完全等同于音色相似度。同一个说话人前后说两句，人耳一听就是同一个人，但是模型能测量出这2句的微小差别，但是这个微小差别并不是说明哪一句更好。相同目标文本，合成出来的语音，对比说话人直接说出来，音色相似度确实有可能更接近说话人的真实prompt（SIM超过GT），但我认为意义不大。

When the same speaker utters two sentences consecutively, the human ear perceives them as having identical timbre, but the model may detect subtle acoustic differences between the two. However, these minor discrepancies do not indicate which version is objectively better. For the same target text, the synthesized speech may indeed achieve higher speaker similarity to the speaker’s actual prompt than a recording of the speaker saying the text directly (SIM exceeding the ground truth), but I do not consider this particularly meaningful.

不同版本GPT-SoVITS合成的SeedTTS中文测试集结果放在百度网盘：

The results of the SeedTTS Chinese testset synthesized by different versions of GPT-SoVITS have been uploaded to  BaiduNetdisk.

https://pan.baidu.com/s/1Fd5xjVzVa2LhI-b-FSxo8w?pwd=yp6g 提取码: yp6g 

# 4-不同版本号的区别说明 (Differences Between Versions)

（1）整合包版本 (Integrated package versions)

按照发布的时间顺序，推理向前兼容，训练会根据技术先进性删除部分已被上位平替的旧版本模型的支持。

In chronological order of release, inference is forward-compatible, while training support for some older models superseded by newer versions may be removed as the technology advances.

时间顺序为：V1<V2<V3<V4<V2Pro(Plus)<V5

The chronological order is: V1 < V2 < V3 < V4 < V2Pro (Plus) < V5.

推理加速版本随着整合包发布版本直接升级到最新，基本无损，所以整合包是版本越新越好的。

The inference acceleration implementation is upgraded directly to the latest version with each integrated package release and is essentially lossless, so newer integrated package versions are generally better.

（2）模型版本 (Model versions)

是包括GPT和SoVITS和推理加速和文本前端的综合版本，目前有V1~V5，V2Pro，V2ProPlus共计7个版本

A model version refers to the combined version of GPT, SoVITS, inference acceleration and text frontend. There are currently seven versions in total: V1 through V5, V2Pro, and V2ProPlus.

（3）模型版本到GPT版本/SoVITS版本的对应关系

(3) Mapping between model versions and GPT/SoVITS versions

|    模型版本         | GPT版本   | SoVITS版本   |   SoVITS路线 | 推理加速版本       | 是否被上位平替 |
| ------------------ | -----     | ------       |------       | ------            | ------        | 
| v1                 | v1        | v1           |  VITS       |  baseline  |  被v2上位平替 |
| v2                 | v2        | v2           |  VITS       |  并行推理+GPT重构torchscript | 否 |
| v3                 | v3        | v3           |  diffusion  |  同v2  | 被v4上位平替 |
| v4                 | v3        | v4           |  diffusion  |  同v2  | 可供微调，否 |
| v2pro/v2proplus    | v3        | v2pro/v2proplus  |   VITS  |  GPT简易CUDA Graph加速    | 否 |
| v5                 | v3        | v5           |   diffusion |  GPT完整CUDA Graph加速+flash_attention加速 | 否 |


|    Model Version         | GPT Version   | SoVITS Version   |   SoVITS Architecture | Inference Acceleration       | Superseded by a Newer Version |
| ------------------ | -----     | ------       |------       | ------            | ------        | 
| v1                 | v1        | v1           |  VITS       |  baseline  |  Superseded by v2 |
| v2                 | v2        | v2           |  VITS       |  Parallel inference + GPT-restructured TorchScript | No |
| v3                 | v3        | v3           |  diffusion  |  Same as v2  | Superseded by v4 |
| v4                 | v3        | v4           |  diffusion  |  Same as v2  | No; available for fine-tuning |
| v2pro/v2proplus    | v3        | v2pro/v2proplus  |   VITS  |  Basic CUDA Graph acceleration for GPT    | 否 |
| v5                 | v3        | v5           |   diffusion |  Full CUDA Graph acceleration for GPT + FlashAttention acceleration | 否 |

（4）声码器版本 (Vocoder versions)

Diffusion路线的版本才有声码器。v3声码器为v3模型专用；随v4v5模型发布的声码器也有对应的v4v5版本，二者可混用，v5声码器效果无脑高于v4

Only versions based on the diffusion architecture use a vocoder. The v3 vocoder is dedicated to the v3 model. The vocoders released with the v4 and v5 models also have corresponding v4 and v5 versions, which are interchangeable; the v5 vocoder is unequivocally better than v4.

满足声码器hop，输入输出sampling rate等条件的（生成mel谱的）声学模型也可以接对应的声码器

Acoustic models that generate mel spectrograms can also use the corresponding vocoder as long as they meet its requirements, such as the hop size and input/output sampling rates.

（5）音素（文本前端）版本 (Phoneme (text frontend) versions)

只有v1和>v1（v2）两个版本

There are only two versions: v1 and post-v1 (v2).

因此理论上，GPT和SoVITS只要同属v1音素或者同属v2，理论上都是可以混搭的，比如v3的GPT混搭v2的SoVITS，或者v2的GPT混搭v4/v5的SoVITS （适用于底模同样适用于基于底模微调训练出来的模型），等等。

Therefore, GPT and SoVITS can theoretically be mixed and matched as long as both use either the v1 phoneme version or the v2 phoneme version. Examples include combining v3 GPT with v2 SoVITS or v2 GPT with v4/v5 SoVITS. This applies to both base models and models fine-tuned from those base models.

（6）需要SV模型的版本 (Versions requiring an SV model)

目前v2pro/v2proplus版本的SoVITS模型需要提取SV模型特征，未来v5后的升级版可能也会。

Currently, the v2pro/v2proplus SoVITS models require feature extraction using an SV model, and future versions after v5 may require it as well.

（7）接了音频采样率超分的版本 (Versions with audio sample-rate super-resolution)

只有v3的SoVITS版本，直出24k的wav，才接了超分至48k的后处理模块。

Only the v3 SoVITS version, which directly outputs 24 kHz WAV audio, uses a post-processing module to upsample the audio to 48 kHz.


