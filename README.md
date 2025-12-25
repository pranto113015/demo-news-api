# News API

A simple Express.js News API that provides news articles with filtering capabilities.

## Features

- Get all news articles
- Search news by keyword
- Filter by category
- Get single news by ID

## API Endpoints

### Base URL

After deployment, your base URL will be: `https://your-app-name.vercel.app`

### Get All News

```
GET /api/news
```

**Query Parameters:**

- `search` - Search in title and description
- `category` - Filter by category (business, tech, sports, general, etc.)

**Example:**

```
GET /api/news?search=technology
GET /api/news?category=business
GET /api/news?search=football&category=sports
```

### Get News by ID

```
GET /api/news/:id
```

**Example:**

```
GET /api/news/28a127d68f944fa58bf74b77826f80bd
```

## Deployment on Vercel

### Option 1: Deploy via Vercel CLI

1. Install Vercel CLI globally:

```bash
npm install -g vercel
```

2. Login to Vercel:

```bash
vercel login
```

3. Deploy:

```bash
vercel
```

4. For production:

```bash
vercel --prod
```

### Option 2: Deploy via Vercel Dashboard

1. Push your code to GitHub
2. Go to [vercel.com](https://vercel.com)
3. Click "New Project"
4. Import your GitHub repository
5. Vercel will auto-detect the settings
6. Click "Deploy"

## Use in Another Project

After deployment, you'll get a URL like: `https://your-app-name.vercel.app`

### Usage Example (React/Next.js):

```javascript
// Fetch all news
const response = await fetch("https://your-app-name.vercel.app/api/news");
const news = await response.json();

// Search news
const searchResults = await fetch(
  "https://your-app-name.vercel.app/api/news?search=technology"
);
const searchData = await searchResults.json();

// Filter by category
const categoryNews = await fetch(
  "https://your-app-name.vercel.app/api/news?category=business"
);
const categoryData = await categoryNews.json();

// Get single news
const singleNews = await fetch(
  "https://your-app-name.vercel.app/api/news/28a127d68f944fa58bf74b77826f80bd"
);
const newsItem = await singleNews.json();
```

## Local Development

```bash
npm install
npm start
```

The API will run on `http://localhost:5000`

- Root: http://localhost:5000/
- All News: http://localhost:5000/api/news
- Search: http://localhost:5000/api/news?search=business
- Filter by Category: http://localhost:5000/api/news?category=business
- Single News: http://localhost:5000/api/news/28a127d68f944fa58bf74b77826f80bd

## Tech Stack

- Express.js
- CORS enabled
- Ready for Vercel deployment
