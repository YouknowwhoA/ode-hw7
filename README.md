# ODE HW7 — Hodgkin-Huxley Model

ODE 课程作业：Hodgkin-Huxley 神经元模型的数值求解与行波（traveling wave）分析。

## 文件

| 路径 | 说明 |
|------|------|
| `hh_hw7_solver.py` | 主求解脚本 |
| `figures/space_independent_period.png` | 空间无关周期分析图 |
| `figures/traveling_wave_w_vs_period.png` | 行波 w vs period 图 |
| `assets/reference/notebook_cell_0.txt` | 原始 notebook 推导参考 |
| `assets/reference/pdfs/` | 中间 PDF 截图 |
| `assets/hw7_submission/` | 作业提交 PDF 及 figure |

## 运行

```bash
cd projects/ode_hw7
python3 hh_hw7_solver.py
```

依赖：`numpy`（标准库 `math` 亦被使用）。
