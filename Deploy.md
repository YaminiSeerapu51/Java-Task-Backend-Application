# 🚀 Deploy Your Movie API

## Option 1: Railway.io (Easiest)

1. **Sign up**: https://railway.app
2. **Install CLI**: `npm install -g @railway/cli`
3. **Deploy**:
   ```bash
   railway login
   railway init
   railway up
   ```
4. **Get your URL**: Railway will give you a public URL

## Option 2: Heroku

1. **Sign up**: https://heroku.com
2. **Install CLI**: https://devcenter.heroku.com/articles/heroku-cli
3. **Deploy**:
   ```bash
   heroku login
   heroku create your-unique-movie-api
   heroku deploy:jar target/movie-api-1.0.0.jar
   heroku open
   ```

## Option 3: Render.com

1. **Sign up**: https://render.com
2. **Connect GitHub** or upload JAR file
3. **Select "Web Service"**
4. **Upload**: `target/movie-api-1.0.0.jar`
5. **Set command**: `java -jar movie-api-1.0.0.jar`

## 📧 Share with Friends

After deployment, you'll get a public URL like:
- `https://your-movie-api.railway.app/api/movies`
- `https://your-movie-api.herokuapp.com/api/movies`

Share this URL + the test HTML file!

## 🌐 Alternative: Static Demo

If you want a quick shareable demo, I can create a static version that simulates the API responses.

## 🔧 Build for Deployment

First, build your application:
```bash
mvn clean package
```

This creates `target/movie-api-1.0.0.jar` for deployment.
