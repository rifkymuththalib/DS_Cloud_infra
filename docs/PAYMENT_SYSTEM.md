# Payment System Design

## Overview
The platform operates a dual-currency payment system:
- **Revenue (Inbound)**: Collect from users via credit cards and PayPal (USD, EUR, etc.)
- **Costs (Outbound)**: Pay contributors via USDT (cryptocurrency stablecoin)

This document outlines the architecture, workflows, and compliance requirements for the payment system.

## Objectives

1. **Seamless User Experience**: Easy payment methods (credit card, PayPal)
2. **Transparent Contributor Payments**: Clear, timely USDT payments
3. **Financial Compliance**: PCI-DSS, AML/KYC, tax regulations
4. **Accurate Billing**: Usage-based metering and invoicing
5. **Fraud Prevention**: Detect and prevent payment fraud
6. **Financial Reconciliation**: Track all money in/out, profit margins

---

## Payment Flow Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    USER PAYMENT FLOW                         │
└─────────────────────────────────────────────────────────────┘
User → Credit Card/PayPal → Stripe/PayPal API → Platform Account
                                                ↓
                                        Platform Revenue (USD/EUR)

┌─────────────────────────────────────────────────────────────┐
│                CONTRIBUTOR PAYMENT FLOW                      │
└─────────────────────────────────────────────────────────────┘
Platform Account → USDT Purchase → Smart Contract/Manual → Contributor Wallet
                                                              ↓
                                                    Contributor Earnings (USDT)
```

---

## Part 1: User Payments (Revenue Collection)

### Supported Payment Methods

#### 1. Credit/Debit Cards (via Stripe)
- **Supported Cards**: Visa, Mastercard, American Express, Discover
- **Regions**: Global
- **Processing Fee**: ~2.9% + $0.30 per transaction
- **Settlement Time**: 2-7 business days

#### 2. PayPal
- **Regions**: 200+ countries
- **Processing Fee**: ~3.49% + $0.49 per transaction
- **Settlement Time**: 1-2 business days

#### 3. Future Payment Methods (Roadmap)
- Bank transfers (ACH, SEPA)
- Digital wallets (Apple Pay, Google Pay)
- Cryptocurrency (Bitcoin, Ethereum) - for users who prefer it

### Payment Integration Architecture

#### Stripe Integration

```python
# Stripe Payment Intent Flow
from stripe import PaymentIntent, Customer

def create_payment_intent(user_id, amount_usd):
    """
    Create a payment intent for user billing
    """
    # Get or create Stripe customer
    customer = get_or_create_stripe_customer(user_id)

    # Create payment intent
    intent = PaymentIntent.create(
        amount=int(amount_usd * 100),  # Convert to cents
        currency='usd',
        customer=customer.id,
        payment_method_types=['card'],
        metadata={
            'user_id': user_id,
            'billing_period': '2024-01',
        }
    )

    return intent

def handle_payment_success(payment_intent):
    """
    Webhook handler for successful payment
    """
    user_id = payment_intent.metadata['user_id']
    amount = payment_intent.amount / 100

    # Record payment in database
    Payment.create(
        user_id=user_id,
        amount=amount,
        currency='usd',
        payment_method='stripe_card',
        stripe_payment_intent_id=payment_intent.id,
        status='succeeded'
    )

    # Credit user account
    UserAccount.add_credit(user_id, amount)

    # Send receipt
    send_receipt_email(user_id, payment_intent)
```

#### PayPal Integration

```python
from paypalrestsdk import Payment as PayPalPayment

def create_paypal_payment(user_id, amount_usd):
    """
    Create PayPal payment
    """
    payment = PayPalPayment({
        "intent": "sale",
        "payer": {"payment_method": "paypal"},
        "redirect_urls": {
            "return_url": "https://platform.com/payment/success",
            "cancel_url": "https://platform.com/payment/cancel"
        },
        "transactions": [{
            "amount": {
                "total": str(amount_usd),
                "currency": "USD"
            },
            "description": f"Cloud Services - Invoice #{invoice_id}"
        }]
    })

    if payment.create():
        return payment
    else:
        raise PaymentError(payment.error)
