# Shiv Fashion Store

<p align="center">
  <strong>FULL-STACK FASHION E-COMMERCE</strong>
</p>

<p align="center">
  A full-stack fashion e-commerce website developed for a real local fashion business.
</p>

<p align="center">
  <a href="https://shiv-fashion-store.vercel.app/">Live Demo</a> ·
  <a href="https://github.com/OmBaisane/Shiv-Fashion-Store">GitHub Repository</a>
</p>

---

## Overview

Shiv Fashion Store is a client project built to establish an online presence for a local fashion business.

The application provides a product browsing experience for customers and a dedicated admin dashboard for managing products, images, and customer orders.

It combines a responsive frontend with backend API routes, database integration, authentication, and cloud-based image storage.

## Project Type

**Client Project**

Developed for a real local fashion business to support product management, customer orders, and store operations through a custom admin dashboard.

## ✨ Features

### Customer Experience
- Browse fashion products.
- View individual product details.
- Responsive shopping experience.
- Mobile-friendly user interface.

### Admin Dashboard
- Secure JWT authentication.
- Dedicated admin dashboard.
- Add, edit, and delete products.
- Upload and manage product images using Cloudinary.
- Manage customer orders.

### General
- Responsive design.
- Modern UI built with Tailwind CSS.
- Optimized performance.
- Loading and empty states.
- Form validation.
- Error handling.

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| Framework | Next.js |
| UI Library | React |
| Language | TypeScript |
| Styling | Tailwind CSS |
| Backend | Next.js API Routes |
| Authentication | JWT |
| Database | MongoDB, Mongoose |
| Media Storage | Cloudinary |
| Deployment | Vercel |

## 📁 Project Structure

```text
Shiv-Fashion-Store/
├── app/
├── components/
├── lib/
├── models/
├── public/
├── types/
├── middleware.ts
└── ...
```

## 🚀 Getting Started

### Prerequisites

Before running the project locally, make sure you have:

- Node.js
- npm
- Git
- MongoDB connection string
- Cloudinary account and API credentials

### 1. Clone the Repository

```bash
git clone https://github.com/OmBaisane/Shiv-Fashion-Store.git
```

### 2. Navigate into the Project

```bash
cd Shiv-Fashion-Store
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env.local` file in the project root:

```env
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

Replace the placeholder values with your actual credentials.

**Security Notes:**
- Never commit `.env.local` or real credentials.
- Keep JWT secrets and Cloudinary API secrets server-side.
- Use a strong, secure JWT secret.

### 5. Start the Development Server

```bash
npm run dev
```

Open http://localhost:3000 in your browser.

## ⚙️ Available Scripts

The following commands are documented for the project:

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |

Other scripts should be checked in `package.json` before being documented.

## 🏗️ Production Deployment

The application is deployed on **Vercel**.

**Live Website:**  
https://shiv-fashion-store.vercel.app/

For deployment:

1. Import the GitHub repository into Vercel.
2. Configure the required environment variables.
3. Verify MongoDB and Cloudinary credentials.
4. Build and deploy the application.
5. Test the live website and admin functionality.

## 📚 Key Learnings

Working on this client project provided practical experience with:

- Full-stack application architecture.
- JWT authentication.
- Protected admin routes.
- MongoDB and Mongoose integration.
- Cloudinary image uploads.
- API route development.
- Responsive UI design.
- Production deployment.

## 🔮 Future Improvements

Potential enhancements for future versions include:

- Payment gateway integration.
- Product search.
- Category filtering.
- Wishlist functionality.
- Customer authentication.
- Order tracking.
- Email notifications.
- Analytics dashboard.

These are potential improvements and are not part of the currently documented feature set.

## 📫 Contact

- **Portfolio:** https://portfolio-nine-phi-ry8fa70ws1.vercel.app
- **GitHub:** https://github.com/OmBaisane
- **LinkedIn:** https://www.linkedin.com/in/om-baisane
- **Email:** ombaisane29@gmail.com

---

Developed as a client project with a focus on practical business requirements and full-stack development.
