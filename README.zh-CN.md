# 连续回避排列的局部模式频率

[English](README.md) · [数学研究目录](https://github.com/puzi12138/math-research/blob/main/README.zh-CN.md)

从长度为 *n*、连续回避 123、132、312 的排列中等概率抽取一个排列，再在它的 *n* − 2 个连续三项窗口中等概率抽取一个窗口。随着 *n* 趋于无穷，窗口的相对次序为 213、231、321 的概率依次趋于 **1/2、1/2、0**。在单个随机排列内，三者的经验频率也依概率收敛到这三个值。

321 窗口的出现概率渐近等于 *n* 的自然对数的倒数。整条排列中的 321 窗口数具有高斯波动，考察每个具体整数取值的概率时，两个奇偶类具有不同的权重。

## 证明

- [三种模式的极限频率与经验频率的收敛](proofs/consecutive-pattern-frequencies/proof.zh-CN.md)
- [321 窗口频率的首项常数](proofs/consecutive-pattern-frequencies/leading-constant.zh-CN.md)
- [321 窗口频率的 Lambert W 估计](proofs/consecutive-pattern-frequencies/lambert-estimate.zh-CN.md)
- [单点递增段数的高斯波动](proofs/consecutive-pattern-frequencies/singleton-fluctuations.zh-CN.md)
- [单点递增段数在同奇偶格点上的局部极限](proofs/consecutive-pattern-frequencies/local-limit.zh-CN.md)
- [321 窗口总数的奇偶加权局部极限](proofs/consecutive-pattern-frequencies/window-321-local.zh-CN.md)
- [异奇偶概率的余项与有限证书](proofs/consecutive-pattern-frequencies/parity-remainder.zh-CN.md)

## 复现计数

精确枚举和递推核验只用 Python 标准库。[复现说明](proofs/consecutive-pattern-frequencies/checks/README.md#简体中文)列有运行命令和有限长度的例子。
