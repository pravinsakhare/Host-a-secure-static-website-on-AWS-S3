# 🛡️ Host a Secure Static Website on AWS S3

Easily host a **static website** on **Amazon S3** without managing EC2 servers.  
Follow this **step-by-step guide** to deploy your website securely and quickly. 🚀

---

## 🎯 What You Will Learn

- Launch an S3 bucket  
- Enable static website hosting in S3  
- Configure ACL for public access  
- Retrieve your public static website URL  

---

## ⚙️ Requirements

- An **AWS account** with S3 access  
- Basic understanding of cloud computing concepts  

---

## 🪣 Step 1: Create an S3 Bucket

1. Navigate to **AWS Console → S3 → Create bucket**
2. Enter a unique bucket name, e.g. `web-hosting-bucket`  
   > ⚠️ Bucket names must be **globally unique**.

   ![Create Bucket Screenshot](https://github.com/user-attachments/assets/570441cb-0934-452e-90a6-4d825c2c6cde)
   ![Bucket Settings Screenshot](https://github.com/user-attachments/assets/674ae4f3-9869-41f2-91de-8386402627d2)
   ![Bucket Configuration Screenshot](https://github.com/user-attachments/assets/1725da3d-198a-4cc3-b244-419442739ec5)

3. **Untick** the option “Block all public access”

   ![Public Access Screenshot](https://github.com/user-attachments/assets/bd8ae912-f283-4ea6-965e-3e3e6f075643)

4. Leave other settings as default and click **Create bucket**

   ![Create Bucket Button Screenshot](https://github.com/user-attachments/assets/62ef3887-7c97-43dc-bfd5-98108095ef9d)

---

## 🌐 Step 2: Enable Static Website Hosting

1. Open your bucket and go to **Properties → Static website hosting**

   ![Static Website Hosting Screenshot](https://github.com/user-attachments/assets/8a8106a4-639c-44b8-8306-35a872566a1e)

2. Click **Edit**, enable **Static website hosting**, and choose:
   - **Index document:** `index.html`

   ![Enable Hosting Screenshot](https://github.com/user-attachments/assets/87e9bfab-4ac1-4b67-b886-0ee7873b936f)

---

## 📂 Step 3: Upload Website Files

1. Upload your static website files (e.g., `index.html`, `style.css`, etc.)  
2. Click **Upload**

   ![Upload Screenshot](https://github.com/user-attachments/assets/f0080309-9a8b-4187-98f2-0a68d26bb25b)

---

## 🔐 Step 4: Enable Object Ownership and ACLs

1. Go to **Permissions → Object Ownership → Edit**

   ![Object Ownership Screenshot](https://github.com/user-attachments/assets/9e49fd28-53ea-4f43-89f2-c574ecab2d63)

2. Select **ACLs enabled**, acknowledge, and click **Save**

   ![Enable ACL Screenshot](https://github.com/user-attachments/assets/138f79a4-9fb0-463c-9df9-d1664604aa2e)

---

## 🌍 Step 5: Make Objects Public

1. Go to your bucket’s **Objects** tab  
2. Select all files → **Actions → Make public using ACL**

   ![Make Public Screenshot](https://github.com/user-attachments/assets/554f21f0-5009-4624-a820-5450cb02cc45)

3. Confirm by clicking **Make public**

   ![Confirm Public Screenshot](https://github.com/user-attachments/assets/3d0c0e68-bbf4-4b99-9999-c3047e29a39f)

---

## 🚀 Step 6: Test Your Website

1. Select your `index.html` file and copy its **Object URL**  
2. Paste the URL into your browser and open it

   ![Website URL Screenshot](https://github.com/user-attachments/assets/591b820d-763f-44be-830b-0ecb26956fa6)

🎉 **Congratulations!**  
You’ve successfully deployed a static website using **Amazon S3**!

---

## 🐛 Troubleshooting

- **Website not loading?**  
  - Ensure “Block all public access” is disabled  
  - Verify that objects are made public via ACL  
  - Check that your `index.html` file is uploaded and named correctly  

- **Permission Denied (403) Error?**  
  - Confirm the file permissions allow public read access  

---

## 📚 Additional Resources

- [AWS S3 Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html)  
- [AWS Free Tier](https://aws.amazon.com/free/)  
- [AWS CLI Reference](https://docs.aws.amazon.com/cli/latest/reference/s3/)  

---

## 📝 License

This guide is **free to use and share**.  
If you found it helpful, please ⭐ **star this repository**!

---

## 🤝 Contributing

Found an error or want to improve this guide?  
Feel free to:

1. Fork this repository  
2. Create a new branch  
3. Make your changes  
4. Submit a pull request  

---

## 📧 Contact

For questions or feedback, open an **issue** in this repository.  

Made with ❤️ for the **DevOps community**.
