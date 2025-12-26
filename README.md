# Detect Curved Lane Lines Using HSV Filtering and Sliding Window Search


This project focuses on detecting **curved lane lines** in road images or video streams using **computer vision techniques**. The approach combines **HSV color space filtering** with a **sliding window search algorithm** to accurately identify lane boundaries, even on curved roads.

The system is suitable for learning and experimentation in **autonomous driving**, **ADAS**, and **image processing** applications.

<img width="1114" height="622" alt="image" src="https://github.com/user-attachments/assets/c7c8d367-7d38-4405-b092-7929d9ff8d07" />
<img width="1118" height="626" alt="image" src="https://github.com/user-attachments/assets/b3e8c7d2-91ee-4bb7-800b-550b0401f4e3" />
<img width="1113" height="616" alt="image" src="https://github.com/user-attachments/assets/a6762cb7-8024-4a96-8006-953de01a21ec" />
<img width="1159" height="345" alt="1" src="https://github.com/user-attachments/assets/117ef697-dbf5-433b-91bf-f2418abf5b51" />
<img width="1159" height="345" alt="2" src="https://github.com/user-attachments/assets/90feb70f-a85e-4633-b66c-bab7d7d8bc28" />
<img width="1159" height="345" alt="3" src="https://github.com/user-attachments/assets/2b605d14-5e88-4988-89c9-2feeb0571e51" />
<img width="7248" height="1331" alt="5" src="https://github.com/user-attachments/assets/62d571ba-71f4-4156-a8ed-6afd9808768b" />


## 🧠 Key Concepts Used

* Computer Vision
* HSV Color Space Filtering
* Binary Image Thresholding
* Perspective Transform (Bird’s Eye View)
* Histogram Analysis
* Sliding Window Search
* Polynomial Curve Fitting


## ⚙️ Methodology

### 1. Image Preprocessing

* Convert the input image from **RGB to HSV color space**
* Apply color thresholds to isolate lane colors (e.g., white and yellow)
* Generate a binary mask highlighting lane pixels

### 2. Perspective Transformation

* Apply a **bird’s-eye view transformation** to simplify lane detection
* Makes curved lanes easier to track vertically

### 3. Histogram-Based Lane Initialization

* Compute a histogram of the lower half of the binary image
* Identify starting positions of left and right lanes

### 4. Sliding Window Search

* Use multiple sliding windows from bottom to top
* Track lane pixels within each window
* Recenter windows dynamically based on detected pixels

### 5. Curve Fitting

* Fit a **second-order polynomial** to detected lane pixels
* Smoothly represent curved lane lines

### 6. Visualization

* Overlay detected lane curves back onto the original image
* Display lane boundaries clearly for interpretation



## 🛠️ Technologies Used

* Python
* OpenCV
* NumPy
* Matplotlib


## 📊 Results

* Successfully detects **curved lane lines**
* Works under varying lighting conditions
* Robust against moderate noise and shadows

*(Performance may vary depending on camera quality and road conditions.)*



## 🚗 Applications

* Autonomous Driving Systems
* Advanced Driver Assistance Systems (ADAS)
* Lane Departure Warning Systems
* Computer Vision Learning Projects



## 📌 Limitations

* Performance may degrade under extreme lighting or worn lane markings
* Requires proper HSV threshold tuning for different environments



## 📜 License

This project is for **educational and research purposes**. You are free to modify and extend it.


## 👤 Author

**HOSEN ARAFAT**  

**Software Engineer, China**  

**GitHub:** https://github.com/arafathosense

**Researcher: Artificial Intelligence, Machine Learning, Deep Learning, Computer Vision, Image Processing**


