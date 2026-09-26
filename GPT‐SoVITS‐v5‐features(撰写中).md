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

# 2-v2vits路线/v5diffusion路线 如何选择（ing）

（1）v2

（2）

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

这是啥：字节豆包团队发的SeedTTS论文工作给的中文测试集benchmark。GT指测试集原始说话人的真实说话语音。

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

不同版本gpt-sovits合成的SeedTTS中文测试集结果放在百度网盘：

The results of the SeedTTS Chinese testset synthesized by different versions of GPT-SoVITS have been uploaded to  BaiduNetdisk.

https://pan.baidu.com/s/1Fd5xjVzVa2LhI-b-FSxo8w?pwd=yp6g 提取码: yp6g 