```

### Pricing Models

#### 1. Pay-As-You-Go (Default)
- **Billing**: Monthly, based on actual usage
- **Minimum**: None
- **Best For**: Small businesses, developers, variable workloads

**Pricing Example**:
```
Compute Instances:
  - Small (1 vCPU, 2GB RAM):   $0.02/hour
  - Medium (2 vCPU, 4GB RAM):  $0.04/hour
  - Large (4 vCPU, 8GB RAM):   $0.08/hour
  - GPU (T4):                  $0.35/hour
  - GPU (V100):                $1.20/hour

Storage:
  - Object Storage:            $0.023/GB/month
  - Block Storage (SSD):       $0.10/GB/month

Data Transfer:
  - Inbound:                   Free
  - Outbound (first 10GB):     Free
  - Outbound (>10GB):          $0.09/GB
```

#### 2. Reserved Capacity
- **Commitment**: 1-year or 3-year contract
- **Discount**: 30% (1-year) or 50% (3-year)
- **Best For**: Predictable workloads, cost optimization

#### 3. Enterprise Plans
- **Custom pricing**
- **Dedicated support**
- **SLA guarantees**
- **Volume discounts**

### Billing Engine

#### Usage Metering

```python
class UsageMeter:
    """
    Track resource usage for billing
    """

    def record_compute_usage(self, user_id, instance_id, hours):
        """
        Record compute hours
        """
        UsageRecord.create(
            user_id=user_id,
            resource_type='compute',
            resource_id=instance_id,
            quantity=hours,
            unit='hours',
            timestamp=datetime.utcnow()
        )

    def record_storage_usage(self, user_id, volume_id, gb_hours):
        """
        Record storage GB-hours
        """
        UsageRecord.create(
            user_id=user_id,
            resource_type='storage',
            resource_id=volume_id,
            quantity=gb_hours,
            unit='gb_hours',
            timestamp=datetime.utcnow()
        )

    def calculate_monthly_bill(self, user_id, year, month):
        """
        Calculate total bill for the month
        """
        # Get all usage records for the month
        records = UsageRecord.filter(
            user_id=user_id,
            timestamp__year=year,
            timestamp__month=month
        )

        total = 0

        for record in records:
            rate = get_pricing_rate(record.resource_type, record.instance_type)
            total += record.quantity * rate

        return total
```

#### Invoice Generation

```python
def generate_monthly_invoice(user_id, year, month):
    """
    Generate invoice for user
    """
    # Calculate total usage
    usage_breakdown = calculate_usage_breakdown(user_id, year, month)

    # Apply discounts, credits
    subtotal = sum(item['cost'] for item in usage_breakdown)
    discounts = apply_discounts(user_id, subtotal)
    credits = apply_account_credits(user_id)

    total = subtotal - discounts - credits

    # Create invoice
    invoice = Invoice.create(
        user_id=user_id,
        billing_period=f"{year}-{month:02d}",
        subtotal=subtotal,
        discounts=discounts,
        credits=credits,
        total=total,
        status='pending',
        due_date=datetime(year, month, 15)  # Due on 15th
    )

    # Generate PDF
    pdf = generate_invoice_pdf(invoice)

    # Send email
    send_invoice_email(user_id, invoice, pdf)

    return invoice
```

### Payment Collection Workflow

```
Day 1 of Month:
├─ Calculate usage for previous month
├─ Generate invoices
└─ Email invoices to users

Day 5 of Month:
├─ Attempt automatic payment (saved card/PayPal)
└─ If successful: Mark invoice paid
    If failed: Send payment reminder

Day 10 of Month:
└─ Second payment reminder (for unpaid invoices)

Day 15 of Month (Due Date):
└─ Final payment reminder

