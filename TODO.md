# Fix NextAuth CLIENT_FETCH_ERROR

## Issue
- Console error: [next-auth][error][CLIENT_FETCH_ERROR] "Failed to fetch"
- Client cannot reach the next-auth API route

## Root Cause
- Missing or incorrect NEXTAUTH_URL environment variable
- NEXTAUTH_SECRET may also be missing

## Steps to Fix
- [x] Verify NEXTAUTH_URL is set to the correct base URL (e.g., http://localhost:3000)
- [x] Verify NEXTAUTH_SECRET is set
- [x] Add environment variables to .env.local if missing
- [x] Add debug logging to next-auth API route
- [ ] Manually update .env.local with correct NEXTAUTH_URL (http://localhost:3002 if server runs on port 3002)
- [ ] Restart the development server
- [ ] Test login functionality
- [ ] Check browser network tab for failed requests
- [ ] Remove debug logging once issue is resolved

## Manual Steps Required
1. Open frontend/.env.local
2. Update NEXTAUTH_URL to match the port your server is running on (e.g., http://localhost:3002)
3. Generate a secure NEXTAUTH_SECRET (use a random string)
4. Restart your development server
5. Test the login page and check console for debug logs
