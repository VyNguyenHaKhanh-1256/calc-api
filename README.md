---
title: Calc API - GitHub Actions CI/CD Lab
language: python
python_version: "3.12"
---

# Calc API (`calc-api`)

Dự án mẫu phục vụ bài thực hành xây dựng Pipeline CI/CD với GitHub Actions, Docker và GitHub Container Registry (`ghcr.io`).

## Cấu trúc thư mục

- `app.py`: HTTP server đơn giản chạy ở cổng `8000`, chứa hàm `add(a, b)`.
- `test_app.py`: Bộ kiểm thử đơn vị bằng `pytest`.
- `requirements.txt`: Khai báo `pytest==8.3.3`.
- `Dockerfile`: Đóng gói ứng dụng dựa trên `python:3.12-slim`.
- `.github/workflows/ci-cd.yml`: Pipeline CI/CD gồm 4 job (`test`, `build-and-push`, `deploy-staging`, `deploy-production`).

## Chạy và kiểm thử cục bộ

```bash
pip install -r requirements.txt
pytest -v
python app.py
```

Truy cập `http://localhost:8000` để kiểm tra kết quả: `Calc API is running! 2 + 3 = 5`.