Day 20 of Month:
└─ Suspend services for non-payment
   (After 5 days grace period)

Day 30 of Month:
└─ Terminate services, delete data (with prior warning)
```

---

## Part 2: Contributor Payments (Cost Disbursement)

### Payment Method: USDT (Tether)

**Why USDT?**
- **Stable**: Pegged to USD, minimal volatility
- **Global**: Accepted worldwide, no currency conversion
- **Fast**: Settlement in minutes, not days
- **Low Fees**: Much cheaper than international bank transfers
- **Transparent**: On-chain transactions, publicly verifiable

**Network Options**:
- **Ethereum (ERC-20)**: Most established, higher fees (~$5-20 per transaction)
- **Polygon (Matic)**: Low fees (~$0.01), fast, Ethereum-compatible
- **Tron (TRC-20)**: Very low fees, fast (alternative option)

**Recommended**: Polygon for low fees and speed

### Contributor Payment Workflow

#### 1. Wallet Registration

```python
def register_contributor_wallet(contributor_id, wallet_address, network):
    """
    Register contributor's USDT wallet
    """
    # Validate wallet address format
    if not is_valid_address(wallet_address, network):
        raise InvalidWalletError("Invalid wallet address")

    # Verify ownership (send small test transaction)
    verification_code = generate_verification_code()
    ContributorWallet.create(
        contributor_id=contributor_id,
        wallet_address=wallet_address,
        network=network,
        verification_code=verification_code,
        verified=False
    )

    # Notify contributor to confirm ownership
    send_wallet_verification_email(contributor_id, verification_code)

def verify_wallet_ownership(contributor_id, verification_code):
    """
    Verify wallet ownership via signed message or test transaction
    """
    wallet = ContributorWallet.get(contributor_id=contributor_id)

    if wallet.verification_code == verification_code:
        wallet.verified = True
        wallet.save()
        return True
    return False
```

#### 2. Monthly Payment Calculation

```python
def calculate_contributor_payment(contributor_id, year, month):
    """
    Calculate monthly payment for contributor
    See CONTRIBUTOR_SCORING.md for detailed calculation
    """
    # Get usage data
    usage = get_contributor_usage(contributor_id, year, month)

    # Base earnings
    base_earnings = (
        usage['compute_hours'] * contributor.compute_rate +
        usage['storage_gb_hours'] * contributor.storage_rate +
        usage['gpu_hours'] * contributor.gpu_rate
    )

    # Apply tier bonus
    tier_bonus = get_tier_bonus(contributor.tier)
    earnings_with_bonus = base_earnings * (1 + tier_bonus)

    # Apply score multiplier
    score = contributor.overall_score
    score_multiplier = min(score / 80, 1.2)
    final_earnings = earnings_with_bonus * score_multiplier

    # Deduct penalties
    penalties = calculate_penalties(contributor_id, year, month)
    net_earnings = final_earnings - penalties

    return max(net_earnings, 0)
```

#### 3. Payment Batch Processing

```python
from web3 import Web3
from decimal import Decimal

# Polygon RPC endpoint
w3 = Web3(Web3.HTTPProvider('https://polygon-rpc.com'))

# USDT contract on Polygon
USDT_CONTRACT_ADDRESS = '0xc2132D05D31c914a87C6611C10748AEb04B58e8F'
USDT_ABI = [...]  # ERC-20 ABI

def process_monthly_contributor_payments(year, month):
    """
    Process payments for all contributors
    """
    # Get all active contributors
    contributors = Contributor.filter(status='active')

    payments = []

    for contributor in contributors:
        # Calculate payment
        amount_usd = calculate_contributor_payment(contributor.id, year, month)

        if amount_usd < 10:  # Minimum payout threshold
            # Carry over to next month
            contributor.pending_balance += amount_usd
            continue

        # Add pending balance from previous months
        total_amount = amount_usd + contributor.pending_balance

        # Get wallet
        wallet = ContributorWallet.get(contributor_id=contributor.id, verified=True)

        payments.append({
            'contributor_id': contributor.id,
            'wallet_address': wallet.wallet_address,
            'amount_usd': total_amount,
            'amount_usdt': total_amount  # 1 USDT = 1 USD
        })

        # Reset pending balance
        contributor.pending_balance = 0
        contributor.save()

    # Execute batch payment
    execute_batch_usdt_payment(payments, year, month)

