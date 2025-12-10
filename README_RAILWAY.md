Prepared backend for Railway
===========================

What I changed:
- Ensured server listens on process.env.PORT
- Added CORS (so frontend on Netlify can call the API)
- Ensured package.json has a start script and includes express and cors
- Added a Procfile (web: node server.js) -- useful for some deploy methods

How to deploy to Railway (quick):
1. Create a Railway account and connect your GitHub repo (or drag & drop this folder)
2. Railway will detect package.json and install dependencies automatically
3. After deploy, Railway will give you a URL like https://your-backend.up.railway.app
4. Edit frontend script.js and replace BACKEND_BASE_URL with that Railway URL
5. Test POST /api/login with body: {{ "pin": "1234" }}

Notes:
- If your original server already had routes, they are preserved (I tried to modify inline). Review server.js before deploy.
