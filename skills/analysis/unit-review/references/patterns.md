# Unit Test Patterns Reference

This document provides language-specific unit test patterns and detection rules for unit-review analysis. Use these patterns when analyzing test quality, mocking, isolation, and parameterization.

## Python Unit Test Patterns

### Test Framework Detection

**pytest:**
```python
import pytest

@pytest.fixture
def sample_data():
    return {"key": "value"}

def test_function(sample_data):
    assert result == expected

@pytest.mark.parametrize("input,expected", [
    (1, 2),
    (2, 4),
    (3, 6)
])
def test_multiply_by_two(input, expected):
    assert multiply_by_two(input) == expected
```

**unittest:**
```python
import unittest

class TestCalculator(unittest.TestCase):
    def setUp(self):
        self.calc = Calculator()

    def test_add(self):
        self.assertEqual(self.calc.add(2, 3), 5)

    def tearDown(self):
        pass
```

### Mocking Patterns

**unittest.mock.patch:**
```python
from unittest.mock import patch, MagicMock

@patch('module.external_api_call')
def test_with_mock(mock_api):
    mock_api.return_value = {"status": "success"}
    result = function_that_calls_api()
    assert result == expected
    mock_api.assert_called_once()
```

**pytest monkeypatch:**
```python
def test_with_monkeypatch(monkeypatch):
    def mock_get_user(username):
        return User(username="test")

    monkeypatch.setattr('auth.db.get_user', mock_get_user)
    result = login("test", "pass")
    assert result is not None
```

**pytest-mock (pytest plugin):**
```python
def test_with_mocker(mocker):
    mock_requests = mocker.patch('requests.get')
    mock_requests.return_value.json.return_value = {"data": "value"}

    result = fetch_data()
    assert result["data"] == "value"
```

### Assertion Patterns

```python
# Equality
assert actual == expected
assert result is None
assert result is not None

# Exceptions
with pytest.raises(ValueError):
    invalid_function()

with pytest.raises(ValueError, match="Username required"):
    login("", "")

# Collections
assert len(results) == 3
assert "item" in collection
assert all(x > 0 for x in numbers)

# Approximate equality (floats)
assert result == pytest.approx(3.14159, abs=0.001)
```

### Parameterization

```python
@pytest.mark.parametrize("username,password,expected", [
    ("valid", "pass123", True),
    ("", "pass123", False),
    ("valid", "", False),
    ("invalid", "wrong", False),
])
def test_login_variants(username, password, expected):
    result = login(username, password)
    assert (result is not None) == expected
```

### Isolation Violations to Detect

**Bad (non-isolated):**
```python
def test_writes_to_file():
    write_report("/tmp/report.txt")  # No cleanup
    assert os.path.exists("/tmp/report.txt")

def test_real_database():
    db = Database("postgresql://localhost/testdb")  # Real DB
    user = db.create_user("test")
    assert user.id > 0

def test_real_http():
    response = requests.get("https://api.example.com/data")  # Real HTTP
    assert response.status_code == 200
```

**Good (isolated):**
```python
def test_writes_to_file(tmp_path):
    file_path = tmp_path / "report.txt"
    write_report(file_path)
    assert file_path.exists()
    # tmp_path auto-cleaned by pytest

@patch('database.Database')
def test_with_mock_db(mock_db):
    mock_db.create_user.return_value = User(id=1)
    user = service.register_user("test")
    assert user.id == 1

@patch('requests.get')
def test_with_mock_http(mock_get):
    mock_get.return_value.status_code = 200
    result = fetch_data()
    assert result is not None
```

## JavaScript/TypeScript Unit Test Patterns

### Test Framework Detection

**Jest:**
```javascript
describe('Calculator', () => {
  beforeEach(() => {
    // Setup
  });

  afterEach(() => {
    // Teardown
  });

  it('should add two numbers', () => {
    expect(add(2, 3)).toBe(5);
  });

  test('multiplication works', () => {
    expect(multiply(2, 3)).toBe(6);
  });
});
```

**Mocha with Chai:**
```javascript
const { expect } = require('chai');

describe('Calculator', function() {
  it('should add two numbers', function() {
    expect(add(2, 3)).to.equal(5);
  });
});
```

### Mocking Patterns

**jest.mock:**
```javascript
jest.mock('../api/client');
import { fetchUser } from '../api/client';

test('mocked API call', async () => {
  fetchUser.mockResolvedValue({ id: 1, name: 'Test' });

  const result = await getUserProfile(1);
  expect(result.name).toBe('Test');
  expect(fetchUser).toHaveBeenCalledWith(1);
});
```