def execute_batch_usdt_payment(payments, year, month):
    """
    Execute batch USDT payment via smart contract or manual process
    """
    # Load USDT contract
    usdt_contract = w3.eth.contract(
        address=USDT_CONTRACT_ADDRESS,
        abi=USDT_ABI
    )

    # Platform's hot wallet (for automated payments)
    platform_wallet = w3.eth.account.from_key(PLATFORM_PRIVATE_KEY)

    for payment in payments:
        try:
            # Convert USD to USDT (6 decimals for USDT)
            amount_usdt_wei = int(Decimal(payment['amount_usdt']) * Decimal(10**6))

            # Build transaction
            txn = usdt_contract.functions.transfer(
                payment['wallet_address'],
                amount_usdt_wei
            ).build_transaction({
                'from': platform_wallet.address,
                'gas': 100000,
                'gasPrice': w3.eth.gas_price,
                'nonce': w3.eth.get_transaction_count(platform_wallet.address),
            })

            # Sign transaction
            signed_txn = w3.eth.account.sign_transaction(txn, PLATFORM_PRIVATE_KEY)

            # Send transaction
            tx_hash = w3.eth.send_raw_transaction(signed_txn.rawTransaction)

            # Wait for confirmation
            receipt = w3.eth.wait_for_transaction_receipt(tx_hash)

            # Record payment
            ContributorPayment.create(
                contributor_id=payment['contributor_id'],
                amount_usd=payment['amount_usd'],
                amount_usdt=payment['amount_usdt'],
                wallet_address=payment['wallet_address'],
                network='polygon',
                tx_hash=receipt['transactionHash'].hex(),
                status='confirmed',
                billing_period=f"{year}-{month:02d}"
            )

            # Notify contributor
            send_payment_confirmation(payment['contributor_id'], receipt)

        except Exception as e:
            # Log error and retry later
            log_payment_error(payment, str(e))
            # Mark for manual review
            flag_for_manual_payment(payment['contributor_id'])
```

#### 4. Payment Schedule

```
Day 1 of Month:
├─ Calculate contributor earnings for previous month
├─ Generate payment reports
└─ Send payment notifications to contributors

Day 2-3 of Month:
├─ Review payment batch (manual check for anomalies)
└─ Prepare USDT in hot wallet

Day 3 of Month (Payment Day):
├─ Execute batch USDT payments
├─ Monitor transaction confirmations
└─ Handle any failed transactions

Day 4 of Month:
└─ Verify all payments successful
   └─ Retry any failed payments
   └─ Manual intervention for edge cases
```

---

## Part 3: Wallet Management & Security

### Platform Wallet Structure

```
┌───────────────────────────────────────────────────────┐
│             PLATFORM WALLET ARCHITECTURE              │
└───────────────────────────────────────────────────────┘

┌─────────────────┐
│  COLD WALLET    │  (Multi-sig, offline)
│  (Gnosis Safe)  │  - Holds 90% of USDT reserves
│  3-of-5 multi-sig  - Requires 3 signatures to spend
└────────┬────────┘  - Stored in hardware wallets
         │
         │ (Periodic refills)
         │
         ▼
┌─────────────────┐
│  HOT WALLET     │  (Online, automated)
│  (Single-sig)   │  - Holds 10% of USDT reserves
└─────────────────┘  - Automated monthly payments
                     - Monitored 24/7 for security
