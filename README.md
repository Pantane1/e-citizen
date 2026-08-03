This comprehensive, production-ready developer guide outlines the process for integrating the **eCitizen Gateway (PesaFlow Engine)** alongside the **KCB Buni Unified API Platform**.

This documentation provides the exact implementation details, explicit sandbox and production URLs, and clean PHP code samples to help you build a secure, production-grade checkout and invoicing engine from scratch.

---

# 🏛️ Unified Government & Banking API Integration Guide

### Multi-Tenant Checkout Engine: eCitizen Gateway (PesaFlow v2.1) & KCB Buni Platform

This framework is built for developers who need to manage automated invoicing, process cross-border credit cards, handle mobile money (STK Push), and integrate directly with public service payment systems (such as eCitizen) or private enterprise platforms.

---

## 🗺️ 1. Architecture Ecosystem & Direct Endpoint Mapping

```
                                      +-------------------------------+
                                      |   Your Application Backend    |
                                      +-------------------------------+
                                          /                       \
                     [eCitizen Payments] /                         \ [Private/Corporate Payments]
                                        v                           v
                +-------------------------------+           +-------------------------------+
                | eCitizen Module (PesaFlow v2.1|           |      KCB Buni API Module      |
                +-------------------------------+           +-------------------------------+
                 - Hash Generation (SHA256 HMAC)             - OAuth2 Tokenization Engine
                 - Secure Iframe Embedding                   - Direct M-PESA STK Push Request
                 - Post-Back Payment Verification            - Merchant Hosted Card Checkout

```

### 🛰️ Complete Global Endpoint Catalog

#### eCitizen (PesaFlow) Engine

* **Sandbox Payment Gateway URL:** `[https://test.pesaflow.com/PaymentAPI/iframev2.1.php](https://test.pesaflow.com/PaymentAPI/iframev2.1.php)`
* **Production Payment Gateway URL:** `[https://payments.ecitizen.go.ke/PaymentAPI/iframev2.1.php](https://payments.ecitizen.go.ke/PaymentAPI/iframev2.1.php)`
* **Sandbox Verification Endpoint:** `[https://test.pesaflow.com/api/v1/transactions/verify](https://test.pesaflow.com/api/v1/transactions/verify)`
* **Production Verification Endpoint:** `[https://api.pesaflow.com/api/v1/transactions/verify](https://api.pesaflow.com/api/v1/transactions/verify)`

#### KCB Buni Developer Infrastructure

* **Global OAuth2 Tokenizer URL:** `[https://uat.buni.kcbgroup.com/token?grant_type=client_credentials](https://uat.buni.kcbgroup.com/token?grant_type=client_credentials)`
* **Sandbox M-PESA STK Push URL:** `[https://uat.buni.kcbgroup.com/mm/api/request/1.0.0/stkpush](https://uat.buni.kcbgroup.com/mm/api/request/1.0.0/stkpush)`
* **Production M-PESA STK Push URL:** `[https://api.buni.kcbgroup.com/mm/api/request/1.0.0/stkpush](https://api.buni.kcbgroup.com/mm/api/request/1.0.0/stkpush)`
* **Sandbox Hosted Card Session URL:** `[https://uat.buni.kcbgroup.com/checkout/v1/session](https://uat.buni.kcbgroup.com/checkout/v1/session)`
* **Production Hosted Card Session URL:** `[https://api.buni.kcbgroup.com/checkout/v1/session](https://api.buni.kcbgroup.com/checkout/v1/session)`

---

## 📑 2. Module A: eCitizen / PesaFlow Integration Blueprint

The eCitizen platform runs on a 3-step lifecycle: Secure Hash Generation $\rightarrow$ Gateway Redirection $\rightarrow$ Post-back Verification.

### Step 1: Secure Hash Signature Engine

To ensure your transactions originate from a trusted environment, you must sign the payload by generating a unique cryptographic signature. Use this implementation:

