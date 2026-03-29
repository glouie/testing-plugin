# Push-Down Rules Reference

This document provides decision rules for determining the appropriate test level for different types of code. Use these rules when identifying push-down opportunities in pyramid-check analysis.

## Test Level Decision Tree

```
┌─────────────────────────────────────────────────────────────┐
│              Start: What does the code do?                  │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
              ┌─────────────────────────────┐
              │ Does it make external calls? │
              │ (DB, API, filesystem, etc.)  │
              └─────────────────────────────┘
                    │                    │
                    │ Yes                │ No
                    ▼                    ▼
    ┌───────────────────────┐    ┌──────────────────┐
    │ Does it have complex  │    │  Pure function?  │
    │ logic before/after    │    │  (deterministic, │
    │ external call?        │    │   no side fx)    │
    └───────────────────────┘    └──────────────────┘
            │           │                 │
            │ Yes       │ No              │ Yes
            ▼           ▼                 ▼
    ┌────────────┐  ┌────────────┐  ┌──────────┐
    │ BOTH:      │  │ Integration│  │   Unit   │
    │ - Unit for │  │    Test    │  │   Test   │
    │   logic    │  │            │  │          │
    │ - Integ for│  └────────────┘  └──────────┘
    │   external │
    └────────────┘
```

## Rule Categories

### 1. Pure Functions → Unit Tests

**Characteristics:**
- Same inputs always produce same outputs
- No side effects (no DB writes, API calls, file changes)
- No global state mutation
- Deterministic behavior

**Examples:**

**Python:**
```python
# UNIT TEST
def calculate_discount(price, discount_rate):
    return price * discount_rate

# UNIT TEST
def validate_email(email):
    regex = r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
    return re.match(regex, email) is not None

# UNIT TEST
def format_currency(amount, currency_code):
    if currency_code == "USD":
        return f"${amount:.2f}"
    elif currency_code == "EUR":
        return f"€{amount:.2f}"
    return f"{amount:.2f} {currency_code}"
```

**JavaScript:**
```javascript
// UNIT TEST
function add(a, b) {
  return a + b;
}

// UNIT TEST
function formatDate(date) {
  return date.toISOString().split('T')[0];
}

// UNIT TEST
function calculateTax(amount, taxRate) {
  return amount * taxRate;
}
```

### 2. Data Transformations → Unit Tests

**Characteristics:**
- Input/output mapping
- Data parsing, serialization, deserialization
- Format conversions
- Schema validation

**Examples:**

**Python:**
```python
# UNIT TEST
def parse_csv_row(row):
    return {
        'id': int(row[0]),
        'name': row[1],
        'email': row[2]
    }

# UNIT TEST
def serialize_user(user):
    return {
        'id': user.id,
        'username': user.username,
        'created_at': user.created_at.isoformat()
    }
```

**Go:**
```go
// UNIT TEST
func ParseConfig(raw []byte) (*Config, error) {
    var cfg Config
    if err := json.Unmarshal(raw, &cfg); err != nil {
        return nil, err
    }
    return &cfg, nil
}

// UNIT TEST
func FormatResponse(data interface{}) ([]byte, error) {
    return json.Marshal(map[string]interface{}{
        "data": data,
        "status": "success",
    })
}
```

### 3. Database Operations → Integration Tests

**Characteristics:**
- SQL queries (SELECT, INSERT, UPDATE, DELETE)
- ORM operations
- Transaction management
- Schema migrations

**Examples:**

**Python:**
```python
# INTEGRATION TEST
def create_user(db_session, username, email):
    user = User(username=username, email=email)
    db_session.add(user)
    db_session.commit()
    return user

# INTEGRATION TEST
def get_user_orders(db_session, user_id):
    return db_session.query(Order)\
        .filter(Order.user_id == user_id)\
        .order_by(Order.created_at.desc())\
        .all()
```

**Java:**
```java
// INTEGRATION TEST
public User createUser(String username, String email) {
    User user = new User(username, email);
    entityManager.persist(user);
    return user;
}

// INTEGRATION TEST
@Transactional
public void deleteUser(Long userId) {
    User user = entityManager.find(User.class, userId);
    entityManager.remove(user);
}
```

### 4. External API Calls → Integration Tests

**Characteristics:**
- HTTP requests to external services
- Third-party API integrations
- Service-to-service communication
- REST/GraphQL client calls

**Examples:**

**JavaScript:**
```javascript
// INTEGRATION TEST (with stub/mock)
async function fetchUserProfile(userId) {
  const response = await fetch(`https://api.example.com/users/${userId}`);
  return await response.json();
}