**jest.spyOn:**
```javascript
test('spy on method', () => {
  const spy = jest.spyOn(database, 'query');
  spy.mockReturnValue([{ id: 1 }]);

  const results = service.findUsers();
  expect(results).toHaveLength(1);
  expect(spy).toHaveBeenCalledWith('SELECT * FROM users');

  spy.mockRestore();
});
```

**Manual mocks:**
```javascript
// __mocks__/api-client.js
export const fetchData = jest.fn(() => Promise.resolve({ data: 'mocked' }));

// test file
jest.mock('./api-client');
import { fetchData } from './api-client';

test('uses manual mock', async () => {
  const result = await fetchData();
  expect(result.data).toBe('mocked');
});
```

### Assertion Patterns

```javascript
// Equality
expect(value).toBe(expected);          // Strict equality (===)
expect(value).toEqual(expected);        // Deep equality
expect(value).not.toBe(unexpected);

// Truthiness
expect(value).toBeTruthy();
expect(value).toBeFalsy();
expect(value).toBeNull();
expect(value).toBeUndefined();

// Numbers
expect(value).toBeGreaterThan(10);
expect(value).toBeLessThanOrEqual(100);
expect(value).toBeCloseTo(3.14159, 2); // Floating point

// Collections
expect(array).toContain(item);
expect(array).toHaveLength(3);
expect(object).toHaveProperty('key', 'value');

// Exceptions
expect(() => throwError()).toThrow();
expect(() => throwError()).toThrow(TypeError);
expect(() => throwError()).toThrow('Error message');

// Async
await expect(promise).resolves.toBe(value);
await expect(promise).rejects.toThrow();
```

### Parameterization

**Jest test.each:**
```javascript
test.each([
  [1, 2, 3],
  [2, 3, 5],
  [3, 5, 8],
])('add(%i, %i) equals %i', (a, b, expected) => {
  expect(add(a, b)).toBe(expected);
});

// Object syntax
test.each([
  { username: 'valid', password: 'pass123', expected: true },
  { username: '', password: 'pass123', expected: false },
  { username: 'valid', password: '', expected: false },
])('login($username, $password) returns $expected', ({ username, password, expected }) => {
  expect(login(username, password)).toBe(expected);
});
```

### Isolation Violations to Detect

**Bad (non-isolated):**
```javascript
test('writes to filesystem', () => {
  fs.writeFileSync('/tmp/test.txt', 'data');  // Real filesystem
  expect(fs.existsSync('/tmp/test.txt')).toBe(true);
});

test('real HTTP request', async () => {
  const response = await fetch('https://api.example.com/data');  // Real network
  expect(response.status).toBe(200);
});

test('real database', async () => {
  const db = new Database('mongodb://localhost/test');  // Real DB
  await db.users.insert({ name: 'test' });
});
```

**Good (isolated):**
```javascript
jest.mock('fs');
test('mocked filesystem', () => {
  const fs = require('fs');
  fs.writeFileSync.mockImplementation(() => {});
  fs.existsSync.mockReturnValue(true);

  writeConfig('/tmp/config.json');
  expect(fs.writeFileSync).toHaveBeenCalled();
});

jest.mock('node-fetch');
test('mocked HTTP', async () => {
  fetch.mockResolvedValue({
    status: 200,
    json: async () => ({ data: 'value' })
  });

  const result = await fetchData();
  expect(result.data).toBe('value');
});

jest.mock('../database');
test('mocked database', async () => {
  database.users.insert.mockResolvedValue({ id: 1 });
  const user = await createUser('test');
  expect(user.id).toBe(1);
});
```

## Go Unit Test Patterns

### Test Framework Detection

**Standard testing package:**
```go
import "testing"

func TestAdd(t *testing.T) {
    result := Add(2, 3)
    if result != 5 {
        t.Errorf("Add(2, 3) = %d; want 5", result)
    }
}

func TestAddNegative(t *testing.T) {
    result := Add(-2, -3)
    if result != -5 {
        t.Errorf("Add(-2, -3) = %d; want -5", result)
    }
}
```

**Testify assertions:**
```go
import (
    "testing"
    "github.com/stretchr/testify/assert"
)

func TestCalculator(t *testing.T) {
    assert.Equal(t, 5, Add(2, 3))
    assert.NotNil(t, result)
    assert.NoError(t, err)
}
```

### Mocking Patterns

