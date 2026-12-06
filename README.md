# Deep Understanding Of Deep Learning
Python code accompanying the course "A deep understanding of deep learning (with Python intro)"

Master deep learning in PyTorch using an experimental scientific approach, with lots of examples and practice problems.


See https://www.udemy.com/course/deeplearning_x/?couponCode=202502 for more details, preview videos, and to enroll in the full course.

## Environment Setup & Interactive Visualizations (Plotly v6)

This repository targets **Python 3.13** (`>=3.13,<3.14`), uses [`uv`](https://docs.astral.sh/uv/) for dependency management (`pyproject.toml` + `uv.lock`, with AMD ROCm 10.2.0 PyTorch wheels on Windows), and includes interactive **Plotly v6** (`plotly>=6.0.0,<7.0.0`, `anywidget`) companion visualizations alongside every original Matplotlib/Seaborn plot:

- **Setup:**
  ```bash
  uv sync
  ```
- **Interactive Plotly v6 cells:** Every Matplotlib/Seaborn plotting cell across all 124 plotting notebooks (370 cells total) is followed immediately by a self-contained sibling cell tagged `plotly-v6` (`# Plotly v6 interactive version`) that reuses the computed variables without re-running model training or data generation.


