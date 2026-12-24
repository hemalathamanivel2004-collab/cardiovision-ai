# CardioVision AI

Experimental coronary artery segmentation from CT images (2D U-Net, PyTorch, Streamlit, Neon PostgreSQL).
It is an academic project, not clinically validated, and not for diagnosis.

## Deploy on Streamlit Community Cloud

1. Upload every file and folder here to the root of your GitHub repository, including `.streamlit/` and `models/best_model.pth`.
2. Create a free database at https://neon.tech and note the host, database, user and password.
3. At https://share.streamlit.io choose **Create app**, pick the repository and branch, and set the main file to `app.py`.
4. Open **Advanced settings**, select **Python 3.12**, and paste the secrets in the format of `.streamlit/secrets.toml.example`.
5. Click **Deploy**. The first build takes several minutes.

The app has no login. Use dummy patient details only, never real patient data.
Uploaded scans and results are lost when the app restarts; database records remain.

## Run on your computer

    pip install -r requirements.txt
    streamlit run app.py

Create `.streamlit/secrets.toml` from the example first.