**Interfaces and test doubles:**
```go
// Production code uses interface
type UserRepository interface {
    GetUser(id int) (*User, error)
}

// Test provides mock implementation
type MockUserRepository struct {
    users map[int]*User
}

func (m *MockUserRepository) GetUser(id int) (*User, error) {
    if user, ok := m.users[id]; ok {
        return user, nil
    }
    return nil, errors.New("not found")
}

func TestGetUserProfile(t *testing.T) {
    mockRepo := &MockUserRepository{
        users: map[int]*User{
            1: {ID: 1, Name: "Test"},
        },
    }

    profile := GetUserProfile(mockRepo, 1)
    assert.Equal(t, "Test", profile.Name)
}
```

**gomock (generated mocks):**
```go
import (
    "testing"
    "github.com/golang/mock/gomock"
)

func TestWithGomock(t *testing.T) {
    ctrl := gomock.NewController(t)
    defer ctrl.Finish()

    mockRepo := NewMockUserRepository(ctrl)
    mockRepo.EXPECT().GetUser(1).Return(&User{ID: 1}, nil)

    result := GetUserProfile(mockRepo, 1)
    assert.NotNil(t, result)
}
```

### Table-Driven Tests (Parameterization)

```go
func TestAdd(t *testing.T) {
    tests := []struct {
        name     string
        a        int
        b        int
        expected int
    }{
        {"positive numbers", 2, 3, 5},
        {"negative numbers", -2, -3, -5},
        {"with zero", 0, 5, 5},
        {"mixed signs", 5, -3, 2},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            result := Add(tt.a, tt.b)
            if result != tt.expected {
                t.Errorf("Add(%d, %d) = %d; want %d",
                    tt.a, tt.b, result, tt.expected)
            }
        })
    }
}
```

### Isolation Violations to Detect

**Bad (non-isolated):**
```go
func TestWriteFile(t *testing.T) {
    WriteConfig("/tmp/config.json", data)  // Real filesystem
    _, err := os.Stat("/tmp/config.json")
    assert.NoError(t, err)
}

func TestDatabaseInsert(t *testing.T) {
    db := sql.Open("postgres", "postgresql://localhost/test")  // Real DB
    _, err := db.Exec("INSERT INTO users VALUES ($1)", "test")
    assert.NoError(t, err)
}
```

**Good (isolated):**
```go
func TestWriteFile(t *testing.T) {
    tmpDir := t.TempDir()  // Auto-cleaned temporary directory
    configPath := filepath.Join(tmpDir, "config.json")

    WriteConfig(configPath, data)
    _, err := os.Stat(configPath)
    assert.NoError(t, err)
}

func TestDatabaseInsert(t *testing.T) {
    mockDB := &MockDatabase{}
    mockDB.ExecFunc = func(query string, args ...interface{}) error {
        return nil
    }

    err := InsertUser(mockDB, "test")
    assert.NoError(t, err)
}
```

## Java Unit Test Patterns

### Test Framework Detection

**JUnit 5:**
```java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.BeforeEach;
import static org.junit.jupiter.api.Assertions.*;

class CalculatorTest {
    private Calculator calc;

    @BeforeEach
    void setUp() {
        calc = new Calculator();
    }

    @Test
    void testAdd() {
        assertEquals(5, calc.add(2, 3));
    }

    @Test
    void testAddNegative() {
        assertEquals(-5, calc.add(-2, -3));
    }
}
```

**JUnit 4:**
```java
import org.junit.Before;
import org.junit.Test;
import static org.junit.Assert.*;

public class CalculatorTest {
    @Test
    public void testAdd() {
        assertEquals(5, Calculator.add(2, 3));
    }
}
```

### Mocking Patterns

**Mockito:**
```java
import org.mockito.Mock;
import org.mockito.MockitoAnnotations;
import static org.mockito.Mockito.*;

class UserServiceTest {
    @Mock
    private UserRepository userRepository;

    private UserService userService;

    @BeforeEach
    void setUp() {
        MockitoAnnotations.openMocks(this);
        userService = new UserService(userRepository);
    }

    @Test
    void testGetUser() {
        User mockUser = new User(1, "Test");
        when(userRepository.findById(1)).thenReturn(Optional.of(mockUser));

        User result = userService.getUser(1);

        assertEquals("Test", result.getName());
        verify(userRepository).findById(1);
    }
}
```

**Mockito spy:**
```java
@Test
void testWithSpy() {
    List<String> list = new ArrayList<>();
    List<String> spyList = spy(list);

    spyList.add("item");
    verify(spyList).add("item");
    assertEquals(1, spyList.size());
}
```

