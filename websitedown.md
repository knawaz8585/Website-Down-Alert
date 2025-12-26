# 🚨 Website Down Alert – n8n Workflow

This project is an **n8n automation workflow** that continuously monitors a website and sends an **email alert** when the website goes down.

It is useful for:
- Website monitoring
- Basic uptime alerts
- Learning real-world n8n automation

---

## 🔧 Workflow Overview

The workflow works in the following steps:

1. **Schedule Trigger**
   - Runs automatically at a fixed time interval (every few minutes).

2. **HTTP Request**
   - Sends a request to the target website URL.
   - Receives the full HTTP response including status code.

3. **IF Condition**
   - Checks the HTTP status code.
   - If status code is `200` → Website is **UP**
   - If status code is not `200` → Website is **DOWN**

4. **Set Node**
   - Sets status message:
     - `website up`
     - `website down`

5. **Gmail Node**
   - Sends an email alert when the website is **DOWN**.

---

## 📂 Files Included

- `Website-Down-Alert.json`  
  → n8n exported workflow file

---

## ⚙️ How to Use This Workflow

### 1️⃣ Import Workflow in n8n
- Open n8n
- Click **Import**
- Upload `Website-Down-Alert.json`

### 2️⃣ Update Website URL
- Open **HTTP Request** node
- Replace:

