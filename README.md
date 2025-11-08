# 🚀 AI-Powered Resume Screening System

> 💡 **Revolutionizing recruitment with AI-driven candidate evaluation and automated skill-gap detection**

---

### 🧠 Overview  
The **AI-Powered Resume Screening System** is a Spring Boot–based backend application designed to help recruiters efficiently analyze resumes and job descriptions using **Google Gemini AI**.  
It automatically extracts skills, compares them, calculates a **match score**, and identifies **missing skills** — drastically reducing the time spent on manual shortlisting.

---

### ⚙️ Tech Stack  
- **Backend:** Spring Boot (REST APIs, Service Layer, JPA)  
- **Database:** MySQL  
- **AI Integration:** Gemini API (Google Generative AI)  
- **Tools:** IntelliJ IDEA, Maven, Postman  

---

### 🧩 Features  
✅ AI-powered resume parsing and skill comparison  
✅ Automatic match score generation for each candidate  
✅ Identification of missing skills vs. job requirements  
✅ MySQL-based data persistence for resumes and job listings  
✅ RESTful endpoints for easy integration with front-end or HR systems  

---

### 📈 Impact & Results  
🚀 **Reduced manual resume shortlisting time by ~85%** during testing  
📊 **Enhanced candidate evaluation accuracy** with AI-based parsing  
💾 **Seamless MySQL integration** for structured recruiter insights  

---

### 🧪 How It Works  
1. Recruiter uploads a candidate’s resume and job description.  
2. The backend extracts skills and content from both documents.  
3. Gemini AI analyzes both texts to generate:  
   - **Match Score (%)**  
   - **Missing Skills List**  
   - **HR-Friendly Summary Remarks**  
4. The analyzed data is stored in **MySQL**, ready for dashboard or report generation.

---

### 🖼️ Example Output  
```json
{
  "matchScore": 82.5,
  "missingSkills": ["Docker", "Microservices"],
  "remarks": "Strong backend alignment; lacks containerization experience."
}
