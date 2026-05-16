# Cash Payment Processor 💳

A secure, production-ready payment processor application built with Node.js, Express, MongoDB, and Stripe integration.

## Features ✨

- **User Authentication**: JWT-based registration and login
- **Stripe Integration**: Secure payment processing with payment intents
- **Transaction Management**: Track all payment transactions with status updates
- **RESTful API**: Clean API endpoints for all operations
- **Security**: Helmet middleware, password hashing with bcryptjs, JWT tokens
- **Error Handling**: Comprehensive error handling and validation
- **Database**: MongoDB for persistent data storage

## Tech Stack 🛠️

- **Backend**: Node.js, Express.js
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JWT (JSON Web Tokens)
- **Payment Gateway**: Stripe API
- **Security**: Helmet, bcryptjs, CORS
- **Validation**: express-validator

## Installation 📦

1. Clone the repository
```bash
git clone https://github.com/quianyon-coder/Cash-.git
cd Cash-
```

2. Install dependencies
```bash
npm install
```

3. Configure environment variables
```bash
cp .env.example .env
# Edit .env with your configuration
```

4. Start the server
```bash
npm run dev
```

## API Endpoints 🔌

### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - User login

### Payments
- `POST /api/payments/create-intent` - Create a payment intent
- `POST /api/payments/confirm-payment` - Confirm payment

### Transactions
- `GET /api/transactions` - Get all transactions
- `GET /api/transactions/:id` - Get transaction details
- `GET /api/transactions/stats/summary` - Get transaction statistics

## Environment Variables 🔑

```
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/cash-processor
JWT_SECRET=your_secret_key
JWT_EXPIRE=7d
STRIPE_SECRET_KEY=sk_test_xxx
STRIPE_PUBLISHABLE_KEY=pk_test_xxx
```

## Usage Examples 📚

### Register User
```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "john_doe",
    "email": "john@example.com",
    "password": "secure_password",
    "fullName": "John Doe"
  }'
```

### Create Payment Intent
```bash
curl -X POST http://localhost:5000/api/payments/create-intent \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "amount": 29.99,
    "currency": "usd",
    "description": "Premium subscription"
  }'
```

## Security Considerations 🔒

- Passwords are hashed using bcryptjs
- JWT tokens expire after 7 days
- All API endpoints require authentication
- Helmet middleware protects against common vulnerabilities
- CORS is configured for secure cross-origin requests
- Sensitive data is kept in .env file

## Development 🚀

For development mode with hot reload:
```bash
npm run dev
```

For production:
```bash
npm start
```

## Testing 🧪

Run tests with:
```bash
npm test
```

## Contributing 🤝

Feel free to submit issues and enhancement requests!

## License 📄

MIT License - See LICENSE file for details

## Support 💬

For issues and questions, please create an issue on GitHub.

---

**Created by**: quianyon-coder  
**Last Updated**: 2026-05-16