```

### Security Measures

#### 1. Multi-Signature Cold Wallet (Gnosis Safe)
- **Signers**: 5 platform executives/board members
- **Threshold**: 3-of-5 required to execute transaction
- **Storage**: Hardware wallets (Ledger, Trezor) in secure locations
- **Purpose**: Long-term reserve storage, large transactions

#### 2. Hot Wallet Security
- **Private Key**: Encrypted at rest (AES-256)
- **Access Control**: Only payment service can access
- **Rate Limiting**: Maximum spend per hour/day
- **Monitoring**: Real-time alerts for unusual activity
- **Auto-Pause**: Automatic pause if anomalies detected

#### 3. Transaction Monitoring
```python
def monitor_hot_wallet():
    """
    Monitor hot wallet for security
    """
    # Check balance
    balance = get_wallet_usdt_balance(HOT_WALLET_ADDRESS)

    if balance < MINIMUM_BALANCE:
        alert_admin("Hot wallet balance low, needs refill")

    if balance > MAXIMUM_BALANCE:
        alert_admin("Hot wallet balance too high, security risk")

    # Check recent transactions
    recent_txs = get_recent_transactions(HOT_WALLET_ADDRESS, limit=100)

    # Detect anomalies
    for tx in recent_txs:
        if tx.amount > LARGE_TX_THRESHOLD:
            alert_admin(f"Large transaction detected: {tx.amount} USDT")

        if tx.to_address not in APPROVED_ADDRESSES:
            alert_admin(f"Transaction to unknown address: {tx.to_address}")
```

### USDT Liquidity Management

#### Purchasing USDT
```python
def purchase_usdt_for_payments(amount_usd):
    """
    Purchase USDT from exchange for contributor payments
    """
    # Option 1: Exchange (Coinbase, Kraken)
    # - Transfer USD to exchange
    # - Market buy USDT
    # - Withdraw to platform wallet

    # Option 2: OTC Desk (for large amounts)
    # - Better rates for $100K+ purchases
    # - Direct transfer to wallet

    # Record purchase
    UsdtPurchase.create(
        amount_usd=amount_usd,
        amount_usdt=amount_usd,  # ~1:1 ratio
        exchange='coinbase',
        purchase_date=datetime.utcnow()
    )
```

#### Monthly Cash Flow Planning
```
Expected Monthly Inflows (User Payments):
  - Credit card/PayPal payments: $100,000

Expected Monthly Outflows (Contributor Payments):
  - USDT payments to contributors: $60,000

Net Cash Flow: +$40,000 (40% margin)

USDT Purchasing Schedule:
  - Weekly purchase: $15,000 USDT
  - Maintain 2-month reserve in cold wallet
```

---

## Part 4: Compliance & Regulations

### PCI-DSS Compliance (Payment Card Industry)

**Requirements**:
1. **Never Store Card Data**: Use Stripe's tokenization
2. **Secure Network**: Firewalls, encryption (TLS 1.3)
3. **Access Control**: Restrict who can access payment systems
4. **Regular Testing**: Penetration testing, vulnerability scanning
5. **Security Policy**: Documented policies and procedures

**Implementation**:
- Use Stripe hosted checkout (Stripe handles PCI compliance)
- Never log card numbers, CVV, or expiration dates
- Quarterly vulnerability scans
- Annual PCI-DSS audit

### AML/KYC (Anti-Money Laundering / Know Your Customer)

**For Users (Fiat Payments)**:
- Basic KYC via Stripe/PayPal (they handle it)
- Additional verification for high-value accounts (>$10K/month)

**For Contributors (USDT Payments)**:
- **Basic Info**: Name, email, address, date of birth
- **Identity Verification**: Government ID (passport, driver's license)
- **Tax Information**: W-9 (US) or W-8BEN (non-US)
- **Wallet Ownership**: Verify they control the wallet

**Threshold for Enhanced KYC**:
- Contributors earning >$10,000/month
- Unusual transaction patterns

```python
def perform_kyc_verification(contributor_id):
    """
    Perform KYC verification for contributor
    """
    contributor = Contributor.get(contributor_id)

    # Collect required information
    required_docs = [
        'government_id',  # Passport, driver's license
        'proof_of_address',  # Utility bill, bank statement
        'tax_form'  # W-9 or W-8BEN
    ]

    # Use KYC service (e.g., Onfido, Jumio, Persona)
    kyc_result = kyc_service.verify(
        name=contributor.name,
        dob=contributor.date_of_birth,
        address=contributor.address,
        documents=contributor.uploaded_docs
    )

    if kyc_result.status == 'approved':
        contributor.kyc_verified = True
        contributor.kyc_verified_at = datetime.utcnow()
        contributor.save()
    else:
        contributor.kyc_status = 'pending_review'
        # Manual review required
