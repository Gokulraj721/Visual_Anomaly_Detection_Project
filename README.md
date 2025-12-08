# Visual Anomaly Detection Project

## 🎯 Objective

This project demonstrates **Visual Anomaly Detection** using a **Convolutional Autoencoder**.  
It identifies defects in industrial objects (e.g., screws, bottles, capsules) by comparing the **original image** with its **reconstructed version**.  

- If reconstruction error is **high** → the object is flagged as **Anomalous**.  
- If reconstruction error is **low** → the object is considered **Normal**.  

### Why it matters
This technique is widely used in:
- Manufacturing quality control
- Medical imaging anomaly detection
- Automated inspection systems

By automating defect detection, this project reduces manual inspection effort and improves reliability in production pipelines.

---

## 📂 Folder Structure

```text
Visual_Anomaly_Detection/
├── app/                     # Streamlit dashboard for live anomaly detection
│   └── streamlit_app.py     # Upload image, view reconstruction, anomaly score
│
├── notebooks/               # Jupyter notebooks for training and inference
│   ├── Model_Training.ipynb # Autoencoder training pipeline
│   └── Demo_Inference.ipynb # Single image anomaly test
│
├── src/                     # Core Python modules
│   ├── model.py             # Autoencoder architecture
│   ├── train.py             # Training loop and optimizer
│   ├── inference.py         # Prediction and scoring
│   └── data_loader.py       # Dataset loading and preprocessing
│
├── data/                    # Processed dataset (hosted externally)
│   └── processed/           # Place downloaded dataset here
│
├── notebooks/Checkpoints/   # Model weights (hosted externally)
│   └── model_f/             # Place best_model.pth here
│
├── anomaly_env/             # Python virtual environment (optional)
├── outputs/                 # Optional results and logs
├── requirements.txt          # Python dependencies
└── README.md                 # Project documentation



📥 Data & Model Download

Due to GitHub’s file size limits, the full dataset and model weights are hosted externally.

- **Google Drive Folder (contains everything):**  
  🔗 [Copy and paste the link into webopage]
(https://drive.google.com/drive/folders/1h9GMYCA9EdbtUhAgMDqOa_iUnyIECKiS?usp=drive_link)


After downloading:
- Place the dataset under:  

data/processed/ - Place the model weights at:  

notebooks/Checkpoints/model_f/best_model.pth


---

## ⚙️ Setup Instructions

1. **Clone the repository:**
 git clone https://github.com/Gokulraj721/Visual_Anomaly_Detection_Project.git
 cd Visual_Anomaly_Detection_Project

2. **Create virtual environment:
python -m venv anomaly_env
anomaly_env\Scripts\activate

3. *Install dependencies:
pip install -r requirements.txt

🚀 How to Run
🔧 Training (optional)
Open notebooks/Model_Training.ipynb

Run all cells to train the autoencoder on your dataset

🧪 Inference
Open notebooks/Demo_Inference.ipynb

Set img_path to a test image from data/processed/test/

Run all cells to get anomaly score and verdict

📊 Streamlit Dashboard

<img width="955" height="842" alt="image" src="https://github.com/user-attachments/assets/7d1cc76c-3878-4d5f-bcab-357ee9f41319" />


cd app
streamlit run streamlit_app.py

Upload an image

View original vs reconstructed image

See anomaly score and verdict

📊 Example Output
Anomaly Score: 0.0021

Verdict: Normal

Visualization: Side-by-side comparison of original and reconstructed image

🧠 How It Works

The autoencoder learns to reconstruct normal images.

During inference, reconstruction error is calculated:
error = MSE(original, reconstructed)

If error > threshold → image is flagged as Anomalous

📌 Notes
Threshold tuning: You can adjust the anomaly threshold in streamlit_app.py or inference.py

Paths: All paths are relative for portability

Large assets: Hosted externally to keep GitHub repo lightweight

🤝 Contributing
Modular code in src/

Training and inference in notebooks/

Deployment via Streamlit in app/

Future enhancements:

Error heatmaps

Batch inference with CSV export

Threshold slider in Streamlit
