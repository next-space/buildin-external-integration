## This is a simple demo of an external application reading the page content after authorization.

```bash
npm install
cp .env-template .env
#modify .env fill env value
npm run dev
```

- Configure VITE_CLIENT_SECRET, VITE_PAGE_ID, and VITE_AUTHORIZATION_URL in the .env file
- VITE_PAGE_ID requires authorization, otherwise you will not have permission to read it
- The redirect address of the external application must be added http://localhost:3000/callback
