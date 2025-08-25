# Food Delivery Fullstack App 🍔🚀

Tech stack:
- Backend: Spring Boot (JPA, JWT, PostgreSQL, Razorpay, WebSockets)
- Frontend: Next.js (React) with Razorpay Checkout & WebSocket order updates

## Quick Start

### With Docker Compose
1. Set Razorpay sandbox keys:
   ```bash
   export RAZORPAY_KEY_ID=your_key_id
   export RAZORPAY_KEY_SECRET=your_key_secret
   ```

2. Run:
   ```bash
   docker-compose up --build
   ```

3. Access:
   - Frontend: http://localhost:3000
   - Backend:  http://localhost:8080

### Manual Run
Backend:
```bash
cd backend
mvn spring-boot:run
```
Frontend:
```bash
cd frontend
npm install
npm run dev
```
