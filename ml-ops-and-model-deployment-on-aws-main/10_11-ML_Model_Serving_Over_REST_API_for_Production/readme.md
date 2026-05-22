# Installation

```bash
pip install uvicorn
pip install fastapi
```

# Running the Server

```bash
uvicorn main:app --reload  # On Ubuntu
python -m uvicorn main:app --reload  # On Windows
```

# Configuring Server Options

- **Change Port**:

  ```bash
  uvicorn main:app --reload --port 8000
  ```

- **Change Host**:
  ```bash
  uvicorn main:app --reload --host 0.0.0.0 --port 8000
  ```

# What is a Route in FastAPI?

- A route is a decorator used to define the URL path and the type of HTTP request it accepts.

# Types of HTTP Requests

- **GET**: Retrieves data from the server. Should not change server state.
- **POST**: Submits data to be processed by the server, potentially changing server state.
- **PUT**: Updates a resource with new data, typically replaces the entire resource.
- **DELETE**: Removes a specified resource.

[Learn more about HTTP methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)

# HTTP Response Status Codes

- **200 OK**: Request processed successfully.
- **202 Accepted**: Request accepted but not yet processed.
- **204 No Content**: Request processed successfully with no content returned.
- **400 Bad Request**: The request could not be processed due to client error.
- **404 Not Found**: The requested resource could not be found.
- **500 Internal Server Error**: A generic error occurred on the server.
- **503 Service Unavailable**: The server cannot handle the request at the moment.

[Learn more about HTTP status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)

# What is Pydantic?

- Pydantic is a Python library for data validation, ensuring data sent to the server meets expected formats.
- Example: If a server expects an integer but receives a string, Pydantic will raise an error.

# Server Types

- **ASGI (Asynchronous Server Gateway Interface)**:
  - A standard interface for asynchronous web servers and Python applications.
  - Supports both synchronous and asynchronous frameworks like Django and FastAPI.

- **WSGI (Web Server Gateway Interface)**:
  - A standard interface between web servers and Python web applications.
  - Provides a way for web servers to communicate with Python applications.

# Synchronous vs Asynchronous Programming

- **Synchronous**:
  - Executes code sequentially, blocking the thread until execution completes.
  - Processes one task at a time in a single thread.

- **Asynchronous**:
  - Executes code concurrently, allowing multiple tasks to run without blocking.
  - Utilizes multiple threads or events to handle tasks concurrently.

---

--- work folow

1. Workflow: Phân tích Cảm xúc (Sentiment Analysis)
   Dùng để phân loại review phim (ví dụ: Tích cực/Tiêu cực).

Giao diện (Streamlit):

Bạn nhập nội dung review vào st.text_area.

Bạn nhấn nút "Predict".

Streamlit đóng gói nội dung vào JSON: {"text": ["nội dung bạn nhập"], "user_id": "..."}.

Truyền tải: Gửi yêu cầu HTTP POST tới địa chỉ /api/v1/sentiment_analysis.

Xử lý (FastAPI):

sentiment_model (đã được tải sẵn vào RAM) nhận văn bản.

Inference: Pipeline chuyển văn bản sang dãy số -> TinyBERT dự đoán nhãn.

API tính toán prediction_time (thời gian mô hình xử lý).

Kết quả: Trả về JSON: {"labels": ["positive"], "scores": [0.98], "prediction_time": 50}. Streamlit nhận và hiển thị lên màn hình.

2. Workflow: Phân loại Tin thảm họa (Disaster Classifier)
   Dùng để phát hiện các tweet khẩn cấp (ví dụ: báo cháy, báo lũ).

Giao diện (Streamlit):

Bạn nhập tweet vào st.text_area.

Bạn nhấn nút "Predict".

Streamlit đóng gói nội dung vào JSON: {"text": ["tweet khẩn cấp"], "user_id": "..."}.

Truyền tải: Gửi yêu cầu HTTP POST tới địa chỉ /api/v1/disaster_classifier.

Xử lý (FastAPI):

tweeter_model (cũng là TinyBERT nhưng train trên dữ liệu thảm họa) nhận văn bản.

Inference: Mô hình quét các từ khóa quan trọng và ngữ cảnh. Nếu thấy các từ như "flood", "fire", "emergency", nó sẽ dự đoán nhãn là disaster.

Kết quả: Trả về JSON: {"labels": ["disaster"], "scores": [0.92], "prediction_time": 45}. Streamlit nhận và hiển thị cảnh báo cho bạn.

3. Workflow: Phân loại Tư thế (Pose Classifier)
   Dùng để phân loại dáng người từ hình ảnh (ví dụ: đang đứng, đang chạy).

Giao diện (Streamlit):

Bạn upload ảnh từ máy hoặc nhập URL.

Nếu upload: Hệ thống lưu tạm, đẩy lên S3, nhận về URL ảnh trên S3.

Streamlit đóng gói URL: {"url": ["https://s3-link-anh.jpg"], "user_id": "..."}.

Truyền tải: Gửi yêu cầu HTTP POST tới địa chỉ /api/v1/pose_classifier.

Xử lý (FastAPI):

pose_model (kiến trúc ViT) nhận URL.

Tải ảnh: Pipeline tự động tải ảnh về từ URL đó.

Tiền xử lý: image_processor resize ảnh về kích thước 224x224 và chuẩn hóa (Normalize) các giá trị pixel.

Inference: ViT "nhìn" bức ảnh, so sánh các "patch" của nó với kiến thức đã học để đoán tư thế người.

Kết quả: Trả về JSON: {"labels": ["standing"], "scores": [0.95], "prediction_time": 250}. Streamlit hiển thị tư thế người lên giao diện.