```php
<?php

class EcitizenGatewayEngine {
    
    /**
     * Generates a secure base64-encoded SHA256 HMAC hash for eCitizen Iframe initialization.
     * 
     * @param string $api_client_id  Assigned to you uniquely by the eCitizen/PesaFlow team.
     * @param string $ref_no         Your system's unique transaction/invoice reference number.
     * @param string $api_client_key Secret cryptographic key assigned by eCitizen.
     * @return string
     */
    public function generateSecureHashEcitizen($api_client_id, $ref_no, $api_client_key) {
        // Concatenate API Client ID and reference number to form the raw base data string
        $datastring = $api_client_id . $ref_no;
        
        // Compute the binary/hex cryptographic signature using SHA256 HMAC mechanism
        $hash = hash_hmac("sha256", $datastring, $api_client_key);
        
        // Encode the final token signature into Base64 format for safe HTTP transfer
        $secure_hash = base64_encode($hash);
        
        return $secure_hash;
    }
}

```

### Step 2: Form Payload Generation & Iframe Redirection

Once you have generated your `secure_hash`, render a secure form that automatically sends the user to the eCitizen environment:

```html
<!-- For Testing/Sandbox, replace the action with: https://test.pesaflow.com/PaymentAPI/iframev2.1.php -->
<form id="ecitizenCheckoutForm" action="https://payments.ecitizen.go.ke/PaymentAPI/iframev2.1.php" method="POST">
    <!-- Cryptographic & Authentication Credentials -->
    <input type="hidden" name="api_client_id" value="YOUR_ASSIGNED_CLIENT_ID" />
    <input type="hidden" name="secure_hash" value="<?php echo $secure_hash; ?>" />
    
    <!-- Transaction Tracking Metrics -->
    <input type="hidden" name="ref_no" value="INV-2026-X009" />
    <input type="hidden" name="amount" value="3500.00" />
    <input type="hidden" name="currency" value="KES" />
    
    <!-- Customer Demographics Information -->
    <input type="hidden" name="customer_name" value="John Doe" />
    <input type="hidden" name="customer_email" value="johndoe@example.com" />
    <input type="hidden" name="customer_phone" value="254712345678" />
    
    <!-- Application Callbacks -->
    <input type="hidden" name="callback_url" value="https://yourdomain.com/payments/ecitizen-callback" />
    
    <button type="submit" class="btn-checkout">Proceed to eCitizen Payment</button>
</form>

```

### Step 3: Server-Side Payment Verification (The Hardening Loop)

Never mark an eCitizen invoice as "Paid" based solely on a frontend redirect. Your backend must call the verification service to verify the payment status:

```php
<?php

class EcitizenVerifier {
    
    /**
     * Verifies payment status directly with eCitizen core servers.
     * 
     * @param string $ref_no
     * @param string $api_client_id
     * @param string $api_client_key
     * @return array|bool
     */
    public function verifyTransaction($ref_no, $api_client_id, $api_client_key) {
        // Build payload for verification
        $verificationData = [
            'api_client_id' => $api_client_id,
            'ref_no'        => $ref_no,
            'timestamp'     => time()
        ];
        
        // Generate security token signature specifically for verification request context
        $signatureStr = $api_client_id . $ref_no . $verificationData['timestamp'];
        $verificationData['signature'] = base64_encode(hash_hmac("sha256", $signatureStr, $api_client_key));
        
        // Target endpoint configuration (Switch to Sandbox endpoint if executing non-live tests)
        $endpoint = "https://api.pesaflow.com/api/v1/transactions/verify";
        
        $ch = curl_init($endpoint);
        curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
        curl_setopt($ch, CURLOPT_POST, true);
        curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode($verificationData));
        curl_setopt($ch, CURLOPT_HTTPHEADER, ['Content-Type: application/json']);
        
        $response = curl_exec($ch);
        curl_close($ch);
        
        $result = json_decode($response, true);
        
        // If statusCode validates as 00, transaction successfully cleared the treasury systems
        if (isset($result['statusCode']) && $result['statusCode'] === "00") {
            return $result; // Returns full tracking log payload
        }
        
        return false;
    }
}

```

---

## 💳 3. Module B: KCB Buni Engine Core Integration

The KCB Buni architecture allows you to handle card settlements and mobile money collections outside of the eCitizen environment for direct business accounts.

