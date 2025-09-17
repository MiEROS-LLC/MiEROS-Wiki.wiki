# API Documentation

The **MiEROS API** provides comprehensive programmatic access to all platform features, enabling developers to build custom applications, integrations, and extensions that leverage MiEROS's health and wellness capabilities.

## 🚀 Getting Started

### Authentication
All API requests require authentication using JWT tokens obtained through the authentication system.

```bash
curl -H "Authorization: Bearer YOUR_JWT_TOKEN" \
     https://api.mieros.cloud/v1/user/profile
```

### Base URL
- **Production**: `https://api.mieros.cloud/v1`
- **Staging**: `https://staging-api.mieros.cloud/v1`
- **Development**: `https://dev-api.mieros.cloud/v1`

### Rate Limits
- **Free Tier**: 1,000 requests/hour
- **Pro Tier**: 10,000 requests/hour
- **Enterprise**: Custom limits

## 🔐 Authentication Endpoints

### Login
```http
POST /auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expires_in": 3600,
  "user": {
    "id": "user123",
    "email": "user@example.com",
    "name": "John Doe"
  }
}
```

### Refresh Token
```http
POST /auth/refresh
Content-Type: application/json

{
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

## 👤 User Management

### Get User Profile
```http
GET /user/profile
Authorization: Bearer YOUR_JWT_TOKEN
```

### Update User Profile
```http
PUT /user/profile
Authorization: Bearer YOUR_JWT_TOKEN
Content-Type: application/json

