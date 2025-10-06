# 🌐 Host a Secure Static Website on AWS S3

[![AWS](https://img.shields.io/badge/AWS-S3-orange?logo=amazonaws&logoColor=white)](https://aws.amazon.com/s3/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-success.svg)](#-contributing)
[![Made with ❤️](https://img.shields.io/badge/Made%20with-%E2%9D%A4-red.svg)](#-contact)

Deploy your **static website** on **Amazon S3** — no EC2, no servers, just simple and secure static hosting! ☁️  

---

## 🎯 What You’ll Learn

✅ Create and configure an S3 bucket  
✅ Enable static website hosting  
✅ Manage ACLs for public access  
✅ Retrieve your website’s public URL  

---

## ⚙️ Prerequisites

- AWS account with **S3 access**
- Basic understanding of **cloud computing**
- Website files (e.g., `index.html`, `style.css`)

---

## 🪣 Step 1: Create an S3 Bucket

1. Go to **AWS Console → S3 → Create bucket**  
2. Enter a unique name, e.g., `web-hosting-bucket`  
   > 💡 Bucket names must be **globally unique**

   ![Create Bucket Screenshot](https://github.com/user-attachments/assets/570441cb-0934-452e-90a6-4d825c2c6cde)
   ![Bucket Settings Screenshot](https://github.com/user-attachments/assets/674ae4f3-9869-41f2-91de-8386402627d2)
   ![Bucket Configuration Screenshot](https://github.com/user-attachments/assets/1725da3d-198a-4cc3-b244-419442739ec5)

3. **Untick** “Block all public access”

   ![Public Access Screenshot](https://github.com/user-attachments/assets/bd8ae912-f283-4ea6-965e-3e3e6f075643)

4. Leave the rest as default → **Create bucket**

   ![Create Bucket Button Screenshot](https://github.com/user-attachments/assets/62ef3887-7c97-43dc-bfd5-98108095ef9d)

---

## 🌐 Step 2: Enable Static Website Hosting

1. Open your bucket → **Properties → Static website hosting**

   ![Static Website Hosting Screenshot](https://github.com/user-attachments/assets/8a8106a4-639c-44b8-8306-35a872566a1e)

2. Click **Edit → Enable Static website hosting**  
   - **Index document:** `index.html`

   ![Enable Hosting Screenshot](https://github.com/user-attachments/assets/87e9bfab-4ac1-4b67-b886-0ee7873b936f)

---

## 📂 Step 3: Upload Your Website Files

1. Click **Upload** → Add your site files (`index.html`, `style.css`, etc.)
2. Click **Upload**

   ![Upload Screenshot](https://github.com/user-attachments/assets/f0080309-9a8b-4187-98f2-0a68d26bb25b)

---

## 🔐 Step 4: Enable Object Ownership & ACLs

1. Go to **Permissions → Object Ownership → Edit**

   ![Object Ownership Screenshot](https://github.com/user-attachments/assets/9e49fd28-53ea-4f43-89f2-c574ecab2d63)

2. Select **ACLs enabled**, acknowledge, and click **Save**

   ![Enable ACL Screenshot](https://github.com/user-attachments/assets/138f79a4-9fb0-463c-9df9-d1664604aa2e)

---

## 🌍 Step 5: Make Files Public Using ACL

1. Go to your **Objects** tab  
2. Select all files → **Actions → Make public using ACL**

   ![Make Public Screenshot](https://github.com/user-attachments/assets/554f21f0-5009-4624-a820-5450cb02cc45)

3. Click **Make public**

   ![Confirm Public Screenshot](https://github.com/user-attachments/assets/3d0c0e68-bbf4-4b99-9999-c3047e29a39f)

---

## 🚀 Step 6: Test Your Website

1. Select `index.html` → Copy the **Object URL**
2. Paste it into your browser and open 🎉  

   ![Website URL Screenshot](https://github.com/user-attachments/assets/591b820d-763f-44be-830b-0ecb26956fa6)

🎊 **Congrats!** Your static website is now live on **Amazon S3**!

---

## 🧩 Troubleshooting

| Issue | Possible Fix |
|-------|---------------|
| ❌ Website not loading | Disable “Block all public access” |
| ⚠️ 403 Forbidden error | Make sure files are public via ACL |
| 🧱 Index not found | Ensure your file is named `index.html` |
| 🔗 Wrong URL | Use the **Website endpoint URL**, not the object URL |

---

## 📚 Additional Resources

- [📘 AWS S3 Website Hosting Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html)  
- [💸 AWS Free Tier](https://aws.amazon.com/free/)  
- [💻 AWS CLI Reference](https://docs.aws.amazon.com/cli/latest/reference/s3/)  

---

## 📝 License

This guide is **free to use and share** under the [MIT License](LICENSE).  
If you found it helpful, please ⭐ **star this repository**!

---

## 🤝 Contributing

Want to improve this guide? Contributions are welcome!  

1. **Fork** the repo  
2. **Create a new branch**  
3. **Make your changes**  
4. **Submit a pull request**

---

## 📧 Contact

For questions, feedback, or suggestions — please open an **issue** in this repository.

---

<p align="center">
  Made with ❤️ for the <b>DevOps Community</b>  
  <br>
  <sub>By Developers, For Developers 🌍</sub>
</p>
