1-v1v2情况对比 (v2 compared with v1)

|       | 语种支持（可互相跨语种合成） | GPT训练集时长 | SoVITS训练集时长 | 推理速度 | 参数量 | 功能 |
|-------|---------|---------|---------|---------|---------|---------|
| v1  | 中日英   | 约2k小时   | 约2k小时   | baseline   | 90M+77M | baseline   |
| v2  | 中日英韩粤   | 约2.5k小时  | vq encoder约2k小时(v1冻结)，一共5k小时 | 翻倍  | 90M+77M | 新增语速调节，无参考文本模式，更好的混合语种切分 |
| v3 | 中日英韩粤 | 约7k小时 | vq encoder约2k小时(v1冻结)，一共7k小时 | 约等于v2 | 330M+77M | 大幅增加zero shot相似度；情绪表达、微调性能提升 |

|       | Language Support (Cross-language synthesis) | GPT Training Dataset Duration | SoVITS Training Dataset Duration | Inference Speed | Number of Parameters | Features |
|-------|---------|---------|---------|---------|---------|---------|
| v1  | Chinese, Japanese, English | about 2k hours | about 2k hours | baseline   | 90M+77M | baseline   |
| v2  | Chinese, Japanese, English, Korean, Cantonese | about 2.5k hours | vq encoder about 2k hours (frozen from v1)，5k hours in total | doubled | 90M+77M | Added speed control, reference-free mode, better mixed-language slices |
| v3 | Chinese, Japanese, English, Korean, Cantonese | 约7k小时 | vq encoder about 2k hours (frozen from v1)，7k hours in total | ~v2 | 330M+77M | Significant enhancement in zero-shot similarity; improvements in emotional expression and fine-tuning performance. |

2-SeedTTS ZeroShot TTS eval testset CN

|                    | WER   | SIM   |
| ------------------ | ----- | ----- |
| GT                 | 0.013 | -     |
| v1                 | 0.025 | 0.526 |
| v2                 | 0.017 | 0.549 |
| v3                 | 0.014 | 0.702 |
| SeedTTS-ICL        | 0.012 | 0.796 |
| SeedTTS-RL_SIM_WER | 0.010 | 0.801 |

3-技术变更点 (Technical Updates:)

（1）训练集增加至7k小时 (MOS分音质过滤、标点停顿校验)

（2）s2结构变更为：shortcut Conditional Flow Matching Diffusion Transformers (shortcut-CFM-DiT)

由于s2占整体延时比例太低，s2变复杂对于整体耗时影响不大。

音质最佳：采样步数32

速度快：4/8步 (zero shot这档配置没啥瑕疵，少量样本微调可能需要提升步数)

s2原理的变更（基于参考音频扩散补全）导致音色相似度大幅提升。

由于没用端到端合成，使用了开源的24k的BigVGANv2参数从mel谱得到波形。

（3）s1结构不变，更新了一版参数
