# digit-multiplication-sequence

末两位相乘追加序列：两位十进制数（10～99，共 90 个种子）全空间穷举的周期性与吸引子分析，配套标准教学与开源模板案例。

## 问题定义

种子为两位正整数 `s₀ ∈ {10, …, 99}`。重复执行：读取当前字符串最后两位 `a, b`，计算乘积 `p = a × b`，把 `p` 的十进制字符串直接追加到末尾。

## 全空间基准结论（90 个种子）

| 吸引子类型 | 循环节 / 终点 | 周期长度 | 种子数量 | 占比 |
|---|---|---|---|---|
| 主循环 | 12248326 | 8 | 59 | 65.6% |
| 零吸收环 | 0（全零） | 1 | 30 | 33.3% |
| 不动点 | 1（全一） | 1 | 1 | 1.1% |

## 目录结构

```
digit-multiplication-sequence/
├── README.md                                          # 项目说明与快速运行指南
├── digit_mult_lab.py                                  # 标准实验参考实现（含 assert 自动核验）
├── digit_multiplication_sequence_paper.docx           # 完整探究论文（含 59 种子入环对照表）
├── tests/
│   └── test_sequences.py                              # 单元测试与 90 种子回归基准
└── docs/
    └── digit_multiplication_standard_template_case.docx  # 标准教学与开源模板案例
```

## 运行

零第三方依赖，Python 3 即可：

```bash
# 运行参考实现，核验全空间 90 个种子的分类断言
python3 digit_mult_lab.py

# 运行单元测试（pytest）
python3 -m pytest tests/ -q
```

## 文档

- **探究论文**：`digit_multiplication_sequence_paper.docx`
- **标准教学与模板案例**：`docs/digit_multiplication_standard_template_case.docx`（含问题定义、教法对比、参考实现、作业评分标准与 59 种子回归基准对照表）