```

### Tax Compliance

#### For Platform (Business Taxes)
- **Sales Tax**: Depending on jurisdiction, may need to collect sales tax
- **Corporate Tax**: Pay tax on profits

#### For Users
- **No tax reporting required** (users pay for a service)

#### For Contributors (1099 Reporting - US Only)
- **Threshold**: Contributors earning >$600/year
- **Form 1099-NEC**: Report payments to IRS
- **Deadline**: January 31st of following year

```python
def generate_1099_forms(year):
    """
    Generate 1099 forms for US contributors
    """
    us_contributors = Contributor.filter(
        country='US',
        kyc_verified=True
    )

    for contributor in us_contributors:
        # Calculate total payments for the year
        total_paid = ContributorPayment.filter(
            contributor_id=contributor.id,
            year=year
        ).aggregate(Sum('amount_usd'))['amount_usd__sum']

        if total_paid >= 600:
            # Generate 1099-NEC
            form_1099 = generate_1099_nec(
                recipient_name=contributor.legal_name,
                recipient_tin=contributor.tax_id,  # SSN or EIN
                amount=total_paid,
                year=year
            )

            # File with IRS (electronically)
            file_1099_with_irs(form_1099)

            # Send copy to contributor
            send_1099_to_contributor(contributor.id, form_1099)
```

### GDPR Compliance (EU Data Protection)

**User Data**:
- **Right to Access**: Users can request their data
- **Right to Deletion**: Delete account and data
- **Data Portability**: Export data in machine-readable format
- **Consent**: Explicit consent for data processing

**Implementation**:
```python
def export_user_data(user_id):
    """
    Export all user data (GDPR Article 20)
    """
    user = User.get(user_id)

    data = {
        'profile': user.to_dict(),
        'usage': UsageRecord.filter(user_id=user_id).to_dict(),
        'invoices': Invoice.filter(user_id=user_id).to_dict(),
        'payments': Payment.filter(user_id=user_id).to_dict(),
    }

    return json.dumps(data)

def delete_user_account(user_id):
    """
    Delete user account and data (GDPR Article 17)
    """
    # Terminate all resources
    terminate_all_user_resources(user_id)

    # Anonymize financial records (keep for legal compliance)
    anonymize_financial_records(user_id)

    # Delete personal data
    User.delete(user_id)
```

---

## Part 5: Financial Reconciliation

### Daily Reconciliation

```python
def daily_financial_reconciliation():
    """
    Reconcile daily financials
    """
    today = datetime.utcnow().date()

    # Revenue (user payments)
    stripe_revenue = get_stripe_revenue(today)
    paypal_revenue = get_paypal_revenue(today)
    total_revenue = stripe_revenue + paypal_revenue

    # Costs (contributor payments)
    usdt_payments = get_usdt_payments(today)
    total_costs = usdt_payments

    # Platform costs (infrastructure, staff, etc.)
    platform_costs = get_platform_costs(today)

    # Net profit
    net_profit = total_revenue - total_costs - platform_costs

    # Record in database
    DailyFinancials.create(
        date=today,
        revenue=total_revenue,
        contributor_costs=total_costs,
        platform_costs=platform_costs,
        net_profit=net_profit,
        margin=(net_profit / total_revenue * 100) if total_revenue > 0 else 0
    )

    # Alert if margin too low
    if margin < 20:
        alert_finance_team("Daily margin below target: {margin}%")