// INTEGRATION TEST (with stub/mock)
async function createOrder(orderData) {
  const response = await axios.post(
    'https://api.example.com/orders',
    orderData
  );
  return response.data;
}
```

**Go:**
```go
// INTEGRATION TEST (with httptest)
func FetchWeather(city string) (*Weather, error) {
    resp, err := http.Get(fmt.Sprintf("https://api.weather.com/v1/%s", city))
    if err != nil {
        return nil, err
    }
    defer resp.Body.Close()

    var weather Weather
    if err := json.NewDecoder(resp.Body).Decode(&weather); err != nil {
        return nil, err
    }
    return &weather, nil
}
```

### 5. UI Interactions → Functional Tests

**Characteristics:**
- Browser automation (clicks, form fills, navigation)
- Screen interactions (mobile apps)
- User workflow simulation
- Multi-page flows

**Examples:**

**Playwright:**
```javascript
// FUNCTIONAL TEST
test('user can complete checkout', async ({ page }) => {
  await page.goto('/cart');
  await page.click('button:has-text("Checkout")');
  await page.fill('#email', 'test@example.com');
  await page.fill('#card-number', '4242424242424242');
  await page.click('button:has-text("Place Order")');
  await expect(page.locator('.success-message')).toBeVisible();
});
```

**Cypress:**
```javascript
// FUNCTIONAL TEST
it('user can login and view dashboard', () => {
  cy.visit('/login');
  cy.get('#username').type('testuser');
  cy.get('#password').type('password123');
  cy.get('button[type=submit]').click();
  cy.url().should('include', '/dashboard');
  cy.contains('Welcome, testuser');
});
```

### 6. Configuration Validation → Unit Tests

**Characteristics:**
- Config file parsing
- Environment variable handling
- Default value assignment
- Schema validation

**Examples:**

**Python:**
```python
# UNIT TEST
def load_config(config_dict):
    return {
        'host': config_dict.get('host', 'localhost'),
        'port': int(config_dict.get('port', 8080)),
        'debug': config_dict.get('debug', False)
    }

# UNIT TEST
def validate_config(config):
    if config['port'] < 1 or config['port'] > 65535:
        raise ValueError("Port must be between 1 and 65535")
    return True
```

### 7. Authentication Flows → Integration Tests

**Characteristics:**
- Token exchange
- Session management
- OAuth flows
- Password hashing/verification

**Examples:**

**Python:**
```python
# INTEGRATION TEST
def authenticate_user(username, password):
    user = db.get_user(username)
    if user and check_password(password, user.password_hash):
        token = create_jwt_token(user.id)
        return token
    return None

# INTEGRATION TEST
def refresh_token(old_token):
    user_id = verify_jwt_token(old_token)
    if user_id:
        return create_jwt_token(user_id)
    return None
```

**Note:** Password hashing itself is a unit test, but full auth flow with DB is integration test.

### 8. Message Queue Operations → Integration Tests

**Characteristics:**
- Publishing messages
- Consuming from queues
- Message serialization/deserialization
- Retry logic with queue

**Examples:**

**Python:**
```python
# INTEGRATION TEST (with test queue)
def publish_order_created(order_id, customer_id):
    message = {
        'event': 'order_created',
        'order_id': order_id,
        'customer_id': customer_id,
        'timestamp': datetime.now().isoformat()
    }
    queue.publish('orders', json.dumps(message))
```

**Go:**
```go
// INTEGRATION TEST (with test broker)
func PublishEvent(topic string, event Event) error {
    data, err := json.Marshal(event)
    if err != nil {
        return err
    }
    return kafkaProducer.Publish(topic, data)
}
```

## Mixed Scenarios (Need Both Levels)

### Scenario 1: Complex Logic Before External Call

**Pattern:** Business logic validation → External API call

```python
def create_order(customer_id, items, payment_method):
    # UNIT TEST THIS PART
    if not items:
        raise ValueError("Order must have at least one item")

    total = sum(item['price'] * item['quantity'] for item in items)
    if total < 0:
        raise ValueError("Order total cannot be negative")

    discount = calculate_discount(customer_id, total)
    final_total = total - discount

    # INTEGRATION TEST THIS PART (with mock)
    payment_response = payment_gateway.charge(
        payment_method,
        final_total
    )

    if not payment_response.success:
        raise PaymentError("Payment failed")

    # INTEGRATION TEST THIS PART
    order = Order(
        customer_id=customer_id,
        items=items,
        total=final_total
    )
    db.session.add(order)
    db.session.commit()

    return order
