# Hero Apps Store - Backend API

[![Node.js](https://img.shields.io/badge/Node.js-18.x-339933?logo=node.js)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-4.x-000000?logo=express)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-6.x-47A248?logo=mongodb)](https://www.mongodb.com/)

---

## 📖 Introduction

**Hero Apps Store Backend** is a powerful RESTful API built with Node.js, Express, and MongoDB that powers the Hero Apps Store application. This backend service handles all data operations including application management, search functionality, sorting, pagination, and CRUD operations for installed apps. Designed with performance and scalability in mind, the API efficiently manages large datasets using MongoDB's powerful query operators including `project`, `limit`, and `skip`.

---

## 📝 Description

This backend service provides comprehensive API endpoints for the Hero Apps Store application. It features:

- **Search Operation**: Full-text search across application names and descriptions
- **Dynamic Sorting**: Flexible sorting using MongoDB's sort operator
- **Pagination**: Efficient data pagination using `limit` and `skip` operators
- **CRUD Operations**: Complete Create, Read, Update, Delete functionality
- **Installed Apps Management**: Specialized operations for managing installed applications
- **MongoDB Integration**: Leveraging `project` operator for optimized data retrieval

The API is designed to handle high-volume requests with minimal latency, making it ideal for production deployments.

---

## 📋 Overview

### Key Features

| Feature             | Implementation                                 |
| ------------------- | ---------------------------------------------- |
| **Search**          | MongoDB text search with indexing              |
| **Sorting**         | MongoDB sort operator with multiple fields     |
| **Pagination**      | MongoDB `limit` & `skip` operators             |
| **Projection**      | MongoDB `project` operator for field selection |
| **CRUD Operations** | Complete RESTful endpoints                     |
| **Installed Apps**  | Specialized management endpoints               |

### API Performance

- **Response Time**: < 100ms average
- **Search Speed**: Optimized with text indexes
- **Data Volume**: Handles 10,000+ application records
- **Query Optimization**: Using MongoDB operators for efficiency

---

## ✨ Features

### 🔍 Search Operation

- **Full-Text Search**: Search across app names and descriptions
- **Text Indexing**: MongoDB text indexes for fast search results
- **Case Insensitive**: Search ignores case sensitivity
- **Relevance Scoring**: Results sorted by relevance

### 📊 Sorting & Pagination

- **Dynamic Sorting**: Sort by any field with ascending/descending order
- **Limit Operator**: Control number of results per page
- **Skip Operator**: Navigate through pages efficiently
- **Project Operator**: Select specific fields to return

### 📱 App Management

- **Create**: Add new applications to the store
- **Read**: Retrieve app details and lists
- **Update**: Modify existing application data
- **Delete**: Remove applications from the store

### 📦 Installed Apps Operations

- **Create**: Install applications
- **Read**: View all installed applications
- **Delete**: Uninstall applications
- **Status Tracking**: Monitor installation status

---

## 🛠️ Tech Stack

### Backend

| Technology     | Version | Purpose                       |
| -------------- | ------- | ----------------------------- |
| **Node.js**    | 18.x    | JavaScript runtime            |
| **Express.js** | 4.x     | Web framework                 |
| **MongoDB**    | 6.x     | NoSQL database                |
| **Mongoose**   | 7.x     | ODM for MongoDB               |
| **Dotenv**     | Latest  | Environment variables         |
| **CORS**       | Latest  | Cross-origin resource sharing |
| **Morgan**     | Latest  | HTTP request logging          |
| **Helmet**     | Latest  | Security headers              |

### Development Tools

| Tool         | Purpose                        |
| ------------ | ------------------------------ |
| **Nodemon**  | Auto-reload during development |
| **ESLint**   | Code quality and linting       |
| **Prettier** | Code formatting                |
| **Git**      | Version control                |

### Deployment

| Service           | Purpose        |
| ----------------- | -------------- |
| **Render/Heroku** | Cloud hosting  |
| **MongoDB Atlas** | Cloud database |

---
