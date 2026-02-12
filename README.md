### 🛍️⭐ Amazon Customer Review Prediction

📊 Sentiment & Rating Prediction using ML Ensemble (Soft Voting)

## 📌 Giới Thiệu

Dự án này xây dựng hệ thống dự đoán đánh giá (rating) của khách hàng Amazon dựa trên nội dung review, sử dụng:
📈 Linear Regression
🌳 Decision Tree
🌲 Random Forest
🚀 XGBoost
🤝 Soft Voting Ensemble
Sau đó triển khai thành Web Application để dự đoán realtime.

# 🎯 Mục Tiêu
Phân tích cảm xúc từ nội dung review
Dự đoán rating (1–5 sao)
So sánh hiệu suất các thuật toán ML
Kết hợp mô hình bằng Soft Voting
Triển khai hệ thống dự đoán qua Web

## 📦 Dataset
Dataset sử dụng: Amazon Reviews (~500,000 dòng)
📝 Text review
⭐ Rating (1–5)
🕒 Metadata khác (optional)
Dataset có thể lấy từ:
Kaggle
Amazon Open Data

## 🧠 Pipeline Hệ Thống
Raw Reviews
    ↓
Text Cleaning (lowercase, remove stopwords, punctuation)
    ↓
Vectorization (TF-IDF)
    ↓
Train/Test Split
    ↓
ML Models
    ↓
Soft Voting Ensemble
    ↓
Web Deployment

## 🛠 Công Nghệ Sử Dụng
Thành phần	Công nghệ
ML	Scikit-learn
Boosting	XGBoost
NLP	TF-IDF
Web	Flask / FastAPI
Visualization	Matplotlib / Seaborn

## 📂 Cấu Trúc Project
amazon-review-ml/
│
├── data/
│   └── amazon_reviews.csv
│
├── models/
│   ├── linear.pkl
│   ├── decision_tree.pkl
│   ├── random_forest.pkl
│   ├── xgboost.pkl
│   └── voting.pkl
│
├── app/
│   ├── app.py
│   ├── templates/
│
├── train.py
├── preprocess.py
├── requirements.txt
└── README.md

## 🔄 Tiền Xử Lý Dữ Liệu
Các bước xử lý:

Lowercase

Remove punctuation

Remove stopwords

Tokenization

TF-IDF vectorization

# Ví dụ:

from sklearn.feature_extraction.text import TfidfVectorizer

vectorizer = TfidfVectorizer(max_features=5000)
X = vectorizer.fit_transform(text_data)

## 🤖 Các Mô Hình Huấn Luyện
1️⃣ Linear Regression
Dự đoán rating dạng liên tục
Nhanh, baseline đơn giản

2️⃣ Decision Tree 🌳
Không yêu cầu scaling
Dễ overfit

3️⃣ Random Forest 🌲
Ensemble của nhiều cây
Giảm overfitting
Hiệu suất ổn định

4️⃣ XGBoost 🚀
Gradient Boosting mạnh mẽ
Hiệu suất cao nhất trong nhiều bài toán text

# 🤝 Soft Voting Ensemble

Kết hợp dự đoán từ:
Linear
Decision Tree
Random Forest
XGBoost

from sklearn.ensemble import VotingRegressor

voting = VotingRegressor([
    ('lr', lr_model),
    ('dt', dt_model),
    ('rf', rf_model),
    ('xgb', xgb_model)
])

Soft voting = trung bình dự đoán → cải thiện độ ổn định.

## 📊 Kết Quả Đánh Giá 
Model	RMSE	MAE
Linear	0.89	0.70
Decision Tree	0.95	0.74
Random Forest	0.78	0.62
XGBoost	0.74	0.58
🏆 Soft Voting	0.70	0.55

 📌 Soft Voting cho kết quả tốt nhất.

## 🌐 Triển Khai Web
Dùng Flask:

python app.py

Giao diện gồm:
Ô nhập review
Nút Predict
Hiển thị rating dự đoán (⭐)

## 🚀 Cải Tiến Tương Lai
🔥 Thử Logistic Regression (classification)
🧠 Dùng LSTM / Transformer (BERT)
📊 Triển khai API REST
☁ Deploy lên Render / AWS
📱 Làm mobile app

## ⚠️ Lưu Ý
Dataset 500k dòng cần RAM ≥ 8GB
XGBoost cần cài đúng phiên bản tương thích

👨‍💻 Tác Giả
👤 Lê Trần Duy 

🎓 NGUYEN TAT THANH University 

📧 Email: letranduy24503@gmail.com

⭐ Nếu thấy hữu ích

Hãy ⭐ repository để ủng hộ!