```

### Monthly Financial Reports

```
Monthly Financial Summary (January 2025)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

REVENUE
  User Payments (Stripe):       $85,000
  User Payments (PayPal):        $15,000
  ─────────────────────────────────────
  Total Revenue:                $100,000

COSTS
  Contributor Payments (USDT):  $60,000
  Infrastructure (AWS, etc.):    $8,000
  Payment Processing Fees:       $3,200
  Staff Salaries:               $20,000
  ─────────────────────────────────────
  Total Costs:                  $91,200

PROFIT
  Net Profit:                    $8,800
  Gross Margin:                    40%
  Net Margin:                     8.8%

KEY METRICS
  Active Users:                     850
  Active Contributors:              180
  Avg Revenue per User:         $117.65
  Avg Cost per Contributor:     $333.33
```

---

## Part 6: Fraud Prevention

### User Fraud Detection

```python
def detect_user_fraud(user_id):
    """
    Detect potentially fraudulent user activity
    """
    flags = []

    # Check for stolen cards
    failed_payments = Payment.filter(
        user_id=user_id,
        status='failed',
        created_at__gt=datetime.utcnow() - timedelta(days=7)
    ).count()

    if failed_payments > 3:
        flags.append("Multiple failed payments")

    # Check for unusual usage patterns
    usage = get_recent_usage(user_id, days=7)
    if usage > get_avg_usage(user_id) * 5:
        flags.append("Unusual spike in usage")

    # Check for multiple accounts (same card)
    duplicate_card_users = detect_duplicate_payment_methods(user_id)
    if duplicate_card_users:
        flags.append("Payment method used by multiple accounts")

    # Check for high-risk countries (if applicable)
    if user.country in HIGH_RISK_COUNTRIES:
        flags.append("High-risk country")

    if flags:
        # Require additional verification
        user.requires_verification = True
        user.save()
        alert_fraud_team(user_id, flags)
```

### Contributor Fraud Detection

```python
def detect_contributor_fraud(contributor_id):
    """
    Detect potentially fraudulent contributor activity
    """
    flags = []

    # Check for fake resources (reporting more than they have)
    reported_resources = contributor.reported_cpu_count
    actual_resources = measure_actual_cpu_count(contributor_id)

    if reported_resources > actual_resources * 1.1:
        flags.append("Reported resources exceed actual")

    # Check for score gaming
    score_improvement = contributor.current_score - contributor.last_month_score
    if score_improvement > 20:
        flags.append("Suspicious score improvement")

    # Check for multiple contributors from same IP
    duplicate_ip_contributors = detect_duplicate_ips(contributor_id)
    if duplicate_ip_contributors:
        flags.append("Multiple contributors from same IP")

    if flags:
        contributor.fraud_flags = flags
        contributor.status = 'under_review'
        contributor.save()
        alert_security_team(contributor_id, flags)
```

---

## Summary

The payment system is designed to:

1. **User Payments (Revenue)**:
   - Accept credit cards (Stripe) and PayPal
   - Usage-based billing with monthly invoicing
   - Automated payment collection
   - PCI-DSS compliant

2. **Contributor Payments (Costs)**:
   - Pay in USDT (stablecoin)
   - Calculated based on usage and quality scores
   - Monthly automated batch payments
   - Low fees using Polygon network

3. **Security & Compliance**:
   - Multi-sig cold wallet for reserves
   - Hot wallet for automated payments
   - KYC/AML for high-value contributors
   - Tax reporting (1099 forms)
   - GDPR compliance

4. **Financial Management**:
   - Daily reconciliation
   - Monthly financial reporting
   - Target 30-40% gross margin
   - Fraud detection and prevention

This dual-currency system allows the platform to serve global users with familiar payment methods while compensating global contributors with a borderless, efficient cryptocurrency.
