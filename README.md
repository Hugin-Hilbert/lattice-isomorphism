# Lattice Isomorphism via Positive Inner Products

[阅读论文 PDF](paper.pdf) · [单文件 LaTeX 源稿](paper.tex)

给定两个秩为 *n* 的正定有理 Gram 矩阵 <i>G</i><sub>1</sub> 和 <i>G</i><sub>2</sub>，格同构问题要求找到满足下式的整幺模矩阵 <i>U</i>。

<p align="center"><i>U</i><sup>T</sup> <i>G</i><sub>2</sub> <i>U</i> = <i>G</i><sub>1</sub></p>

**主定理**　设输入总位长为 *B*。本研究稿给出的单侧随机位时间上界为

<p align="center">2<sup>3<i>n</i>/2 + <i>o</i>(<i>n</i>)</sup> · poly(<i>B</i>)</p>

两格同构时，算法以至少 2/3 的概率返回等距见证。两格不同构时，算法绝不接受。在同一时间界内还可高概率求得源格自同构群的生成元。

## 证明导读

在一次秩为 *d* 的递归中，算法用同一个门槛 *d*/5 限制严格邻居的张成秩，并决定何时停止投影。对投影后仍继续的步骤，相邻两次选角的余弦满足 *b* ≤ *a*/(1 + *a*)。从 *a* ≤ 1/2 出发，就能用 1/2、1/3、1/4、… 统一估计所有这类步骤的代价。

| 章节 | 内容 |
| --- | --- |
| 第 1–3 节 | 主定理、双侧抽样、投影最短层与正内积递推 |
| 第 4–6 节 | 有限有理矩阵群、相邻旗标与满秩子格传送 |
| 第 7–8 节 | 按维数计算开销，用有理上下界和级数余项核对常数 |
| 第 9 节 | 递归树总时间、坐标位长和成功概率 |

## 独立编译

只需将 `paper.tex` 放在空目录，在安装常用宏包的 TeX Live 环境中运行两次 `pdflatex paper.tex`。参考文献和全部数值推导均在源稿内，无需额外的文献库、脚本或证书文件。

## English

This research manuscript gives a one-sided randomized algorithm for lattice isomorphism on positive definite rational Gram matrices. It recovers a witness and, with high probability, generators of the source automorphism group. The [PDF](paper.pdf) contains the proofs and numerical estimates. The [LaTeX source](paper.tex) builds with two passes of pdfLaTeX.

The English exposition and proof consolidation were prepared with assistance from OpenAI Codex.
