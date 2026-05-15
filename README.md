# Major Project

# Project Setup

## Prerequisites

```bash
Node.js
pnpm
Python
pip
```

---

## Step 1: Navigate to Client Directory

```bash
cd client
```

---

## Step 2: Install Dependencies

```bash
pnpm install
```

---

## Step 3: Remove Existing Express Version

```bash
pnpm remove express
```

---

## Step 4: Install Express Version 4.21.2

```bash
pnpm add express@4.21.2
```

---

## Step 5: Run Development Server

```bash
pnpm dev
```

---

## Step 6: Build the Project

```bash
pnpm build
```

---

## Step 7: Start the Production Server

```bash
pnpm start
```

---

# Webcam Inference

## Step 8: Run Webcam Detection

```bash
python inferences/webcam.py --weights inferences/weights/best.pt --source 0
```

---

# Tech Stack

```bash
Frontend  : React / Vite
Backend   : Node.js
Package   : pnpm
ML Model  : YOLO
Language  : Python
```

---

# Notes

```bash
- Install all dependencies before running the project
- Ensure webcam access is enabled
- Verify weights file exists:
  inferences/weights/best.pt
```

---