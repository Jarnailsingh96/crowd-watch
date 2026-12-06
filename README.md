# 🛡️ CrowdWatch — Fest Ops (AI Real-Time Crowd Safety & Density Operations)

**Live Deployment:** [crowd-watch-azure.vercel.app](https://crowd-watch-azure.vercel.app)

Built during the **Code Fusion Hackathon at Lovely Professional University (LPU)**, **CrowdWatch (Fest Ops)** is an AI-powered crowd safety, predictive bottleneck forecasting, and stampede diversion command system designed for large-scale festivals, stadiums, and public venues.

---

## ✨ Core Capabilities

- **Dual-Feed Crowd Density Estimation (`CSRNet` + Homography):** Processes dual 1080p CCTV streams (`North Gate Turnstiles` & `Central Plaza / Food Court`) with 4-point ground homography calibration to measure true physical density (`ppl/m²`), rendering CSRNet density heatmaps, head points, and bounding boxes.
- **Predictive Early Warning & Breach Forecasting:** Monitors 60-second influx trend slopes (`+3.1 people/sec`) against UK HSE crowd safety thresholds to predict projected capacity breaches before crush conditions develop.
- **2D Spatial God-View & Stampede Diversion Routing:** Interactive venue radar mapping chokepoint widths (`3.2m Neck`, `2.8m Funnel`), real-time stampede relief paths (`Gate E-3 → East Lawn`), and exact distances to nearest fire extinguishers and security checkpoints.
- **Incident & Operator Audit Trail:** Chronological warning log with steward SOP radio response actions, operator observation notes, Firebase sync, and one-click **CSV Audit Export**.
- **Built-In Model & Runtime Benchmark:** Validates `14.2% WAPE` accuracy (ShanghaiTech Fest-Split) and `10.8 inferences/sec` throughput on Apple Silicon.

---

## 🛠️ Tech Stack

- **Frontend:** TypeScript, React, Vite, Tailwind CSS
- **AI / Computer Vision:** CSRNet Dilated-CNN Density Estimation, 4-Point Homography Calibration, Real-Time Trend Slope Forecasting
- **Backend & Hosting:** Firebase, Vercel (`crowd-watch-azure.vercel.app`)
