# Bidly Auction

React/Vite auction room with Firebase Realtime Database chat and Cloudinary image attachments.

## Development

```powershell
npm install
npm run dev
```

Open `http://localhost:5500`.

Firebase and Cloudinary settings are loaded from `.env`. Use `.env.example` as the template for another environment. Never commit `.env`.

Chat image attachments are uploaded to Cloudinary using an unsigned upload preset and are limited to 5 MB. Configure `VITE_CLOUDINARY_CLOUD_NAME` and `VITE_CLOUDINARY_UPLOAD_PRESET` locally and in Render. Do not put a Cloudinary API secret in frontend environment variables.

## Routes

- `/` - role selection
- `/host-setup` - first-host player setup
- `/auction` - shared auction room
