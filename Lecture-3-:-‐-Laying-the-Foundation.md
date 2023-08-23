# Steps to follow:
### Step 1 :- Create a Script

Create a script to run in dev & production mode in package.json
```json
  "scripts": {
    "start":"parcel index.html",
    "build":"parcel build index.html"
  },
```

Now, you can give these commands to host a live server.

To run in Development Mode
```bash
npm start
```

To run in Production Mode
```bash
npm run build
```

# Notes