### Step 1: Dynamic OAuth2 Generation Middleware

```php
<?php

class KcbTokenService {
    
    /**
     * Requests a fresh 1-hour authentication bearer token from KCB Buni platform.
     */
    public static function getAccessToken($consumerKey, $consumerSecret) {
        $url = "https://uat.buni.kcbgroup.com/token?grant_type=client_credentials";
        
        $headers = [
            "Authorization: Basic " . base64_encode($consumerKey . ":" . $consumerSecret),
            "Content-Type: application/x-www-form-urlencoded"
        ];
        
        $ch = curl_init($url);
        curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
        curl_setopt($ch, CURLOPT_HTTPHEADER, $headers);
        curl_setopt($ch, CURLOPT_POST, true);
        
        $response = curl_exec($ch);
        curl_close($ch);
        
        $data = json_decode($response, true);
        return $data['access_token'] ?? null;
    }
}

```

### Step 2: Triggering M-PESA STK Push Checkout

```php
<?php

class KcbMobileMoney {
    
    public function initiateStkPush($token, $phone, $amount, $invoiceRef, $callbackUrl) {
        // Target URL configuration - Replace with production domain when launching live system
        $url = "https://uat.buni.kcbgroup.com/mm/api/request/1.0.0/stkpush";
        
        $payload = [
            "phoneNumber" => $phone, // Format: 2547XXXXXXXX
            "amount" => (string)$amount,
            "invoiceNumber" => $invoiceRef,
            "sharedShortCode" => true,
            "orgShortCode" => "522522", // Default KCB Sandbox Buni Shortcode
            "orgPassKey" => "",
            "callbackUrl" => $callbackUrl,
            "transactionDescription" => "Payment for Invoice Reference #" . $invoiceRef
        ];
        
        $ch = curl_init($url);
        curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
        curl_setopt($ch, CURLOPT_POST, true);
        curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode($payload));
        curl_setopt($ch, CURLOPT_HTTPHEADER, [
            "Authorization: Bearer " . $token,
            "Content-Type: application/json"
        ]);
        
        $response = curl_exec($ch);
        curl_close($ch);
        
        return json_decode($response, true);
    }
}

```

### Step 3: Initializing Global Card Acquiring Sessions

```php
<?php

class KcbCardAcquiring {
    
    public function createCardSession($token, $amount, $invoiceRef, $successUrl, $cancelUrl) {
        // Target URL configuration - Replace with production domain when launching live system
        $url = "https://uat.buni.kcbgroup.com/checkout/v1/session";
        
        $payload = [
            "amount" => number_format($amount, 2, '.', ''),
            "currency" => "KES",
            "reference" => $invoiceRef,
            "returnUrl" => $successUrl,
            "cancelUrl" => $cancelUrl,
            "description" => "Card Payment Processing for Invoice #" . $invoiceRef
        ];
        
        $ch = curl_init($url);
        curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
        curl_setopt($ch, CURLOPT_POST, true);
        curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode($payload));
        curl_setopt($ch, CURLOPT_HTTPHEADER, [
            "Authorization: Bearer " . $token,
            "Content-Type: application/json"
        ]);
        
        $response = curl_exec($ch);
        curl_close($ch);
        
        return json_decode($response, true); // Extract ['paymentUrl'] and redirect user's browser
    }
}

```

---

## 📡 4. Production Instant Payment Notification (IPN) Listener

This unified script acts as a shared callback route to process incoming payment notifications from both platforms. It validates the payment, updates your database, and prevents duplicate entries.

