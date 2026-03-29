# Integration Test Patterns

This document catalogs language-specific patterns for detecting integration points and their corresponding test patterns.

## Python Integration Patterns

### Database Testing

**SQLAlchemy:**
```python
# Integration point detection
session.add(obj)
session.commit()
session.query(Model).filter_by(...)
session.rollback()

# Test patterns (pytest)
@pytest.fixture
def db_session():
    session = Session()
    yield session
    session.rollback()
    session.close()

def test_with_rollback(db_session):
    user = User(name="test")
    db_session.add(user)
    db_session.commit()
    assert db_session.query(User).count() == 1
```

**Django ORM:**
```python
# Integration point detection
Model.objects.create(...)
Model.objects.filter(...).update(...)
obj.save()
obj.delete()

# Test patterns
from django.test import TransactionTestCase

class IntegrationTest(TransactionTestCase):
    def tearDown(self):
        User.objects.all().delete()
```

**Alembic Migrations:**
```python
# Migration detection
alembic upgrade head
alembic downgrade -1

# Test pattern
def test_migration_up_and_down():
    alembic_upgrade("head")
    # Verify schema
    alembic_downgrade("base")
    # Verify rollback
```

### External API Testing

**Requests library:**
```python
# Integration point detection
requests.get(url)
requests.post(url, json=data)
response.json()

# Test patterns (responses library)
import responses

@responses.activate
def test_api_call():
    responses.add(responses.POST, 'https://api.example.com/endpoint',
                  json={'status': 'success'}, status=200)
    result = call_external_api()
    assert result['status'] == 'success'
```

**httpx:**
```python
# Integration point detection
async with httpx.AsyncClient() as client:
    response = await client.get(url)

# Test pattern (pytest-httpx)
def test_async_api(httpx_mock):
    httpx_mock.add_response(json={'data': 'test'})
    result = await fetch_data()
    assert result['data'] == 'test'
```

**VCR.py for contract testing:**
```python
# Test pattern (records real API responses)
import vcr

@vcr.use_cassette('fixtures/api_response.yaml')
def test_with_real_api_contract():
    # First run records real API, subsequent runs replay
    result = call_external_api()
    assert result['status'] == 'success'
```

### Message Queue Testing

**Celery:**
```python
# Integration point detection
@celery.task
def process_order(order_id):
    ...

task.apply_async(args=[order_id])

# Test pattern
from celery.contrib.testing.worker import start_worker

@pytest.fixture(scope='session')
def celery_worker(celery_app):
    worker = start_worker(celery_app)
    yield worker
    worker.terminate()

def test_task_execution(celery_worker):
    result = process_order.apply_async(args=[123])
    assert result.get(timeout=5) == 'completed'
```

**Redis Pub/Sub:**
```python
# Integration point detection
redis_client.publish(channel, message)
pubsub.subscribe(channel)

# Test pattern (fakeredis)
import fakeredis

@pytest.fixture
def redis_client():
    return fakeredis.FakeRedis()
```

## JavaScript/TypeScript Integration Patterns

### Database Testing

**Prisma:**
```typescript
// Integration point detection
await prisma.user.create({ data: {...} })
await prisma.user.findMany({ where: {...} })
await prisma.user.update({ where: {...}, data: {...} })

// Test pattern
import { PrismaClient } from '@prisma/client'

beforeEach(async () => {
  await prisma.user.deleteMany()
})

afterAll(async () => {
  await prisma.$disconnect()
})
```

**Knex:**
```javascript
// Integration point detection
knex('users').insert({...})
knex('users').where({...}).update({...})
knex.transaction(trx => ...)

// Test pattern
describe('Database integration', () => {
  beforeEach(async () => {
    await knex.migrate.latest()
    await knex.seed.run()
  })

  afterEach(async () => {
    await knex.migrate.rollback()
  })
})
```

**Sequelize:**
```javascript
// Integration point detection
User.create({...})
User.findAll({ where: {...} })
sequelize.transaction(async (t) => {...})

// Test pattern
beforeEach(async () => {
  await sequelize.sync({ force: true })
})
```

### External API Testing

**fetch/axios:**
```typescript
// Integration point detection
const response = await fetch(url, { method: 'POST', body: JSON.stringify(data) })
const response = await axios.post(url, data)

// Test pattern (nock)
import nock from 'nock'

test('API integration', async () => {
  nock('https://api.example.com')
    .post('/endpoint')
    .reply(200, { status: 'success' })

  const result = await callExternalAPI()
  expect(result.status).toBe('success')
})
```

