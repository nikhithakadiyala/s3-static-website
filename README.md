# 🌐 Static Website Hosting using Amazon S3

## 📌 Project Title
Static Website Hosting using AWS S3

---

## 👩‍💻 Developed By
**Nikhitha Kadiyala**

---

## 📖 Project Description
This project demonstrates how to host a static website using Amazon S3.  
The website is created using HTML and deployed on AWS cloud for public access.

---

## 🎯 Objective
- To understand AWS S3 service  
- To host a static website using cloud  
- To make website publicly accessible  

---

## 🛠️ Technologies Used
- HTML  
- AWS S3  
- GitHub  

---

## 📁 Project Structure
- index.html → Main webpage file  

---

## 🚀 Steps to Deploy Website on AWS S3

### 1. Create S3 Bucket
- Login to AWS Console  
- Go to S3 service  
- Click "Create bucket"  
- Enter unique bucket name  
- Select region (Mumbai)  
- Uncheck "Block all public access"  
- Acknowledge warning and create bucket  

---

### 2. Upload Files
- Open created bucket  
- Click "Upload"  
- Upload index.html file  

---

### 3. Enable Static Website Hosting
- Go to Properties tab  
- Enable Static Website Hosting  
- Set index document as index.html  

---

### 4. Configure Public Access
- Go to Permissions tab  
- Disable Block Public Access  
- Add Bucket Policy  

---

### 5. Bucket Policy
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicRead",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::nikhitha-web-2026-01/*"
    }
  ]
}


---

## 🎥 Project Demo (YouTube)
Watch the full explanation here:  
👉 https://youtu.be/Tj610m5cb0s

---

## 🌍 Live Website
(Add your S3 website URL here)

---

## 📌 Result
The static website was successfully hosted on AWS S3 and is accessible publicly through a URL.

---

## 💡 Conclusion
This project helped in understanding cloud deployment using AWS S3 and gave hands-on experience in hosting static websites.

---

## ⭐ Future Improvements
- Add CSS for better design  
- Add multiple pages  
- Use custom domain with Route 53  
- Enable HTTPS using CloudFront  

---
