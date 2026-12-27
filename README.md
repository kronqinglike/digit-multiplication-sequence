# digit-multiplication-sequence

末两位相乘追加序列：两位十进制数（10～99，共 90 个种子）全空间穷举的周期性与吸引子分析（探究论文）。

## 问题定义

种子为两位正整数 `s₀ ∈ {10, …, 99}`。重复执行：读取当前字符串最后两位 `a, b`，计算乘积 `p = a × b`，把 `p` 的十进制字符串直接追加到末尾。

## 全空间基准结论（90 个种子）

| 吸引子类型 | 循环节 / 终点 | 周期长度 | 种子数量 | 占比 |
|---|---|---|---|---|
| 主循环 | 12248326 | 8 | 59 | 65.6% |
| 零吸收环 | 0（全零） | 1 | 30 | 33.3% |
| 不动点 | 1（全一） | 1 | 1 | 1.1% |

## 论文

- [`digit_multiplication_sequence_paper.docx`](digit_multiplication_sequence_paper.docx) — 完整探究论文，含 59 个主循环种子入环对照表。

## 配套工程

教学模板、参考实现与单元测试见独立仓库：[`kronqinglike/digit-multiplication-sequence-lab`](https://github.com/kronqinglike/digit-multiplication-sequence-lab)