**MSW (Mock Service Worker):**
```typescript
// Test pattern (browser-like API mocking)
import { rest } from 'msw'
import { setupServer } from 'msw/node'

const server = setupServer(
  rest.post('https://api.example.com/endpoint', (req, res, ctx) => {
    return res(ctx.json({ status: 'success' }))
  })
)

beforeAll(() => server.listen())
afterEach(() => server.resetHandlers())
afterAll(() => server.close())
```

### HTTP Endpoint Testing

**supertest (Express):**
```typescript
// Integration point detection
app.post('/api/users', userController.create)

// Test pattern
import request from 'supertest'
import app from './app'

test('POST /api/users', async () => {
  const response = await request(app)
    .post('/api/users')
    .send({ name: 'test' })
    .expect(201)

  expect(response.body).toHaveProperty('id')
})
```

### Message Queue Testing

**Bull (Redis-based queue):**
```typescript
// Integration point detection
const queue = new Queue('orders')
await queue.add({ orderId: 123 })

queue.process(async (job) => {
  // Process job
})

// Test pattern
import Queue from 'bull'

const testQueue = new Queue('test', {
  redis: { host: 'localhost', port: 6379 }
})

afterEach(async () => {
  await testQueue.empty()
  await testQueue.close()
})

test('processes job', async () => {
  const job = await testQueue.add({ data: 'test' })
  // Wait for processing
  await job.finished()
  expect(job.returnvalue).toBe('completed')
})
```

## Go Integration Patterns

### Database Testing

**database/sql:**
```go
// Integration point detection
db.Exec("INSERT INTO users (name) VALUES (?)", name)
db.Query("SELECT * FROM users WHERE id = ?", id)
tx.Commit()
tx.Rollback()

// Test pattern (testcontainers)
import (
    "github.com/testcontainers/testcontainers-go"
    "github.com/testcontainers/testcontainers-go/wait"
)

func setupTestDB(t *testing.T) *sql.DB {
    ctx := context.Background()
    req := testcontainers.ContainerRequest{
        Image:        "postgres:14",
        ExposedPorts: []string{"5432/tcp"},
        Env: map[string]string{
            "POSTGRES_PASSWORD": "test",
            "POSTGRES_DB":       "testdb",
        },
        WaitingFor: wait.ForLog("database system is ready to accept connections"),
    }
    container, _ := testcontainers.GenericContainer(ctx, testcontainers.GenericContainerRequest{
        ContainerRequest: req,
        Started:          true,
    })
    t.Cleanup(func() { container.Terminate(ctx) })

    host, _ := container.Host(ctx)
    port, _ := container.MappedPort(ctx, "5432")
    dsn := fmt.Sprintf("postgres://postgres:test@%s:%s/testdb?sslmode=disable", host, port.Port())
    db, _ := sql.Open("postgres", dsn)
    return db
}
```

**GORM:**
```go
// Integration point detection
db.Create(&user)
db.Where("name = ?", name).First(&user)
db.Transaction(func(tx *gorm.DB) error {...})

// Test pattern
func TestWithGORM(t *testing.T) {
    db := setupTestDB(t)
    gormDB, _ := gorm.Open(postgres.New(postgres.Config{Conn: db}), &gorm.Config{})

    // Auto-migrate for tests
    gormDB.AutoMigrate(&User{})

    t.Cleanup(func() {
        gormDB.Exec("DROP TABLE users")
    })
}
```

**sqlmock (unit-style but integration-flavored):**
```go
// Test pattern for mocking DB behavior
import "github.com/DATA-DOG/go-sqlmock"

func TestWithSQLMock(t *testing.T) {
    db, mock, _ := sqlmock.New()
    defer db.Close()

    mock.ExpectBegin()
    mock.ExpectExec("INSERT INTO users").
        WithArgs("test").
        WillReturnResult(sqlmock.NewResult(1, 1))
    mock.ExpectCommit()

    // Test transaction behavior
    err := createUser(db, "test")
    assert.NoError(t, err)
    assert.NoError(t, mock.ExpectationsWereMet())
}
```

### External API Testing

**net/http:**
```go
// Integration point detection
resp, err := http.Get(url)
resp, err := http.Post(url, "application/json", body)
client.Do(req)

// Test pattern (httptest)
import "net/http/httptest"

func TestAPICall(t *testing.T) {
    server := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        w.WriteHeader(http.StatusOK)
        w.Write([]byte(`{"status":"success"}`))
    }))
    defer server.Close()

    // Test with server.URL
    result := callExternalAPI(server.URL)
    assert.Equal(t, "success", result.Status)
}
```

