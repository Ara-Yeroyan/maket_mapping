# 🗺️ End-to-End System for Mapping Physical Maket Images to Real-World Coordinates

## 🎯 Objective

This project develops a complete pipeline that, given:

- A **physical maket** (architectural model) of a city or region  
- A series of **high-resolution images** of the maket  
- A **small set of reference buildings** with known real-world coordinates  

Can:

1. Reconstruct a **3D digital model** of the maket  
2. **Map** the model's coordinate system to real-world geography  
3. Enable **inference**: estimate the real-world location of an object selected in a new image

---

## 📸 1. Data Collection

### 1.1 Image Capture Recommendations

- **Photos**: Capture 40–100 high-resolution images  
- **Camera**: DSLR, mirrorless, or smartphone (≥12MP)  
- **Angles**:
  - Move in a semi-spherical arc around the maket  
  - Include top-down, 45°, and side perspectives  
- **Overlap**: Ensure 60–80% overlap between photos  
- **Lighting**:
  - Use diffuse/soft lighting
  - Avoid harsh shadows and reflections (prefer matte surfaces)

### 1.2 Reference Points

- Identify 3–5 buildings that exist both on the maket and in the real world  
- For each:
  - Capture a clear image on the maket
  - Record real-world coordinates (lat/lon or projected format like UTM)

---

## 🧱 2. 3D Reconstruction (Digital Maket Model)

### 2.1 Recommended Tools

- 📷 [COLMAP](https://colmap.github.io/) – Structure-from-Motion + Multi-View Stereo  
- 🔄 [OpenMVG + OpenMVS](https://github.com/openMVG/openMVG) – Alternative open-source pipeline

### 2.2 Pipeline Steps

1. **Feature Extraction & Matching**: SIFT or SURF  
2. **Structure-from-Motion (SfM)**: Estimates camera poses and sparse point cloud  
3. **Multi-View Stereo (MVS)**: Builds dense point cloud or mesh  
4. **Export**: To formats like `.PLY`, `.OBJ`, or `.NVM`

### 2.3 Output

- A dense 3D mesh or point cloud of the maket  
- Camera parameters for each input image

---

## 🌐 3. Mapping to Real-World Coordinates

### 3.1 Alignment

- Select 3D coordinates of reference buildings (from model or manually)  
- Map to their real-world GPS/GIS coordinates

### 3.2 Coordinate Transformation

- **Model**: Affine (scale, rotation, translation); or projected systems (e.g. UTM)
- **Fitting**:
  - Least squares estimation (`scipy.optimize.least_squares`)  
  - RANSAC if references are noisy  
- **Transform Libraries**:
  - [`pyproj`](https://pyproj4.github.io/pyproj/) for coordinate systems

---

## 🔍 4. Inference Pipeline

### 4.1 New Image Input

- User captures a new image of the maket  
- System localizes the camera using COLMAP model (PnP + RANSAC)  
- Object selection: manual click or detection model (e.g. YOLO, DETR)

### 4.2 3D Back-Projection

- Use camera pose to back-project selected pixel into 3D space  
- Transform 3D coordinates to real-world (using previously fitted model)

### 4.3 Output

- Estimated real-world coordinates (latitude/longitude or UTM)

---

## ⚙️ 5. System Requirements & Performance

### 5.1 Hardware

| Component | Requirement |
|----------|-------------|
| RAM | 16–32 GB recommended |
| GPU | Optional but speeds up dense MVS |
| Storage | ~2–5 MB/image; 100–500 MB/model |

### 5.2 Performance Estimates

| Task                         | Estimated Time |
|-----------------------------|----------------|
| 3D reconstruction (one-time)| 10–60 min       |
| Camera pose estimation      | 1–5 sec         |
| Object → GPS coordinate     | < 1 sec         |

### 5.3 Optional Enhancements

- Object detection (YOLO, DETR, etc.)  
- Web UI using FastAPI or Streamlit  
- Object/building database integration

---

## 📚 References

- 📘 [COLMAP Documentation](https://colmap.github.io/)  
- 📷 [Photogrammetry Tutorial](https://learnopengl.com/Guest-Articles/2021/Photogrammetry)  
- 🛠️ [OpenMVS](https://cdcseacave.github.io/openMVS/)  
- 🌍 [PROJ Coordinate Transforms](https://proj.org/)

---

## 📦 Deliverables

Upon image and reference data upload:

- Python scripts for:
  - COLMAP automation
  - Coordinate transformation and alignment
  - Inference from new input image
- Optional CLI or Web UI
- JSON-based config for known reference mappings