### Parameterization

**JUnit 5 @ParameterizedTest:**
```java
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;
import org.junit.jupiter.params.provider.ValueSource;

@ParameterizedTest
@CsvSource({
    "2, 3, 5",
    "-2, -3, -5",
    "0, 0, 0",
    "5, -3, 2"
})
void testAdd(int a, int b, int expected) {
    assertEquals(expected, Calculator.add(a, b));
}

@ParameterizedTest
@ValueSource(strings = {"", "   ", "\t", "\n"})
void testEmptyOrWhitespace(String input) {
    assertTrue(StringUtils.isBlank(input));
}
```

### Isolation Violations to Detect

**Bad (non-isolated):**
```java
@Test
void testFileWrite() throws IOException {
    FileWriter writer = new FileWriter("/tmp/test.txt");  // Real filesystem
    writer.write("data");
    writer.close();
    assertTrue(new File("/tmp/test.txt").exists());
}

@Test
void testDatabaseQuery() {
    Connection conn = DriverManager.getConnection("jdbc:postgresql://localhost/test");
    // Real database operations
}
```

**Good (isolated):**
```java
@Test
void testFileWrite(@TempDir Path tempDir) throws IOException {
    Path testFile = tempDir.resolve("test.txt");
    FileWriter writer = new FileWriter(testFile.toFile());
    writer.write("data");
    writer.close();
    assertTrue(Files.exists(testFile));
}

@Test
void testDatabaseQuery() {
    Connection mockConn = mock(Connection.class);
    PreparedStatement mockStmt = mock(PreparedStatement.class);
    when(mockConn.prepareStatement(anyString())).thenReturn(mockStmt);

    service.queryUsers(mockConn);
    verify(mockStmt).executeQuery();
}
```

## Ruby Unit Test Patterns

### Test Framework Detection

**RSpec:**
```ruby
require 'rspec'

RSpec.describe Calculator do
  let(:calc) { Calculator.new }

  describe '#add' do
    it 'adds two positive numbers' do
      expect(calc.add(2, 3)).to eq(5)
    end

    it 'adds two negative numbers' do
      expect(calc.add(-2, -3)).to eq(-5)
    end

    context 'with zero' do
      it 'returns the other number' do
        expect(calc.add(0, 5)).to eq(5)
      end
    end
  end
end
```

**Minitest:**
```ruby
require 'minitest/autorun'

class CalculatorTest < Minitest::Test
  def setup
    @calc = Calculator.new
  end

  def test_add
    assert_equal 5, @calc.add(2, 3)
  end

  def test_add_negative
    assert_equal(-5, @calc.add(-2, -3))
  end
end
```

### Mocking Patterns

**RSpec mocks:**
```ruby
describe UserService do
  let(:user_repo) { instance_double(UserRepository) }
  let(:service) { UserService.new(user_repo) }

  it 'fetches user by id' do
    user = User.new(id: 1, name: 'Test')
    allow(user_repo).to receive(:find).with(1).and_return(user)

    result = service.get_user(1)

    expect(result.name).to eq('Test')
    expect(user_repo).to have_received(:find).with(1)
  end
end
```

**Stub method:**
```ruby
it 'stubs external API call' do
  allow(HTTPClient).to receive(:get).and_return({ status: 'success' })

  result = fetch_data
  expect(result[:status]).to eq('success')
end
```

### Parameterization

**RSpec shared examples:**
```ruby
RSpec.shared_examples 'addition' do |a, b, expected|
  it "adds #{a} and #{b} to get #{expected}" do
    expect(Calculator.add(a, b)).to eq(expected)
  end
end

describe Calculator do
  include_examples 'addition', 2, 3, 5
  include_examples 'addition', -2, -3, -5
  include_examples 'addition', 0, 0, 0
end
```

**RSpec each loop (simpler):**
```ruby
describe Calculator do
  [
    [2, 3, 5],
    [-2, -3, -5],
    [0, 0, 0],
    [5, -3, 2]
  ].each do |a, b, expected|
    it "adds #{a} and #{b} to get #{expected}" do
      expect(Calculator.add(a, b)).to eq(expected)
    end
  end
end
```

### Isolation Violations to Detect

**Bad (non-isolated):**
```ruby
it 'writes to filesystem' do
  File.write('/tmp/test.txt', 'data')  # Real filesystem
  expect(File.exist?('/tmp/test.txt')).to be true
end

it 'makes HTTP request' do
  response = Net::HTTP.get_response(URI('https://api.example.com'))  # Real network
  expect(response.code).to eq('200')
end
```

