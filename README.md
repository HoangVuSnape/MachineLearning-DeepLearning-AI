# Machine Learning, Deep Learning và AI

Kho notebook Python và tài liệu học tập về phân tích dữ liệu, học máy, học sâu và trí tuệ nhân tạo. Thư mục `Knowledge/` tập hợp bài thực hành theo chủ đề. Thư mục `Project/` chứa đồ án, bài thi và notebook thử nghiệm.

## Bài thực hành

| Chủ đề | Nội dung |
| --- | --- |
| [NumPy, pandas và Matplotlib](Knowledge/Pandas_Numpy_Matplotlib/) | Thao tác mảng, xử lý dữ liệu dạng bảng và vẽ biểu đồ. |
| [Machine Learning](Knowledge/ML/) | Hồi quy, phân loại, k-NN, phân cụm, perceptron và các bài về overfitting. |
| [Deep Learning với PyTorch](Knowledge/DL_Pytorch/) | Tensor, đạo hàm tự động, dataset và phép biến đổi dữ liệu. |
| [Thị giác máy tính](Knowledge/ComputerVision/) | Xử lý ảnh với Pillow và OpenCV, lọc ảnh và tăng cường dữ liệu. |
| [Xử lý ngôn ngữ tự nhiên](Knowledge/NaturalLanguagePreprocessing/) | Tiền xử lý văn bản, biểu diễn từ và phân loại văn bản, bao gồm phân loại đa nhãn. |
| [Titanic](Knowledge/Titanic_survive/) và [Giá nhà](Knowledge/PricesHousing/) | Bài toán dự đoán khả năng sống sót và giá nhà với dữ liệu CSV đi kèm. |

## Đồ án và bài thi

| Thư mục | Nội dung |
| --- | --- |
| [Giữa kỳ Machine Learning – TDTU](Project/ML-Midterm-TDTU/) | Chọn đặc trưng theo tương quan và phân loại trên dữ liệu Wisconsin Breast Cancer. |
| [Cuối kỳ Machine Learning – TDTU](Project/ML-Final-TDTU/) | Bài tập về học sâu, overfitting và dữ liệu đánh giá anime. |
| [Cuối kỳ AI – TDTU](Project/AI-Final-TDTU/source/) | Tìm kiếm đối kháng, bài toán thỏa mãn ràng buộc, tác tử logic và học máy. |
| [DeepSORT và YOLOv9](Project/DeepSort_Yolo_v9/) | Thư mục thử nghiệm có notebook kiểm tra PyTorch. |

## Chạy notebook

Từ thư mục gốc của kho, tạo môi trường Python 3.12 và khởi động JupyterLab. Nếu đã dùng môi trường Codex Cloud được thiết lập cho kho này, dùng Python tại `/workspace/.venv-notebooks/bin/python` để khởi động JupyterLab.

```bash
python3 -m venv .venv
.venv/bin/python -m pip install jupyterlab ipykernel numpy pandas matplotlib seaborn scikit-learn openpyxl
.venv/bin/python -m jupyterlab
```

1. Mở [notebook NumPy cơ bản](Knowledge/Pandas_Numpy_Matplotlib/numpy_basic.ipynb) hoặc [notebook pandas cơ bản](Knowledge/Pandas_Numpy_Matplotlib/pandas_basic.ipynb) và chọn kernel Python của môi trường vừa tạo.
2. Với các bài dùng dữ liệu cục bộ, giữ nguyên cấu trúc thư mục và chạy notebook từ thư mục chứa tệp `.ipynb` để các đường dẫn tương đối trỏ đúng dữ liệu.
3. Với các bài chuyên sâu, xem phần import và các ô thiết lập trước khi chạy. Tùy notebook, bạn có thể cần PyTorch và torchvision, TensorFlow, OpenCV hoặc thư viện NLP. Một số bài cần tải thêm dữ liệu hoặc chỉnh lại đường dẫn vốn dành cho Windows hoặc Google Colab.

Notebook [AdversarialSearch](Project/AI-Final-TDTU/source/AdversarialSearch.ipynb) cần tệp `minimax.txt` trong cùng thư mục. Kho hiện chưa có tệp này.