### HTTP Handler Testing

**HTTP handlers:**
```go
// Integration point detection
func handler(w http.ResponseWriter, r *http.Request) {
    // Handler logic
}

// Test pattern
func TestHandler(t *testing.T) {
    req := httptest.NewRequest("GET", "/api/users", nil)
    w := httptest.NewRecorder()

    handler(w, req)

    assert.Equal(t, http.StatusOK, w.Code)
    assert.Contains(t, w.Body.String(), "users")
}
```

## Java Integration Patterns

### Database Testing

**Spring Data JPA:**
```java
// Integration point detection
@Transactional
public User saveUser(User user) {
    return userRepository.save(user);
}

userRepository.findById(id)
entityManager.persist(entity)

// Test pattern
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
class UserRepositoryTest {
    @Autowired
    private UserRepository repository;

    @Test
    @Rollback
    void testSaveAndFind() {
        User user = new User("test");
        repository.save(user);
        Optional<User> found = repository.findById(user.getId());
        assertTrue(found.isPresent());
    }
}
```

**Testcontainers:**
```java
// Test pattern (real database)
@SpringBootTest
@Testcontainers
class IntegrationTest {
    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:14")
        .withDatabaseName("testdb")
        .withUsername("test")
        .withPassword("test");

    @DynamicPropertySource
    static void properties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }
}
```

**Flyway/Liquibase migrations:**
```java
// Integration point detection
@FlywayTest
public class MigrationTest {
    // Flyway automatically runs migrations before tests
}

// Test pattern
@Test
void testMigrationUpAndDown() {
    flyway.migrate(); // up
    // Verify schema
    flyway.clean();   // down
    flyway.migrate(); // up again
}
```

### External API Testing

**RestTemplate/WebClient:**
```java
// Integration point detection
ResponseEntity<String> response = restTemplate.postForEntity(url, request, String.class);
WebClient.create(url).get().retrieve().bodyToMono(String.class);

// Test pattern (WireMock)
@SpringBootTest
@AutoConfigureWireMock(port = 8080)
class ExternalAPITest {
    @Test
    void testAPICall() {
        stubFor(post(urlEqualTo("/api/endpoint"))
            .willReturn(aResponse()
                .withStatus(200)
                .withHeader("Content-Type", "application/json")
                .withBody("{\"status\":\"success\"}")));

        String result = service.callExternalAPI();
        assertEquals("success", result);
    }
}
```

**MockRestServiceServer (Spring):**
```java
// Test pattern
@Autowired
private RestTemplate restTemplate;

private MockRestServiceServer mockServer;

@BeforeEach
void setup() {
    mockServer = MockRestServiceServer.createServer(restTemplate);
}

@Test
void testAPICall() {
    mockServer.expect(requestTo("https://api.example.com/endpoint"))
        .andExpect(method(HttpMethod.POST))
        .andRespond(withSuccess("{\"status\":\"success\"}", MediaType.APPLICATION_JSON));

    String result = service.callAPI();
    assertEquals("success", result);
    mockServer.verify();
}
```

### Message Queue Testing

**Spring AMQP (RabbitMQ):**
```java
// Integration point detection
@RabbitListener(queues = "orders")
public void processOrder(Order order) {...}

rabbitTemplate.convertAndSend("orders", order);

// Test pattern
@SpringBootTest
@RabbitListenerTest
class MessageQueueTest {
    @Autowired
    private RabbitTemplate rabbitTemplate;

    @Test
    void testMessageProcessing() {
        Order order = new Order(123);
        rabbitTemplate.convertAndSend("orders", order);

        // Wait for processing
        await().atMost(5, TimeUnit.SECONDS)
               .until(() -> orderRepository.findById(123).isPresent());
    }
}
```

**Testcontainers for RabbitMQ:**
```java
@Container
static RabbitMQContainer rabbitMQ = new RabbitMQContainer("rabbitmq:3.9")
    .withExposedPorts(5672);
```

## Ruby Integration Patterns

### Database Testing

**ActiveRecord (Rails):**
```ruby
# Integration point detection
User.create(name: "test")
User.where(name: "test").first
user.update(name: "updated")

# Test pattern (RSpec)
RSpec.describe User, type: :model do
  before(:each) do
    DatabaseCleaner.strategy = :transaction
    DatabaseCleaner.start
  end

  after(:each) do
    DatabaseCleaner.clean
  end

  it "creates user" do
    user = User.create(name: "test")
    expect(User.count).to eq(1)
  end
end
```

