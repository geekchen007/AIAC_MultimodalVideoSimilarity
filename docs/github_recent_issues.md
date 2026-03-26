# GitHub Issues 汇总

> 数据来源：`geekchen007/AIAC_MultimodalVideoSimilarity` 的 GitHub Issues
>
> 抓取时间：2026-03-26
>
> 排序方式：按 `updatedAt` 倒序

## 概览

| Issue | 标题 | 状态 | 标签 | 作者 | 创建时间 | 更新时间 |
| --- | --- | --- | --- | --- | --- | --- |
| #2 | [数据增强\|数据可视化\|预处理]FAQ\|Token\|抽帧\|主动学习\|TFrecord\|tensorboard\|gradio | OPEN | - | geekchen007 | 2022-12-08T09:07:03Z | 2024-08-01T00:11:01Z |
| #1 | [模型部署]AI服务治理\|前后端加速\|pytorch2.0\|英伟达\|加速库\|paddlegpu | OPEN | question | geekchen007 | 2022-12-05T14:00:02Z | 2024-07-09T00:56:05Z |
| #3 | 部署加速/BERT | OPEN | - | geekchen007 | 2022-12-10T10:01:05Z | 2022-12-11T01:40:46Z |
| #5 | 多标签分类label的预处理 | OPEN | - | geekchen007 | 2022-12-11T01:38:56Z | 2022-12-11T01:40:00Z |
| #4 | 编程及代码分析总结 | OPEN | - | geekchen007 | 2022-12-10T10:07:29Z | 2022-12-10T10:09:27Z |

## 详细内容

### #2 [数据增强|数据可视化|预处理]FAQ|Token|抽帧|主动学习|TFrecord|tensorboard|gradio

- 链接：https://github.com/geekchen007/AIAC_MultimodalVideoSimilarity/issues/2
- 状态：OPEN
- 标签：-
- 作者：geekchen007
- 创建时间：2022-12-08T09:07:03Z
- 更新时间：2024-08-01T00:11:01Z
- 关闭时间：-

#### 正文

```text
### tiktoken - a fast tokeniser
by OpenAI GitHub: www.github.com/openai/tiktoken

### 腾讯广告视频抽帧的全流程GPU加速
https://mp.weixin.qq.com/s/04dD-xuOrcKnIIMC0Q1liA
```

### #1 [模型部署]AI服务治理|前后端加速|pytorch2.0|英伟达|加速库|paddlegpu

- 链接：https://github.com/geekchen007/AIAC_MultimodalVideoSimilarity/issues/1
- 状态：OPEN
- 标签：question
- 作者：geekchen007
- 创建时间：2022-12-05T14:00:02Z
- 更新时间：2024-07-09T00:56:05Z
- 关闭时间：-

#### 正文

```text
### 技术路线图

- 将PyTorch投入生产的5个常见错误

https://mp.weixin.qq.com/s/uYxtKevL_HXub9SHX0ea-A
为了加速PyTorch模型，你需要将它切换到eval模式。它通知所有层在推理模式下使用batchnorm和dropout层(简单地说就是不使用dropout)。现在，有一个detach方法可以将变量从它的计算图中分离出来。
```

### #3 部署加速/BERT

- 链接：https://github.com/geekchen007/AIAC_MultimodalVideoSimilarity/issues/3
- 状态：OPEN
- 标签：-
- 作者：geekchen007
- 创建时间：2022-12-10T10:01:05Z
- 更新时间：2022-12-11T01:40:46Z
- 关闭时间：-

#### 正文

```text
模型推理加速系列｜04：BERT模型推理加速 TorchScript vs. ONNX
https://mp.weixin.qq.com/s?__biz=MzkwNjE2ODMxNQ==&mid=2247484019&idx=1&sn=7aa28cbf6153f4f9a0c96dfb5ed2169c&chksm=c0edd0e7f79a59f176995c92bc149f296d56fa3fa1cbe332732cd52338ba71a00c5ed29c0c9d&token=260584443&lang=zh_CN&scene=21#wechat_redirect
```

### #5 多标签分类label的预处理

- 链接：https://github.com/geekchen007/AIAC_MultimodalVideoSimilarity/issues/5
- 状态：OPEN
- 标签：-
- 作者：geekchen007
- 创建时间：2022-12-11T01:38:56Z
- 更新时间：2022-12-11T01:40:00Z
- 关闭时间：-

#### 正文

~~~text
  # label encoder
  self.mlb = MultiLabelBinarizer()
  self.tag_list = set()
  with open(tag_file, encoding='utf-8') as fh:
      for line in fh:
          fields = line.strip().split('\t')
          self.tag_list.add(int(fields[0]))
  self.mlb.fit([self.tag_list])
https://github.com/geekchen007/AIAC_MultimodalVideoSimilarity/blob/main/AIAC_qq_browser_2021_task1_rank01/job2/data/record_trans.py#:~:text=%23%20label%20encoder,.tag_list%5D)
~~~

### #4 编程及代码分析总结

- 链接：https://github.com/geekchen007/AIAC_MultimodalVideoSimilarity/issues/4
- 状态：OPEN
- 标签：-
- 作者：geekchen007
- 创建时间：2022-12-10T10:07:29Z
- 更新时间：2022-12-10T10:09:27Z
- 关闭时间：-

#### 正文

```text
### 编程习惯
- VSCODE的TODO Tree，设置自定义标识过滤
- 多拆分函数，做单元测试

### 单元测试
- mediapipe
和源码混在一起的文件夹
abc.cc
abc_test.cc # TEST开头的程序
https://github.com/google/mediapipe/tree/master/mediapipe/examples/desktop/autoflip/calculators

- openmmlab/mmcv
单独的test文件夹
abc.py
test_abc.py #pytest
https://github.com/open-mmlab/mmcv/tree/master/tests

### 代码分析

Pycharm的coverrage来查看相关代码，去除冗余代码
Pycharm的性能测试分析瓶颈
pycharm可以限制运行的最大内存
```
