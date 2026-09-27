# 1-v1v2v3v4v5情况对比

|       | 语种支持（可互相跨语种合成） | GPT训练集时长 | SoVITS训练集时长 | 推理速度 | 参数量 | 功能 |
|-------|---------|---------|---------|---------|---------|---------|
| v1  | 中日英   | 约2k小时   | 约2k小时   | baseline   | 90M+77M | baseline   |
| v2  | 中日英韩粤   | 约2.5k小时  | vq encoder约2k小时(v1冻结)，一共5k小时 | 翻倍  | 90M+77M | 新增语速调节，无参考文本模式，更好的混合语种切分 |
| v3 | 中日英韩粤 | 约7k小时 | vq encoder约2k小时(v1冻结)，一共7k小时 | 约等于v2 | 330M+77M | 大幅增加zero shot相似度；情绪表达、微调性能提升 |
| v4 | 同楼上 | 同楼上 | 同楼上 | 同楼上 | 同楼上 | 修复了v3非整数倍上采样可能导致的电音问题，原生输出48k音频防闷 |
| v5 | 同楼上 | 同楼上 | 同楼上 | 约4倍v2 | 同楼上 | 基于v4，使用同款SoVITS 5k小时训练集对SoVITS扩散模型进行精致蒸馏后训练，大幅提升音色相似度；更新新版vocoder大幅降低高频镜像混叠伪影 |

|       | Language Support (Cross-language synthesis) | GPT Training Dataset Duration | SoVITS Training Dataset Duration | Inference Speed | Number of Parameters | Features |
|-------|---------|---------|---------|---------|---------|---------|
| v1  | Chinese, Japanese, English | about 2k hours | about 2k hours | baseline   | 90M+77M | baseline   |
| v2  | Chinese, Japanese, English, Korean, Cantonese | about 2.5k hours | vq encoder about 2k hours (frozen from v1)，5k hours in total | doubled | 90M+77M | Added speed control, reference-free mode, better mixed-language slices |
| v3v4 | Chinese, Japanese, English, Korean, Cantonese | about 7k hours | vq encoder about 2k hours (frozen from v1)，7k hours in total | ~v2 | 330M+77M | Significant enhancement in zero-shot similarity; improvements in emotional expression and fine-tuning performance. |
| v5 | Chinese, Japanese, English, Korean, Cantonese | about 7k hours | vq encoder about 2k hours (frozen from v1)，7k hours in total | about 4× faster than v2 | 330M+77M | Built on v4, the SoVITS diffusion model is further trained through refined distillation using the same 5k-hour SoVITS dataset, significantly improving voice similarity; the updated vocoder greatly reduces high-frequency imaging and aliasing artifacts. |

# 2-v2vits路线/v4v5diffusion路线 如何选择

（1）v2(pro(plus)) vits路线

适合音质没那么高的训练集（含参考音频）。音质不够高包括但不限于：被压缩得比较严重；16k以下频谱有频段缺失；但较多混响、背景噪音等。

v2pro/plus的和v3v4v5使用的同款GPT，更容易出丰富、拟真的情感情绪表达，但无参考模式稳定性比v2差点。

如果是决定微调（而不是直接拿底模不微调zero shot合成）的话，那么SoVITS音色相似度方面，v2和v2pro/plus差异不会太大

v2proplus的zero shot音色相似度比v2pro略高点，略微更吃性能。

（2）v4v5 diffusion路线

适合高音质训练集（第一项中没提到的低音质现象）。如果是录音棚大佬当然是无脑v4v5路线了。

比v2vits路线更忠实于参考音频。高音质训练集下总体合成音质比v2上限更高。

v5

适合高上限

# 3-SeedTTS ZeroShot TTS eval testset CN（ing）

|                    | WER   | SIM   |
| ------------------ | ----- | ----- |
| v1                 | 0.025 | 0.526 |
| v2                 | 0.017 | 0.549 |
| v3(8steps)         | 0.014 | 0.702 |
| v4(8steps)         | 0.013 | 0.735 |
| v5turbo(4steps)    | 0.016 | 0.782 |
| v5turbo(8steps)    | 0.016 | 0.783 |
| v5dev(32steps-cfg1.3) | 0.017 | 0.805 |
| GT                 | 0.013 | 0.750 |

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

不同版本gpt-sovits合成的SeedTTS中文测试集结果放在百度网盘：

The results of the SeedTTS Chinese testset synthesized by different versions of GPT-SoVITS have been uploaded to  BaiduNetdisk.

https://pan.baidu.com/s/1Fd5xjVzVa2LhI-b-FSxo8w?pwd=yp6g 提取码: yp6g 

# 4-不同版本号的区别说明

（1）整合包版本：按照发布的时间顺序，推理向前兼容，训练会根据技术先进性删除部分已被上位平替的旧版本模型的支持。

时间顺序为：V1<V2<V3<V4<V2Pro(Plus)<V5

推理加速版本随着整合包发布版本直接升级到最新，基本无损，所以整合包是版本越新越好的

（2）模型版本

是GPT和SoVITS的综合版本，目前有V1~V5，V2Pro，V2ProPlus共计7个版本

（3）模型版本到GPT版本/SoVITS版本的对应关系

|    模型版本         | GPT版本   | SoVITS版本   |   SoVITS路线 | 推理加速版本       | 是否被上位平替 |
| ------------------ | -----     | ------       |------       | ------            | ------        | 
| v1                 | v1        | v1           |  VITS       |  baseline  |  被v2上位平替 |
| v2                 | v2        | v2           |  VITS       |  并行推理+GPT重构torchscript | 否 |
| v3                 | v3        | v3           |  diffusion  |  同v2  | 被v4上位平替 |
| v4                 | v3        | v4           |  diffusion  |  同v2  | 可供微调，否 |
| v2pro/v2proplus    | v3        | v2pro/v2proplus  |   VITS  |  GPT简易CUDA Graph加速    | 否 |
| v5                 | v3        | v5           |   diffusion |  GPT完整CUDA Graph加速+flash_attention加速 | 否 |

（4）声码器版本

diffusion路线的版本才有声码器。v3声码器为v3模型专用；随v4v5模型发布的声码器也有对应的v4v5版本，二者可混用，v5声码器效果无脑高于v4

满足声码器hop，输入输出sampling rate等条件的（生成mel谱的）声学模型也可以接对应的声码器

（5）音素（文本前端）版本

只有v1和>v1（v2）两个版本

因此理论上，GPT和SoVITS只要同属v1音素或者同属v2，理论上都是可以混搭的，比如v3的GPT混搭v2的SoVITS，或者v2的GPT混搭v4/v5的SoVITS （适用于底模同样适用于基于底模微调训练出来的模型），等等

（6）需要SV模型的版本

目前v2pro/v2proplus版本的SoVITS模型需要提取SV模型特征，未来v5后的升级版可能也会



