# NestJS Google Authentication
This project demonstrates how to implement a Google OAuth login using `@nestjs/passport` and `passport-google-oauth20` in a NestJS application.

## Prerequisites & Installation

If you haven't already, install the required packages:

```bash
$ npm install @nestjs/passport passport passport-google-oauth20 @nestjs/config
$ npm install -D @types/passport-google-oauth20
```

## How to Get Google 'Client ID' & 'Client Secret'

To enable Google Authentication, you must register your application in the Google Cloud Console.

### Step-by-Step Guide
1. Go to the [Google Cloud Console](https://console.cloud.google.com/).
2. Create a new project (or select an existing one).
3. From the navigation menu, go to **APIs & Services > OAuth consent screen**.
   - Select **External** (or Internal if you have a Google Workspace) and click **Create**.
   - Fill in the required details like **App name**, **User support email**, and **Developer contact information**.
   - Save and continue through the *Scopes* and *Test users* tabs without making changes.
4. Next, go to **APIs & Services > Credentials**.
5. Click **+ CREATE CREDENTIALS** at the top, then select **OAuth client ID**.
6. Set the **Application type** to **Web application**.
7. Give it a name (e.g., "NestJS local").
8. Under **Authorized redirect URIs**, click **+ ADD URI** and paste the exact callback URL configured in the strategy:
   - `http://localhost:3000/auth/google/callback`
9. Click **Create**, and a modal will pop up with your **Client ID** and **Client Secret**.

## Environment Setup

1. Copy the **Client ID** and **Client Secret**.
2. Create or open the `.env` file at the root of your project.
3. Add the keys as follows:

```dotenv
GOOGLE_CLIENT_ID=your_client_id_here
GOOGLE_CLIENT_SECRET=your_client_secret_here
```

## How to Test It

1. First, make sure nothing is running on port `3000`. Stop any servers running in your background terminal.
2. Start the development server using:
   ```bash
   $ npm run start:dev
   ```
3. Open a browser and navigate to:
   [http://localhost:3000/auth/google](http://localhost:3000/auth/google)
4. You will be redirected to the Google login page. Select an account to log in with.
5. After a successful login, you will be redirected to `http://localhost:3000/auth/google/callback`.
6. You should see a JSON response in the browser containing the message `"User information from google"` alongside your profile data (like email, name, and picture object).