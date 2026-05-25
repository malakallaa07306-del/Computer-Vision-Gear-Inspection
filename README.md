# Automated Gear Inspection System using Computer Vision ⚙️👁️

An automated quality control pipeline built with **OpenCV** and **Python** to inspect industrial gears on production conveyor belts. The system utilizes topological analysis to instantly classify perfect gears versus defective ones (broken teeth).

---

## 🛠️ System Architecture (IPO Model)

1. **Input & Pre-processing:** Image acquisition, Grayscale conversion, Gaussian blurring (noise reduction), and Binary Thresholding.
2. **Topological Analysis:** Boundary detection using Contours, establishing a reference envelop via Convex Hull, and isolating geometric variations using Convexity Defects.
3. **Verdict Gate:** A tuned safety threshold evaluates the defect's depth to automatically separate normal gear gaps from physical broken tooth defects.

---

## 🚀 How it Works & Results

### 1. Control Group (Perfect Gear Standard)
* **Status:** Passed `[PASS]`
* The system scans all 12 teeth, detects normal operational gaps, and clears the part without triggering false positives.

### 2. Defective Group (Broken Gear)
* **Status:** Failed `[FAIL]`
* The system instantly isolates the deep gap caused by the missing tooth, bounds it within a **Red Rectangle**, tags it as a `DEFECT`, and triggers a fail verdict.

---

## 💻 Tech Stack
* **Language:** Python 3
* **Libraries:** OpenCV (`cv2`), NumPy, Matplotlib
* **Environment:** Google Colab / VS Code