```php
<?php

// Prevent unauthenticated GET operations from snooping endpoint
if ($_SERVER['REQUEST_METHOD'] !== 'POST') {
    http_response_code(405);
    exit("Method Not Allowed");
}

// Intercept raw inbound callback input stream
$rawPayload = file_get_contents('php://input');
$notification = json_decode($rawPayload, true);

if (!$notification) {
    http_response_code(400);
    exit("Bad Request: Invalid Payload JSON Mapping");
}

// --- CONTEXT PARSING ENGINE ---

// Scenario A: Handshaking with KCB M-PESA Service Structure
if (isset($notification['Body']['stkCallback'])) {
    $callbackData = $notification['Body']['stkCallback'];
    $resultCode = $callbackData['ResultCode'];
    
    if ($resultCode === 0) { // 0 confirms success status explicitly
        $items = $callbackData['CallbackMetadata']['Item'];
        $invoiceRef = null;
        $receiptNumber = null;
        
        foreach ($items as $item) {
            if ($item['Name'] === 'InvoiceNumber') $invoiceRef = $item['Value'];
            if ($item['Name'] === 'MpesaReceiptNumber') $receiptNumber = $item['Value'];
        }
        
        executeDatabaseUpdate($invoiceRef, $receiptNumber, "KCB_MPESA");
    }
} 
// Scenario B: Handshaking with eCitizen / PesaFlow System Structure
else if (isset($notification['transaction_reference']) && isset($notification['status'])) {
    $invoiceRef = $notification['client_reference'];
    $receiptNumber = $notification['transaction_reference'];
    
    if ($notification['status'] === 'SUCCESSFUL') {
        executeDatabaseUpdate($invoiceRef, $receiptNumber, "ECITIZEN_GATEWAY");
    }
}

/**
 * Updates invoice status in the database to prevent duplicate processing.
 */
function executeDatabaseUpdate($invoiceId, $reconciliationToken, $paymentGatewayVendor) {
    // Connect to your database
    $db = new PDO('mysql:host=localhost;dbname=billing_system;charset=utf8', 'db_user', 'secure_password');
    
    // Check if the transaction has already been processed (idempotency check)
    $stmt = $db->prepare("SELECT id FROM transactions WHERE receipt_token = :token LIMIT 1");
    $stmt->execute([':token' => $reconciliationToken]);
    
    if ($stmt->fetch()) {
        // Transaction already processed, return 200 OK to stop duplicate webhooks
        http_response_code(200);
        exit("Success: Idempotent transaction ignored.");
    }
    
    // Update invoice status to PAID
    $updateInvoice = $db->prepare("UPDATE invoices SET status = 'PAID', paid_at = NOW() WHERE invoice_number = :invoice");
    $updateInvoice->execute([':invoice' => $invoiceId]);
    
    // Record the payment details in your transaction ledger
    $logTransaction = $db->prepare("INSERT INTO transactions (invoice_number, receipt_token, gateway, status) VALUES (:invoice, :token, :gateway, 'SUCCESS')");
    $logTransaction->execute([
        ':invoice' => $invoiceId,
        ':token'   => $reconciliationToken,
        ':gateway' => $paymentGatewayVendor
    ]);
    
    // Return a clean 200 HTTP status code to acknowledge receipt of the notification
    http_response_code(200);
    echo json_encode(["status" => "Core Ledger Reconciled Successfully"]);
}

```

---

## 🛡️ 5. Production Environment Checklist

Before moving your code from a sandbox environment to live production URLs, complete these security steps:

1. **Verify Webhook Signatures:** Always check the cryptographic signature headers sent by the eCitizen and KCB platforms against your secret keys to ensure incoming webhooks are authentic.
2. **Implement Idempotency Checks:** Use the `executeDatabaseUpdate` logic shown above to check your database for existing receipt tokens before processing a payment. This prevents duplicate updates if a platform sends the same webhook more than once.
3. **Set Up Token Caching:** Do not request a new KCB bearer token for every checkout. Store the token in a fast cache (like Redis) and use it for its full 1-hour lifespan, refreshing it only when it expires.
4. **Configure HTTPS and Security Profiles:** Production environments will reject plain HTTP connections. Ensure your application backend uses a valid SSL/TLS certificate to secure data transfer.


## 👤 Author

**Wamuhu Martin** (Pantane1)

- Support: [pay-me](https://pantane.is-a.dev/support)

<p align="center">
  <a href="#"><img src="https://github.com/Pantane1/nf/blob/main/public/ph.png" alt="ph-logo">
</p>

<p align="center">
  <a href="#"><img src="http://readme-typing-svg.herokuapp.com?color=ACAF50&center=true&vCenter=true&multiline=false&lines=Built+Different" alt="pantane">
</p>