{
  "name": "John Doe",
  "date_of_birth": "1990-01-01",
  "gender": "male",
  "timezone": "America/New_York"
}
```

## 📊 Health Data Endpoints

### Circadian Rhythm Data
```http
GET /health/circadian-rhythm
Authorization: Bearer YOUR_JWT_TOKEN
```

**Query Parameters:**
- `start_date`: Start date (ISO 8601)
- `end_date`: End date (ISO 8601)
- `granularity`: Data granularity (hour, day, week)

**Response:**
```json
{
  "data": [
    {
      "timestamp": "2024-01-01T00:00:00Z",
      "sleep_quality": 8.5,
      "energy_level": 7.2,
      "activity_score": 6.8,
      "mood_score": 7.5
    }
  ],
  "insights": {
    "optimal_sleep_time": "22:30",
    "peak_energy_hours": ["09:00", "14:00"],
    "recommended_activities": ["exercise", "work"]
  }
}
```

### Mood Tracking Data
```http
GET /health/mood
Authorization: Bearer YOUR_JWT_TOKEN
```

**Response:**
```json
{
  "data": [
    {
      "timestamp": "2024-01-01T12:00:00Z",
      "mood": "happy",
      "energy": 8,
      "stress": 3,
      "anxiety": 2,
      "notes": "Great day at work"
    }
  ],
  "patterns": {
    "average_mood": 7.2,
    "mood_trend": "improving",
    "triggers": ["exercise", "social_interaction"]
  }
}
```

### DNA Analysis Data
```http
GET /health/dna
Authorization: Bearer YOUR_JWT_TOKEN
```

**Response:**
```json
{
  "genetic_markers": {
    "fitness": {
      "muscle_composition": "fast_twitch",
      "endurance_capacity": "high",
      "recovery_rate": "fast"
    },
    "nutrition": {
      "caffeine_sensitivity": "high",
      "lactose_tolerance": "low",
      "vitamin_d_needs": "high"
    },
    "health_risks": {
      "cardiovascular": "low",
      "diabetes": "medium",
      "cancer": "low"
    }
  },
  "recommendations": {
    "exercise_type": "high_intensity",
    "supplements": ["vitamin_d", "omega_3"],
    "diet_modifications": ["reduce_caffeine", "avoid_dairy"]
  }
}
```

## 💹 Crypto Market Data

### Market Data
```http
GET /crypto/market
Authorization: Bearer YOUR_JWT_TOKEN
```

**Query Parameters:**
- `symbols`: Comma-separated list of cryptocurrency symbols
- `interval`: Data interval (1m, 5m, 1h, 1d)

**Response:**
```json
{
  "data": [
    {
      "symbol": "BTC",
      "price": 45000.00,
      "change_24h": 2.5,
      "volume_24h": 2500000000,
      "market_cap": 850000000000,
      "timestamp": "2024-01-01T12:00:00Z"
    }
  ],
  "ai_insights": {
    "trend": "bullish",
    "confidence": 0.85,
    "recommendation": "buy",
    "price_target": 48000
  }
}
```

### Portfolio Data
```http
GET /crypto/portfolio
Authorization: Bearer YOUR_JWT_TOKEN
```

**Response:**
```json
{
  "holdings": [
    {
      "symbol": "BTC",
      "amount": 0.5,
      "average_price": 40000,
      "current_value": 22500,
      "profit_loss": 2500,
      "profit_loss_percentage": 12.5
    }
  ],
  "total_value": 22500,
  "total_profit_loss": 2500,
  "allocation": {
    "BTC": 0.6,
    "ETH": 0.3,
    "Others": 0.1
  }
}
```

## 🛒 Marketplace API

### Browse Products
```http
GET /marketplace/products
Authorization: Bearer YOUR_JWT_TOKEN
```

**Query Parameters:**
- `category`: Product category filter
- `price_min`: Minimum price filter
- `price_max`: Maximum price filter
- `seller`: Seller ID filter
- `page`: Page number
- `limit`: Items per page

**Response:**
```json
{
  "products": [
    {
      "id": "prod123",
      "name": "Premium Health Supplement",
      "description": "Advanced multivitamin formula",
      "price_usd": 49.99,
      "price_tokens": 100,
      "category": "supplements",
      "seller": {
        "id": "seller456",
        "name": "HealthCorp",
        "rating": 4.8
      },
      "nft_metadata": {
        "token_id": "12345",
        "contract_address": "0x...",
        "blockchain": "ethereum"
      }
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150,
    "pages": 8
  }
}
```

### Purchase Product
```http
POST /marketplace/purchase
Authorization: Bearer YOUR_JWT_TOKEN
Content-Type: application/json

{
  "product_id": "prod123",
  "quantity": 1,
  "payment_method": "tokens",
  "shipping_address": {
    "street": "123 Main St",
    "city": "New York",
    "state": "NY",
    "zip": "10001",
    "country": "US"
  }
}
```

## 🌐 Social Features

### Weather Data
```http
GET /social/weather
Authorization: Bearer YOUR_JWT_TOKEN
```

**Query Parameters:**
- `latitude`: Location latitude
- `longitude`: Location longitude
- `days`: Number of days to forecast

**Response:**
```json
{
  "current": {
    "temperature": 72,
    "humidity": 65,
    "pressure": 1013,
    "wind_speed": 5,
    "conditions": "partly_cloudy"
  },
  "forecast": [
    {
      "date": "2024-01-02",
      "high": 75,
      "low": 60,
      "conditions": "sunny",
      "health_impact": {
        "mood_score": 8.5,
        "activity_recommendation": "outdoor_exercise",
        "allergy_risk": "low"
      }
    }
  ]
}
```

### Social Interactions
```http
GET /social/interactions
Authorization: Bearer YOUR_JWT_TOKEN
```

**Response:**
```json
{
  "connections": [
    {
      "user_id": "user789",
      "name": "Jane Smith",
      "connection_type": "friend",
      "last_interaction": "2024-01-01T10:00:00Z",
      "shared_activities": ["exercise", "meditation"]
    }
  ],
  "social_insights": {
    "social_score": 8.2,
    "interaction_frequency": "daily",
    "recommended_activities": ["group_exercise", "social_events"]
  }
}
```

## 🎮 Metaverse API

### VR Scenes
```http
GET /metaverse/scenes
Authorization: Bearer YOUR_JWT_TOKEN
```

**Response:**
```json
{
  "scenes": [
    {
      "id": "scene123",
      "name": "Meditation Garden",
      "description": "Peaceful virtual garden for meditation",
      "type": "wellness",
      "duration": 1800,
      "ipfs_hash": "QmHash...",
      "blockchain_metadata": {
        "token_id": "67890",
        "contract_address": "0x...",
        "owner": "user123"
      }
    }
  ]
}
```

### Scene Interaction
```http
POST /metaverse/scenes/{scene_id}/interact
Authorization: Bearer YOUR_JWT_TOKEN
Content-Type: application/json

{
  "action": "enter",
  "duration": 1800,
  "biometric_data": {
    "heart_rate": 72,
    "stress_level": 3
  }
}
```

## 📊 Analytics & Reporting

### Health Analytics
```http
GET /analytics/health
Authorization: Bearer YOUR_JWT_TOKEN
```

**Query Parameters:**
- `metric`: Analytics metric (sleep, mood, activity)
- `period`: Time period (week, month, year)
- `comparison`: Compare with previous period

**Response:**
```json
{
  "metrics": {
    "sleep_quality": {
      "current": 8.2,
      "previous": 7.8,
      "trend": "improving",
      "percentile": 85
    },
    "mood_stability": {
      "current": 7.5,
      "previous": 7.2,
      "trend": "stable",
      "percentile": 78
    }
  },
  "insights": [
    "Your sleep quality has improved by 5% this month",
    "Consistent exercise correlates with better mood stability"
  ],
  "recommendations": [
    "Maintain your current sleep schedule",
    "Consider adding morning meditation"
  ]
}
```

## 🔧 Webhooks

### Configure Webhook
```http
POST /webhooks
Authorization: Bearer YOUR_JWT_TOKEN
Content-Type: application/json

{
  "url": "https://your-app.com/webhook",
  "events": ["mood_change", "sleep_complete", "purchase_complete"],
  "secret": "your_webhook_secret"
}
```

### Webhook Payload Example
```json
{
  "event": "mood_change",
  "timestamp": "2024-01-01T12:00:00Z",
  "user_id": "user123",
  "data": {
    "previous_mood": "neutral",
    "current_mood": "happy",
    "trigger": "exercise",
    "confidence": 0.9
  }
}
```

## 🛡️ Error Handling

### Error Response Format
```json
{
  "error": {
    "code": "INVALID_REQUEST",
    "message": "The request parameters are invalid",
    "details": {
      "field": "email",
      "reason": "Invalid email format"
    },
    "request_id": "req_123456789"
  }
}
```

### Common Error Codes
- `INVALID_REQUEST`: Invalid request parameters
- `UNAUTHORIZED`: Invalid or expired token
- `FORBIDDEN`: Insufficient permissions
- `NOT_FOUND`: Resource not found
- `RATE_LIMITED`: Too many requests
- `SERVER_ERROR`: Internal server error

## 📚 SDKs & Libraries

### JavaScript/Node.js
```bash
npm install mieros-sdk
```

```javascript
const MiEROS = require('mieros-sdk');

const client = new MiEROS({
  apiKey: 'your_api_key',
  environment: 'production'
});

// Get user profile
const profile = await client.user.getProfile();

// Track mood
await client.health.trackMood({
  mood: 'happy',
  energy: 8,
  notes: 'Great day!'
});
```

### Python
```bash
pip install mieros-python
```

```python
from mieros import MiEROSClient

client = MiEROSClient(api_key='your_api_key')

# Get circadian rhythm data
data = client.health.get_circadian_rhythm(
    start_date='2024-01-01',
    end_date='2024-01-31'
)

# Purchase marketplace item
purchase = client.marketplace.purchase(
    product_id='prod123',
    payment_method='tokens'
)
```

### Swift (iOS)
```swift
import MiEROSSDK

let client = MiEROSClient(apiKey: "your_api_key")

// Track mood
client.health.trackMood(
    mood: .happy,
    energy: 8,
    notes: "Great day!"
) { result in
    switch result {
    case .success(let response):
        print("Mood tracked successfully")
    case .failure(let error):
        print("Error: \(error)")
    }
}
```

## 📞 Support & Resources

### Developer Resources
- **API Documentation**: Comprehensive API reference
- **SDK Downloads**: Official SDKs for popular languages
- **Code Examples**: Sample applications and integrations
- **Sandbox Environment**: Test your integrations safely
- **Developer Forum**: Connect with other developers

### Support Channels
- **Technical Support**: API-specific technical assistance
- **Developer Community**: Connect with other developers
- **Feature Requests**: Suggest new API features
- **Bug Reports**: Report API issues and bugs
- **Documentation Feedback**: Help improve our documentation

---

*Ready to build with MiEROS? [Get your API key](https://github.com/MiEROS-LLC/MiEROS-Wiki/wiki/API-Documentation) and start integrating MiEROS into your applications today!*