**Good (isolated):**
```ruby
it 'writes to filesystem' do
  allow(File).to receive(:write).with('/tmp/test.txt', 'data')
  allow(File).to receive(:exist?).with('/tmp/test.txt').and_return(true)

  write_config('/tmp/test.txt', 'data')
  expect(File).to have_received(:write)
end

it 'makes HTTP request' do
  stub_request(:get, 'https://api.example.com')
    .to_return(status: 200, body: '{"data":"value"}')

  result = fetch_data
  expect(result['data']).to eq('value')
end
```

## Common Detection Rules

### Isolation Violations

Patterns indicating non-isolated tests:

**Filesystem access (should be mocked or use temp directories):**
```regex
open\([^)]*[,\s]['"]w['"]
File\.write
fs\.writeFileSync
writeFile\(
os\.Create
FileWriter\(
```

**Database access (should be mocked):**
```regex
sql\.Open
Database\(
\.connect\(
mongoose\.connect
\.query\(
\.exec\(.*INSERT|UPDATE|DELETE
DriverManager\.getConnection
```

**Network requests (should be mocked):**
```regex
requests\.(get|post|put|delete)
fetch\(
axios\.(get|post)
http\.(Get|Post)
Net::HTTP
RestClient
```

**Global state (should be avoided):**
```regex
global\s+\w+
beforeAll\(
before_all\s+do
@classmethod.*setUp
process\.env\.\w+\s*=
```

### Missing Boundary Tests

Patterns indicating boundary tests might be missing:

**Look for these in test files:**
```regex
# Empty/null tests
empty|null|none|nil|undefined|\[\]|''|""

# Zero tests
\b0\b|zero

# Negative tests
-1|negative|minus

# Maximum tests
max|MAX|maximum|large|huge|\d{6,}

# Minimum tests
min|MIN|minimum|small|tiny
```

**If source has these but tests don't:**
```regex
# Source checking for empty
if.*empty|if.*null|if.*None|if.*undefined

# Source checking bounds
if.*<|if.*>|if.*<=|if.*>=

# Source checking length
\.length|\.size|len\(
```

### Un-mocked External Calls

In test files, these patterns indicate external calls that should be mocked:

```regex
# HTTP libraries (not mocked)
(?<!mock)requests\.|(?<!mock)fetch\(|(?<!mock)axios

# Database (not mocked)
(?<!mock)\.query\(|(?<!mock)sql\.|(?<!mock)Database\(

# File I/O (not mocked, not using temp)
(?<!mock)open\(.*['"]w|(?<!tmp)\.write\(|(?<!mock)fs\.

# Time (not mocked)
(?<!mock)datetime\.now|(?<!mock)Date\.now|(?<!mock)time\.Now
```

### Parameterization Opportunities

Patterns indicating similar tests that could be parameterized:

**Test name patterns:**
```regex
test_\w+_case\d+
test_\w+_(positive|negative|zero|empty|null)
test_\w+_with_\w+
it\('.*case \d+'
```

**Repetitive structure (same test body, different values):**
- Multiple test functions with same assertion patterns
- Only literals changing between tests
- Copy-pasted test structure

**Count similar tests:**
```bash
# Find test functions
grep -E "^(def test_|func Test|it\(|test\()" test_file

# Look for naming patterns suggesting parameterization
grep -E "test_\w+_(case|variant|with|positive|negative)" test_file
```

## Usage Guidelines

### Pattern Matching Strategy

1. **Use language detection first**: Identify language from file extension
2. **Search for framework indicators**: Import statements, decorators, naming conventions
3. **Apply language-specific patterns**: Use appropriate regex for that language/framework
4. **Combine multiple signals**: Don't rely on single pattern match, validate with multiple checks

### False Positive Mitigation

- Check context around matches (not in comments, not in strings)
- Verify imports exist for mocking frameworks before flagging missing mocks
- Consider test scope (unit vs integration) - integration tests may intentionally not mock
- Check for custom mocking implementations before flagging

### Framework Version Differences

- JUnit 4 vs 5 have different annotations (@Test vs @Test)
- RSpec 2 vs 3 have different syntax (should vs expect)
- Jest vs Mocha have different assertion styles
- Check import statements to determine version where possible

### Custom Test Utilities

Teams often create custom test utilities:
- Custom assertion helpers
- Custom mock factories
- Test data builders
- Fixture loaders

Recognize these patterns and don't flag as missing standard patterns if custom utilities are consistently used.
