<!-- Logo -->
<p align="center">
  <img src="./Images/Logo_Dripsync_final.png" alt="DripSync Logo" width="300"/>
</p>

# 🧥 DripSync - Personalized Outfit Recommendation Platform

> "Try it before you buy it" → Smart virtual try-ons and outfit recommendations.

> Designed to enhance fashion e-commerce experiences by recommending outfits that align best with the user’s physical traits and preferences.

---

## 🔍 About the Project

**DripSync** is an AI-powered fashion recommendation platform that helps users virtually try on outfits and receive personalized clothing suggestions based on physical attributes such as skin tone, height, weight, and body type.

Unlike traditional fashion e-commerce platforms that mainly rely on search history or wishlist-based recommendations, DripSync uses visual and physical characteristics to provide more meaningful and accurate outfit suggestions.

The platform aims to bridge the gap between personal styling and online shopping by making fashion recommendations more interactive, personalized, and confidence-boosting.

---

## 👨🏻‍💻 Tech Stack Used

| 🔧 Layer | ⚙️ Technologies Used |
|----------|----------------------|
| 🎨 Frontend | React.js, Tailwind CSS |
| 🐍 Backend | Django Framework, REST APIs |
| 🧠 ML / Computer Vision | Python, OpenCV, cloth-segmentation |
| 🗄️ Database | SQLite3, Django ORM |
| 📂 Product Dataset | Ajio fashion datasets from Kaggle |
| 🛠️ Tools & Utilities | Postman, GitHub, VS Code |

---

## ✨ Features

- 👤 User registration with physical details like height, weight, body type, and skin tone
- 📸 Profile image upload for virtual try-on functionality
- 🎨 Skin tone-based outfit filtering system
- 🧍 Body-type based recommendation engine
- 👕 Smart personalized outfit recommendations
- 🧥 Virtual try-on using OpenCV and cloth segmentation
- 📦 Wardrobe system to save favorite outfits
- 🛒 Direct product redirection to Ajio
- 🔒 User authentication and profile management

---

## 📊 System Architecture / Flow

The system consists of multiple interconnected modules that work together to provide personalized fashion recommendations and virtual try-on experiences.

- **UserManager:** Handles user registration and authentication
- **User:** Stores user information like body type, height, weight, and skin tone
- **RecommendationEngine:** Filters outfits using body-type and skin-tone analysis
- **VirtualTryOn:** Performs cloth overlay using OpenCV
- **Outfit Module:** Manages outfit details such as color, category, and image data
- **Database:** Stores users, outfits, wardrobe items, and recommendation history

---

## 🔮 Future Scope

DripSync has the potential to evolve into a complete AI-powered fashion ecosystem. Future enhancements may include:

- 🧠 Pose-aware virtual try-on using MediaPipe or MoveNet
- 🧳 Personal digital wardrobe integration
- 🗓️ Outfit history calendar and tracking system
- ♻️ Sustainable fashion recommendations using outfit reuse analysis
- ☁️ Cloud deployment and mobile application support

---

## 🙌 Credits & Acknowledgements

- 👨‍💻 Developed as an academic project exploring AI, Computer Vision, and Fashion Technology
- 🤝 Special thanks to Sagar Madane, founder of BOKA, for showing interest in the personalized recommendation system
- 🎓 Fashion datasets collected from Kaggle for research and development purposes
- 💡 Inspired by research papers and open-source virtual try-on systems

---

## 👩‍💻 Author

Pranavi Baad
AI & Full Stack Developer  

GitHub: https://github.com/PranaviBaad04/DripSync_Repo

