# DVOTC Webhook Documentation

## Overview

DVOTC provides webhook notifications to keep your systems informed about trading events in real-time. Webhooks are HTTP POST requests sent to your specified endpoint whenever specific events occur in your account.

## Table of Contents

1. [Webhook Registration](#webhook-registration)
2. [Message Signature Verification](#message-signature-verification)
3. [Retry Behavior](#retry-behavior)
4. [HTTP Headers](#http-headers)
5. [Payload Structure](#payload-structure)
6. [Event Types](#event-types)
7. [Code Examples](#code-examples)

## Webhook Registration

Webhooks are configured through the DVOTC web interface in the **Preferences** section. 

### Prerequisites:

**⚠️ Important**: You must create API keys before webhooks can be delivered. Without valid API keys, no webhooks will be fired.

### Steps to Register a Webhook:

1. **Create API Keys** (Required):
   - Navigate to your account security section
   - Generate one or more API keys with appropriate expiry dates
   - The system will automatically use the key with the **farthest expiry date** for webhook signatures
   - Store your API key and secret securely

2. **Configure Webhook Preferences**:
   - Navigate to **Preferences** in the DVOTC web application
   - Find the notification type you want to receive webhooks for
   - Enable the **Web Hook** toggle for that notification type
   - Configure your webhook endpoint URL in your account settings
   - Save your preferences

![Webhook Configuration](https://raw.githubusercontent.com/dv-chain/dv-chain/refs/heads/master/public/images/Screenshot%20from%202025-08-14%2010-48-36.png)

### Supported Notification Types:

- **ORDER_CREATED**: Triggered when a new order is placed
- **ORDER_FILLED**: Triggered when an order is completely filled
- **ORDER_CANCELLED**: Triggered when an order is cancelled
- **BATCH_CREATED**: Triggered when a new settlement batch is created
- **SETTLEMENT_ADDED**: Triggered when a settlement is added to a batch
- **BATCH_SETTLED**: Triggered when a batch is fully settled

## Message Signature Verification

All webhook payloads are signed using HMAC SHA256 to ensure authenticity and integrity. The signature is included in the `dv-signature` header.

### Signature Generation Process:

1. **Key Selection**: The system selects the API key with the farthest expiry date from your account
2. **Message Preparation**: The entire JSON payload is used as the message
3. **Signature Computation**: HMAC SHA256 is computed using the selected key's secret
4. **Header Inclusion**: The result is base64 encoded and included in the `dv-signature` header
5. **Key Identification**: The key identifier is included in the `dv-signature-key` header

### Verifying Signatures:

To verify a webhook payload:

1. Extract the signature from the `dv-signature` header
2. Extract the key identifier from the `dv-signature-key` header
3. Look up the corresponding secret for the key identifier
4. Compute HMAC SHA256 of the raw request body using the secret
5. Base64 encode the result
6. Compare with the provided signature using a constant-time comparison

**⚠️ Security Notes**: 
- Ensure you have the correct secret for the key identifier
- If you don't have a valid API key, webhooks will not be delivered

## Retry Behavior

DVOTC implements an exponential backoff retry mechanism for failed webhook deliveries:

- **Initial Retry**: 1 second after failure
- **Subsequent Retries**: Exponential backoff (2s, 4s, 8s, 16s, 32s)
- **Maximum Retries**: 5 attempts
- **Timeout**: 30 seconds per request
- **Success Criteria**: HTTP status codes 200-299

### Retry Headers:

Each retry attempt includes additional headers:

- `dv-attempt-at`: Unix timestamp of the delivery attempt
- `dv-attempted-retries`: Current retry attempt number (0 for first attempt)
- `dv-signature`: HMAC SHA256 signature of the payload
- `dv-signature-key`: Key identifier used for signature generation
- `dv-message-id`: Unique identifier for this message delivery

## HTTP Headers

Every webhook request includes the following headers:

```http
Content-Type: application/json
User-Agent: dv-webhooks
Accept: */*
Accept-Encoding: gzip, deflate
Content-Length: <payload-size>
Host: <your-webhook-endpoint>
dv-attempt-at: <unix-timestamp-of-attempt>
dv-attempted-retries: <retry-count>
dv-signature: <base64-encoded-hmac-sha256-signature>
dv-signature-key: <key-identifier>
dv-message-id: <unique-message-identifier>
```

## Payload Structure

All webhook payloads follow a consistent JSON structure with event-specific data:

### Common Fields:

- `notificationId`: Unique identifier for the notification
- `user`: User information object
- `userEmail`: User's email address
- `userName`: User's display name
- `text`: Human-readable description of the event

### User Object Structure:

```json
{
  "_id": "user-uuid",
  "uuid": "user-uuid",
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@example.com",
  "companyName": "Example Corp",
  "groupAccount": null
}
```

## Event Types

### ORDER_CREATED

Triggered when a new order is placed in the system.

```json
{
  "_id": "6aa40fcb-dc6e-4318-b13e-e0880b9c9684",
  "asset": "BTC",
  "clientTag": "dvotcweb-1755187095542",
  "counterAsset": "USD",
  "createdAt": "2025-08-14T15:58:15.641478+00:00",
  "filledAt": null,
  "cancelledAt": null,
  "limitPrice": "118240.00",
  "orderType": "Limit",
  "price": 118240,
  "quantity": 0.1,
  "side": "Buy",
  "source": "WS",
  "status": "Open",
  "text": "Your Buy order for BTC at 118240.00 BTC has been placed.",
  "user": {
    "_id": "24c98051-02de-472b-be19-6e66bad0cd7e",
    "companyName": "Example Corp",
    "firstName": "John",
    "lastName": "Doe",
    "groupAccount": null,
    "uuid": "24c98051-02de-472b-be19-6e66bad0cd7e",
    "email": "john.doe@example.com"
  },
  "userEmail": "john.doe@example.com",
  "userName": "John Doe",
  "notificationId": "1755187095654-0"
}
```

### ORDER_FILLED

Triggered when an order is completely filled.

```json
{
  "_id": "7eb6ddb6-4144-45a9-9efe-7801b42118ad",
  "asset": "BTC",
  "clientTag": "dvotcweb-1755187073223",
  "counterAsset": "USD",
  "createdAt": "2025-08-14T15:57:53.284470+00:00",
  "filledAt": "2025-08-14T15:57:53.284470+00:00",
  "cancelledAt": null,
  "limitPrice": null,
  "orderType": "Market",
  "price": 118313.52,
  "quantity": 0.1,
  "side": "Buy",
  "source": "WS",
  "status": "Complete",
  "text": "Your Buy order for BTC at 118313.52 BTC has been filled.",
  "user": {
    "_id": "24c98051-02de-472b-be19-6e66bad0cd7e",
    "companyName": "Example Corp",
    "firstName": "Jane",
    "lastName": "Smith",
    "groupAccount": null,
    "uuid": "24c98051-02de-472b-be19-6e66bad0cd7e",
    "email": "jane.smith@example.com"
  },
  "userEmail": "jane.smith@example.com",
  "userName": "Jane Smith",
  "notificationId": "1755187073349-0"
}
```

### ORDER_CANCELLED

Triggered when an order is cancelled.

```json
{
  "_id": "6aa40fcb-dc6e-4318-b13e-e0880b9c9684",
  "asset": "BTC",
  "clientTag": "dvotcweb-1755187095542",
  "counterAsset": "USD",
  "createdAt": "2025-08-14T15:58:15.641478+00:00",
  "filledAt": null,
  "cancelledAt": "2025-08-14T15:58:25.186052+00:00",
  "limitPrice": "118240.00",
  "orderType": "Limit",
  "price": 118240,
  "quantity": 0.1,
  "side": "Buy",
  "source": "WS",
  "status": "Cancelled",
  "text": "Your Buy order for BTC at 118240.00 BTC has been cancelled.",
  "user": {
    "_id": "24c98051-02de-472b-be19-6e66bad0cd7e",
    "companyName": "Tech Solutions Inc",
    "firstName": "Mike",
    "lastName": "Johnson",
    "groupAccount": null,
    "uuid": "24c98051-02de-472b-be19-6e66bad0cd7e",
    "email": "mike.johnson@techsolutions.com"
  },
  "userEmail": "mike.johnson@techsolutions.com",
  "userName": "Mike Johnson",
  "notificationId": "1755187105189-0"
}
```

### BATCH_CREATED

Triggered when a new settlement batch is created.

```json
{
  "batchDetails": [
    {
      "symbol": "BTC",
      "net_quantity": "0.1"
    },
    {
      "symbol": "SOL",
      "net_quantity": "0.36701500"
    },
    {
      "symbol": "USD",
      "net_quantity": "-11798.1775449000"
    },
    {
      "symbol": "ETH",
      "net_quantity": "-0.02273900"
    }
  ],
  "userName": "Sarah Wilson",
  "userEmail": "sarah.wilson@cryptofund.io",
  "batch_uuid": "9cadefb6-6aef-49ff-a684-d7130d6b456a",
  "user": {
    "_id": "24c98051-02de-472b-be19-6e66bad0cd7e",
    "uuid": "24c98051-02de-472b-be19-6e66bad0cd7e",
    "companyName": "Crypto Fund LLC",
    "groupAccount": null
  },
  "text": "A new batch 9cadefb6-6aef-49ff-a684-d7130d6b456a is created for your account sarah.wilson@cryptofund.io",
  "notificationId": "1755187132393-0"
}
```

### SETTLEMENT_ADDED

Triggered when a settlement is added to a batch.

```json
{
  "info": {
    "id": 5167,
    "type": "SettlementInfo",
    "batch_id": 1506,
    "user_id": 1038,
    "asset_id": 1,
    "net_quantity": -0.1,
    "created_at": "2025-08-14T15:59:03.204552+00:00",
    "updated_at": "2025-08-14T15:59:03.204552+00:00",
    "updated_by": 1038,
    "reference": "Settle BTC",
    "settlement_source": null,
    "asset": "BTC"
  },
  "batchDetails": [
    {
      "symbol": "BTC",
      "net_quantity": "0.1"
    },
    {
      "symbol": "SOL",
      "net_quantity": "0.36701500"
    },
    {
      "symbol": "USD",
      "net_quantity": "-11798.1775449000"
    },
    {
      "symbol": "ETH",
      "net_quantity": "-0.02273900"
    }
  ],
  "userName": "Robert Chen",
  "userEmail": "robert.chen@digitalassets.com",
  "batch_uuid": "9cadefb6-6aef-49ff-a684-d7130d6b456a",
  "user": {
    "_id": "24c98051-02de-472b-be19-6e66bad0cd7e",
    "uuid": "24c98051-02de-472b-be19-6e66bad0cd7e",
    "companyName": "Digital Assets Corp",
    "groupAccount": null
  },
  "text": "A new settlement of -0.1 BTC has been added to your batch 9cadefb6-6aef-49ff-a684-d7130d6b456a for the account robert.chen@digitalassets.com",
  "notificationId": "1755187143221-0"
}
```

### BATCH_SETTLED

Triggered when a batch is fully settled.

```json
{
  "info": {
    "id": 5170,
    "type": "SettlementInfo",
    "batch_id": 1506,
    "user_id": 1038,
    "asset_id": 85,
    "net_quantity": -0.367015,
    "created_at": "2025-08-14T15:59:08.677034+00:00",
    "updated_at": "2025-08-14T15:59:08.677034+00:00",
    "updated_by": 1038,
    "reference": "SYSTEM ENTERED FOR SETTLE",
    "settlement_source": null,
    "asset": "SOL"
  },
  "batchDetails": [
    {
      "symbol": "BTC",
      "net_quantity": "0.1"
    },
    {
      "symbol": "SOL",
      "net_quantity": "0.36701500"
    },
    {
      "symbol": "USD",
      "net_quantity": "-11798.1775449000"
    },
    {
      "symbol": "ETH",
      "net_quantity": "-0.02273900"
    }
  ],
  "userName": "Lisa Anderson",
  "userEmail": "lisa.anderson@blockchain.ventures",
  "batch_uuid": "9cadefb6-6aef-49ff-a684-d7130d6b456a",
  "user": {
    "_id": "24c98051-02de-472b-be19-6e66bad0cd7e",
    "uuid": "24c98051-02de-472b-be19-6e66bad0cd7e",
    "companyName": "Blockchain Ventures",
    "groupAccount": null
  },
  "text": "Batch 9cadefb6-6aef-49ff-a684-d7130d6b456a settled for the account lisa.anderson@blockchain.ventures",
  "notificationId": "1755187148715-0"
}
```

## Code Examples

### Node.js Signature Verification( This is a sample and not thoroughly tested)

```javascript
const crypto = require('crypto');

function verifyWebhookSignature(payload, signature, secret) {
  const expectedSignature = crypto
    .createHmac('sha256', secret)
    .update(payload, 'utf8')
    .digest('base64');
  
  return crypto.timingSafeEqual(
    Buffer.from(signature, 'base64'),
    Buffer.from(expectedSignature, 'base64')
  );
}

const express = require('express');
const app = express();

app.use('/webhook', express.raw({ type: 'application/json' }));

app.post('/webhook', (req, res) => {
  const signature = req.headers['dv-signature'];
  const keyId = req.headers['dv-signature-key'];
  const messageId = req.headers['dv-message-id'];
  const retryCount = req.headers['dv-attempted-retries'] || '0';
  const payload = req.body.toString('utf8');
  
  if (!signature || !keyId) {
    console.error('Missing signature or key ID');
    return res.status(401).send('Missing signature or key ID');
  }
  
  const secret = getSecretForKeyId(keyId); // Implement this function
  if (!secret) {
    console.error('Unknown key ID:', keyId);
    return res.status(401).send('Unknown key ID');
  }
  
  if (!verifyWebhookSignature(payload, signature, secret)) {
    console.error('Invalid webhook signature');
    return res.status(401).send('Unauthorized');
  }
  
  const data = JSON.parse(payload);
  console.log(`Received webhook (attempt ${retryCount}):`, data.text);
  
  if (data._id && data.asset) {
    if (data.status === 'Complete') {
      handleOrderFilled(data);
    } else if (data.status === 'Open') {
      handleOrderCreated(data);
    } else if (data.status === 'Cancelled') {
      handleOrderCancelled(data);
    }
  } else if (data.batch_uuid && data.batchDetails) {
    if (data.info && data.info.type === 'SettlementInfo') {
      if (data.text.includes('settled for the account')) {
        handleBatchSettled(data);
      } else {
        handleSettlementAdded(data);
      }
    } else {
      handleBatchCreated(data);
    }
  }

  res.status(200).send('OK');
});

function handleOrderFilled(data) {
  console.log(`Order ${data._id} filled: ${data.quantity} ${data.asset} at ${data.price}`);
}

function handleOrderCreated(data) {
  console.log(`New order created: ${data._id}`);
}

function handleBatchSettled(data) {
  console.log(`Batch settled: ${data.batch_uuid}`);
}

app.listen(3000, () => {
  console.log('Webhook server listening on port 3000');
});
```

## Best Practices

### Security

1. **Always verify signatures** before processing webhook data
2. **Use HTTPS** for your webhook endpoints
3. **Store secrets securely** using environment variables or secret management systems
4. **Implement rate limiting** to prevent abuse
5. **Use constant-time comparison** when verifying signatures

### Reliability

1. **Return HTTP 200** quickly to acknowledge receipt
2. **Process webhooks asynchronously** for complex operations
3. **Implement idempotency** using the `notificationId` field
4. **Handle retries gracefully** by checking `X-Retry-Count` header
5. **Log webhook events** for debugging and monitoring

### Error Handling

1. **Return appropriate HTTP status codes**:
   - `200-299`: Success (no retry)
   - `400-499`: Client error (no retry)
   - `500-599`: Server error (will retry)
2. **Implement circuit breakers** for downstream services
3. **Monitor webhook delivery success rates**
4. **Set up alerting** for failed webhook deliveries