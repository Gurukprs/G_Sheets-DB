Here's a **beautifully formatted** `README.md` file for your **Google Sheets Database Module**. It includes **clear steps**, **code snippets**, and a **professional look**.  

---

# 📊 Google Sheets Database Module  
**Easily use Google Sheets as a database for your Node.js projects!**  
This module provides simple **CRUD (Create, Read, Update, Delete) operations** for Google Sheets.  

---

## 🚀 Features  
✅ **Store data** in Google Sheets like a database  
✅ **Read, Update, and Delete rows**  
✅ **Easy integration** with any Node.js project  
✅ **No SQL needed** – just a simple API  
✅ **Secure & Scalable**  

---

## 📦 Installation  
```sh
npm install googleapis dotenv
```

---

## 🛠️ Setup Instructions  

### **Step 1️⃣: Enable Google Sheets API**  
1. Go to **[Google Cloud Console](https://console.cloud.google.com/)**  
2. **Create a New Project** (or use an existing one)  
3. Navigate to **APIs & Services > Library**  
4. **Enable Google Sheets API** & **Google Drive API**  

---

### **Step 2️⃣: Get API Credentials**  
1. Navigate to **APIs & Services > Credentials**  
2. Click **Create Credentials** → **Service Account**  
3. Assign **Editor** role  
4. Download the **JSON key file**  
5. Rename it to `credentials.json` and place it in your project  

---

### **Step 3️⃣: Share Your Google Sheet**  
1. Open your **Google Sheet**  
2. Click **Share**  
3. Add the **Service Account Email** (found in `credentials.json`)  
4. Give **Editor Access**  

---

### **Step 4️⃣: Create the Google Sheets Module**  
📌 **Create a file** `googleSheets.js` and add the following code:  

```javascript
const { google } = require("googleapis");
const fs = require("fs");
const path = require("path");

class GoogleSheetsDB {
  constructor(credentialsPath, spreadsheetId, sheetName) {
    this.credentialsPath = credentialsPath;
    this.spreadsheetId = spreadsheetId;
    this.sheetName = sheetName;
    this.auth = null;
    this.sheets = null;
    this.init();
  }

  async init() {
    const credentials = JSON.parse(fs.readFileSync(path.resolve(this.credentialsPath), "utf-8"));
    this.auth = new google.auth.GoogleAuth({
      credentials,
      scopes: ["https://www.googleapis.com/auth/spreadsheets"],
    });
    this.sheets = google.sheets({ version: "v4", auth: this.auth });
  }

  async addRow(data) {
    try {
      await this.sheets.spreadsheets.values.append({
        spreadsheetId: this.spreadsheetId,
        range: `${this.sheetName}!A:Z`,
        valueInputOption: "RAW",
        resource: { values: [data] },
      });
      return { success: true, message: "Data added successfully!" };
    } catch (error) {
      return { success: false, message: "Error adding data", error };
    }
  }

  async getRows() {
    try {
      const response = await this.sheets.spreadsheets.values.get({
        spreadsheetId: this.spreadsheetId,
        range: `${this.sheetName}!A:Z`,
      });
      return response.data.values || [];
    } catch (error) {
      return [];
    }
  }

  async updateRow(rowIndex, newData) {
    try {
      await this.sheets.spreadsheets.values.update({
        spreadsheetId: this.spreadsheetId,
        range: `${this.sheetName}!A${rowIndex + 1}:Z${rowIndex + 1}`,
        valueInputOption: "RAW",
        resource: { values: [newData] },
      });
      return { success: true, message: "Data updated successfully!" };
    } catch (error) {
      return { success: false, message: "Error updating data", error };
    }
  }

  async deleteRow(rowIndex) {
    try {
      await this.sheets.spreadsheets.batchUpdate({
        spreadsheetId: this.spreadsheetId,
        resource: {
          requests: [{ deleteDimension: { range: { sheetId: 0, dimension: "ROWS", startIndex: rowIndex, endIndex: rowIndex + 1 } } }],
        },
      });
      return { success: true, message: "Row deleted successfully!" };
    } catch (error) {
      return { success: false, message: "Error deleting data", error };
    }
  }
}

module.exports = GoogleSheetsDB;
```

---

### **Step 5️⃣: Use the Module in Your Project**  
📌 **Create** `server.js` and use the module:  

```javascript
const express = require("express");
const cors = require("cors");
const bodyParser = require("body-parser");
const GoogleSheetsDB = require("./googleSheets");

const app = express();
const PORT = 5000;

app.use(cors());
app.use(bodyParser.json());

const sheetsDB = new GoogleSheetsDB("credentials.json", "YOUR_SPREADSHEET_ID", "FormResponses");

app.post("/submit", async (req, res) => {
  const { name, email, rollNumber, teamMembers } = req.body;
  const response = await sheetsDB.addRow([name, email, rollNumber, teamMembers]);
  res.json(response);
});

app.get("/data", async (req, res) => {
  const data = await sheetsDB.getRows();
  res.json(data);
});

app.listen(PORT, () => console.log(`🚀 Server running on port ${PORT}`));
```

---

### **Step 6️⃣: Install Dependencies & Run**  
📌 Install required packages:  
```sh
npm install express googleapis cors body-parser dotenv
```

📌 Start your server:  
```sh
node server.js
```
or  
```sh
nodemon server.js  # if using nodemon
```

---

### **Step 7️⃣: Connect to React Frontend**
📌 **Example Form Submission using Axios:**  

```javascript
import React, { useState } from "react";
import axios from "axios";

const Form = () => {
  const [formData, setFormData] = useState({ name: "", email: "", rollNumber: "", teamMembers: "" });

  const handleChange = (e) => {
    setFormData({ ...formData, [e.target.name]: e.target.value });
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    try {
      const response = await axios.post("http://localhost:5000/submit", formData);
      alert(response.data.message);
    } catch (error) {
      alert("Error submitting form");
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input type="text" name="name" placeholder="Name" onChange={handleChange} required />
      <input type="email" name="email" placeholder="Email" onChange={handleChange} required />
      <input type="text" name="rollNumber" placeholder="Roll Number" onChange={handleChange} required />
      <input type="text" name="teamMembers" placeholder="Team Members" onChange={handleChange} required />
      <button type="submit">Submit</button>
    </form>
  );
};

export default Form;
```

---

### **Step 8️⃣: Deploy Your App**  
📌 **Backend Deployment Options:**  
- **Render** (free & easy)  
- **Railway**  
- **Vercel**  

📌 **Frontend Deployment:**  
- **Vercel**  
- **Netlify**  

📌 **Update the API URL** in React when deploying.

---

## 🎉 Done!  
Your Google Sheets database module is now ready to use! 🚀  

If you found this useful, **⭐ Star this repository!**  

---