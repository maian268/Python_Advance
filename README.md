# NutriScope – Phân tích dinh dưỡng thực phẩm đóng gói (Open Food Facts)

Đồ án môn Lập trình Python nâng cao.

## Cấu trúc
- `NutriScope_OpenFoodFacts_PythonNangCao.ipynb` – notebook thu thập, làm sạch, phân tích
- `data/` – dữ liệu đã xuất từ notebook (CSV)
- `app.py` – ứng dụng web Streamlit
- `requirements.txt`

## Chạy ứng dụng
```bash
pip install -r requirements.txt
streamlit run app.py
```

## Triển khai
Đẩy repo lên GitHub, vào https://share.streamlit.io, chọn repo `Python_Advance`, file chính `app.py`.

## Lưu ý dữ liệu
Dữ liệu cộng đồng từ Open Food Facts (ODbL), có thể thiếu hoặc không đồng nhất; kết quả chỉ mô tả tập mẫu.
