中文版：https://www.yuque.com/baicaigongchang1145haoyuangong/ib3g1e

English Version：https://rentry.co/GPT-SoVITS-guide#/

零散：

非中文训练集目前不会生产bert，是正常的

本项目不会读取.list数据集格式文件里的说话人信息（准备的时候可以随便写），那个只是为了兼容其他项目用的

如果win下使用日文/韩文训练集，提取音素的时候如果整合包路径中含中文，会mecab报错

pyopenjalk need vs2017 enviroment in win10:https://github.com/RVC-Boss/GPT-SoVITS/issues/613

中文超过512个字（待定）bert提取会报错，该条训练集会被自动跳过；推理亦然，不能文本输入量过多，如果需要请自行切分或者通过回车手动切分

ort推理（中文g2pw和去背景音乐mdxnet）有N卡和CUDA但是不用：https://github.com/RVC-Boss/GPT-SoVITS/issues/492