```

**Test Strategy:**
- **Unit tests:** Test validation logic, discount calculation with mocked DB/API
- **Integration tests:** Test payment gateway interaction, database persistence

### Scenario 2: Data Transformation After External Call

**Pattern:** External API call → Parse/transform response

```javascript
async function getUserWithStats(userId) {
    // INTEGRATION TEST THIS (with stub)
    const user = await api.fetchUser(userId);

    // UNIT TEST THIS (mock the API response)
    const stats = {
        fullName: `${user.firstName} ${user.lastName}`,
        accountAge: calculateAge(user.createdAt),
        isActive: user.lastLogin > Date.now() - 30 * 24 * 60 * 60 * 1000
    };

    return { ...user, stats };
}
```

**Test Strategy:**
- **Unit tests:** Test transformation logic with mocked API response
- **Integration tests:** Test actual API call and response handling

## Push-Down Candidates by Pattern

### Anti-Pattern: Functional Test for Pure Logic

**Bad:**
```javascript
// tests/e2e/test_calculator.spec.js
test('addition works', async ({ page }) => {
  await page.goto('/calculator');
  await page.fill('#num1', '2');
  await page.fill('#num2', '3');
  await page.click('#add');
  await expect(page.locator('#result')).toHaveText('5');
});
```

**Good:**
```javascript
// tests/unit/calculator.test.js
test('addition works', () => {
  expect(add(2, 3)).toBe(5);
});

// tests/e2e/calculator.spec.js (still test UI integration)
test('calculator UI updates result', async ({ page }) => {
  await page.goto('/calculator');
  await page.fill('#num1', '2');
  await page.fill('#num2', '3');
  await page.click('#add');
  await expect(page.locator('#result')).toBeVisible();
});
```

### Anti-Pattern: Functional Test for Data Validation

**Bad:**
```python
# tests/functional/test_user_registration.py
def test_email_format_validation():
    response = client.post('/register', json={
        'email': 'invalid-email',
        'password': 'pass123'
    })
    assert response.status_code == 400
    assert 'invalid email' in response.json()['error'].lower()
```

**Good:**
```python
# tests/unit/test_validators.py
def test_email_format_validation():
    assert validate_email('test@example.com') == True
    assert validate_email('invalid-email') == False

# tests/functional/test_user_registration.py (still test full flow)
def test_registration_rejects_invalid_email():
    response = client.post('/register', json={
        'email': 'invalid-email',
        'password': 'pass123'
    })
    assert response.status_code == 400
```

## Complexity Heuristics

### When Code is "Too Complex" for Unit Test Alone

Use **both** unit and integration tests if code has:

1. **Multiple external dependencies:**
   - Calls 3+ external services
   - Coordinates between DB and API
   - Manages transactions across systems

2. **State management:**
   - Complex state transitions
   - Asynchronous state updates
   - Distributed state (cache + DB)

3. **Error handling for external failures:**
   - Retry logic with backoff
   - Circuit breaker patterns
   - Fallback to secondary service

4. **Business-critical paths:**
   - Payment processing
   - Authentication/authorization
   - Data consistency requirements

### When Unit Test is Sufficient

Code with:
- No external calls
- No side effects
- Deterministic output
- Simple branching logic
- Pure data transformations

## Detection Patterns for Pyramid-Check

### Grep Patterns for Push-Down Candidates

**Functional tests testing pure functions:**
```bash
# Tests with no external calls
grep -l "def test_" tests/functional/*.py | while read f; do
  if ! grep -qE "requests\.|client\.|selenium\.|playwright\.|cy\." "$f"; then
    echo "Push-down candidate: $f"
  fi
done
```

**Integration tests testing pure logic:**
```bash
# Tests mocking everything (should be unit tests)
grep -l "def test_" tests/integration/*.py | while read f; do
  mock_count=$(grep -c "@mock\|@patch" "$f")
  test_count=$(grep -c "def test_" "$f")
  if [ "$mock_count" -eq "$test_count" ]; then
    echo "Possible push-down: $f (all mocks, no real integration)"
  fi
done
```

### Source Code Patterns

**Pure function indicators (unit test candidate):**
```regex
^def \w+\([^)]*\):\s*$
    """.*"""
    return \w+\([^)]*\)  # Single return, no side effects
```

**Integration test needed:**
```regex
(db\.|session\.|execute|query|fetch)  # Database
(requests\.|http\.|fetch|axios)        # HTTP
(publish|consume|enqueue)              # Message queue
```

## Summary Decision Matrix

| Code Type | Unit Test | Integration Test | Functional Test |
|-----------|-----------|------------------|-----------------|
| Pure function | ✅ Primary | ❌ No | ❌ No |
| Data transformation | ✅ Primary | ❌ No | ❌ No |
| Config validation | ✅ Primary | ❌ No | ❌ No |
| Database query | ❌ No | ✅ Primary | ❌ No |
| External API call | ❌ No | ✅ Primary (stub) | ❌ No |
| Message queue | ❌ No | ✅ Primary | ❌ No |
| Auth flow | ❌ No | ✅ Primary | ❌ No |
| UI interaction | ❌ No | ❌ No | ✅ Primary |
| Multi-page flow | ❌ No | ❌ No | ✅ Primary |
| Complex + external | ✅ Logic | ✅ Integration | ❌ No |
| End-to-end workflow | ❌ No | ❌ No | ✅ Primary |