**database_cleaner:**
```ruby
# Test pattern (ensures clean state)
RSpec.configure do |config|
  config.before(:suite) do
    DatabaseCleaner.strategy = :transaction
    DatabaseCleaner.clean_with(:truncation)
  end

  config.around(:each) do |example|
    DatabaseCleaner.cleaning do
      example.run
    end
  end
end
```

### External API Testing

**HTTP calls:**
```ruby
# Integration point detection
response = HTTParty.get("https://api.example.com/endpoint")
Net::HTTP.post_form(uri, params)

# Test pattern (webmock)
require 'webmock/rspec'

RSpec.describe ExternalAPI do
  before do
    stub_request(:post, "https://api.example.com/endpoint")
      .with(body: hash_including(key: "value"))
      .to_return(status: 200, body: '{"status":"success"}')
  end

  it "calls external API" do
    result = ExternalAPI.call
    expect(result["status"]).to eq("success")
  end
end
```

**VCR (contract testing):**
```ruby
# Test pattern (records real API responses)
require 'vcr'

VCR.configure do |config|
  config.cassette_library_dir = "spec/fixtures/vcr_cassettes"
  config.hook_into :webmock
end

RSpec.describe ExternalAPI do
  it "calls real API", vcr: { cassette_name: "external_api" } do
    result = ExternalAPI.call
    expect(result).to be_truthy
  end
end
```

## Common Anti-Patterns to Detect

### Hardcoded Test Data

**Detection patterns:**
```bash
# Hardcoded URLs
grep -E "(localhost|127\.0\.0\.1|0\.0\.0\.0):[0-9]+" test/**/*

# Hardcoded credentials
grep -E "(password.*=.*['\"]|api.*key.*=.*['\"])" test/**/*

# Hardcoded database names
grep -E "(database.*=.*test|testdb|test_database)" test/**/*
```

**Recommendation:** Use environment variables, fixtures, or test configuration files.

### Missing Teardown

**Detection patterns:**
```bash
# Python: Look for fixtures without yield or teardown
grep -L "yield\|tearDown\|@pytest.fixture.*autouse" test/**/*.py

# JavaScript: Missing afterEach/afterAll
grep -L "afterEach\|afterAll\|cleanup" test/**/*.test.js

# Go: Missing t.Cleanup or defer
grep -L "t.Cleanup\|defer.*Close\|AfterEach" *_test.go

# Java: Missing @After or @AfterEach
grep -L "@After\|@AfterEach\|@AfterAll" **/*Test.java
```

**Recommendation:** Add cleanup hooks to remove test data, close connections, stop containers.

### Untested Rollback Paths

**Detection patterns:**
```bash
# Find rollback in source but not in tests
# Source has rollback
grep -r "rollback\|ROLLBACK" src/ lib/ app/

# Tests should also have rollback verification
grep -r "rollback\|ROLLBACK" test/ spec/
```

**Recommendation:** Add test that triggers exception and verifies transaction was rolled back.

### Missing Error Handling Tests

**Detection patterns:**
```bash
# Find error handling in source
grep -E "(try|except|catch|rescue|panic|recover)" src/

# Check if tests cover error paths
grep -E "(raises|throws|panic|error|exception)" test/
```

**Recommendation:** Test error scenarios: network timeouts, invalid data, constraint violations.

### No Contract Verification

**Detection patterns:**
```bash
# External API calls in source
grep -E "http\.(get|post)|requests\.|fetch\(|axios\." src/

# Look for contract testing tools
grep -E "(pact|vcr|cassette|wiremock|nock)" test/
```

**Recommendation:** Use Pact, VCR, or save real API responses to verify contracts don't break.

## Config Profile Testing Patterns

### Environment-Specific Settings

**Detection patterns:**
```bash
# Find config profiles
find . -name "config.*" -o -name "settings.*" -o -name "*.env"

# Check for environment conditionals
grep -E "(if.*ENV|process\.env|os\.getenv|System\.getenv)" src/

# Verify tests cover different configs
grep -E "(@pytest\.mark\.parametrize.*config|test.*_dev|test.*_prod)" test/
```

**Recommendation:** Parametrize tests to run against dev, staging, prod configs.

### Feature Flags

**Detection patterns:**
```bash
# Find feature flags in source
grep -E "(feature.*flag|is.*enabled|toggle)" src/

# Check if tests cover both states
grep -E "(flag.*true|flag.*false|enabled=True|enabled=False)" test/
```

**Recommendation:** Test behavior with feature flag on and off.
