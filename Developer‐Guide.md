# Developer Guide

Welcome to the Gunayatan Gatepass System Developer Guide! This comprehensive documentation will help you understand, contribute to, and extend the system effectively.

## 🚀 Quick Start for Developers

### Prerequisites
- **PHP 7.4+** with required extensions
- **MySQL 5.7+** or MariaDB 10.3+
- **Composer** for dependency management
- **Git** for version control
- **Node.js** (optional, for frontend build tools)

### Clone and Setup
```bash
# Clone the repository
git clone https://github.com/piyushmaji524/gunayatan-gatepass.git
cd gunayatan-gatepass

# Install dependencies
composer install

# Copy configuration template
cp includes/config.php.template includes/config.php

# Set up database
mysql -u root -p < database.sql

# Configure permissions
chmod 777 uploads/
chmod 644 includes/config.php
```

## 🏗️ Architecture Overview

### MVC Pattern Implementation

The system follows a modified MVC (Model-View-Controller) architecture:

```
📁 Project Structure
├── 📁 includes/           # Core system files (Models & Controllers)
│   ├── config.php        # Database and system configuration
│   ├── header.php        # Common header template
│   ├── footer.php        # Common footer template
│   └── notification_system.php  # Notification handler
├── 📁 assets/            # Frontend assets (Views)
│   ├── 📁 css/          # Stylesheets
│   ├── 📁 js/           # JavaScript files
│   └── 📁 img/          # Images and icons
├── 📁 api/              # REST API endpoints
├── 📁 admin/            # Admin interface
├── 📁 user/             # User interface
├── 📁 security/         # Security interface
└── 📁 uploads/          # File storage
```

### Database Layer

#### Connection Management
```php
// includes/config.php
class DatabaseConnection {
    private static $instance = null;
    private $connection;
    
    private function __construct() {
        $this->connection = new mysqli(DB_HOST, DB_USER, DB_PASS, DB_NAME);
        if ($this->connection->connect_error) {
            throw new Exception("Database connection failed: " . $this->connection->connect_error);
        }
        $this->connection->set_charset("utf8mb4");
    }
    
    public static function getInstance() {
        if (self::$instance === null) {
            self::$instance = new DatabaseConnection();
        }
        return self::$instance;
    }
    
    public function getConnection() {
        return $this->connection;
    }
}
```

#### Query Builder Pattern
```php
// Example usage in models
class GatepassModel {
    private $db;
    
    public function __construct() {
        $this->db = DatabaseConnection::getInstance()->getConnection();
    }
    
    public function createGatepass($data) {
        $stmt = $this->db->prepare(
            "INSERT INTO gatepasses (user_id, from_location, to_location, material_type, purpose, departure_date) 
             VALUES (?, ?, ?, ?, ?, ?)"
        );
        
        $stmt->bind_param("isssss", 
            $data['user_id'],
            $data['from_location'],
            $data['to_location'],
            $data['material_type'],
            $data['purpose'],
            $data['departure_date']
        );
        
        return $stmt->execute();
    }
}
```

## 🔧 Development Environment Setup

### Local Development with XAMPP

1. **Install XAMPP**
   - Download from [Apache Friends](https://www.apachefriends.org/)
   - Install with Apache, MySQL, and PHP

2. **Configure Virtual Host**
```apache
# Add to xampp/apache/conf/extra/httpd-vhosts.conf
<VirtualHost *:80>
    DocumentRoot "C:/xampp/htdocs/gunayatan-gatepass"
    ServerName gatepass.local
    <Directory "C:/xampp/htdocs/gunayatan-gatepass">
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

3. **Update Hosts File**
```
# Add to C:\Windows\System32\drivers\etc\hosts (Windows)
# Add to /etc/hosts (Linux/Mac)
127.0.0.1 gatepass.local
```

### Docker Development Environment

```dockerfile
# Dockerfile
FROM php:7.4-apache

# Install required PHP extensions
RUN docker-php-ext-install mysqli pdo pdo_mysql

# Enable Apache modules
RUN a2enmod rewrite

# Copy application files
COPY . /var/www/html/

# Set permissions
RUN chown -R www-data:www-data /var/www/html/
RUN chmod -R 755 /var/www/html/
RUN chmod -R 777 /var/www/html/uploads/

EXPOSE 80
```

```yaml
# docker-compose.yml
version: '3.8'
services:
  web:
    build: .
    ports:
      - "8080:80"
    volumes:
      - .:/var/www/html
    depends_on:
      - db
    environment:
      - DB_HOST=db
      - DB_USER=gatepass_user
      - DB_PASS=secure_password
      - DB_NAME=gunayatan_gatepass

  db:
    image: mysql:5.7
    environment:
      MYSQL_ROOT_PASSWORD: root_password
      MYSQL_DATABASE: gunayatan_gatepass
      MYSQL_USER: gatepass_user
      MYSQL_PASSWORD: secure_password
    volumes:
      - ./database.sql:/docker-entrypoint-initdb.d/init.sql
      - mysql_data:/var/lib/mysql

volumes:
  mysql_data:
```

## 📚 Core Modules Deep Dive

### Authentication System

#### Session Management
```php
// includes/auth.php
class AuthenticationManager {
    
    public static function login($username, $password) {
        $db = DatabaseConnection::getInstance()->getConnection();
        
        $stmt = $db->prepare("SELECT id, username, password, role, status FROM users WHERE username = ?");
        $stmt->bind_param("s", $username);
        $stmt->execute();
        $result = $stmt->get_result();
        
        if ($user = $result->fetch_assoc()) {
            if (password_verify($password, $user['password'])) {
                if ($user['status'] === 'active') {
                    self::createSession($user);
                    self::logSecurityEvent('login_success', $user['id']);
                    return true;
                } else {
                    throw new Exception('Account is not active');
                }
            } else {
                self::handleFailedLogin($username);
                throw new Exception('Invalid credentials');
            }
        } else {
            throw new Exception('User not found');
        }
    }
    
    private static function createSession($user) {
        session_start();
        session_regenerate_id(true);
        
        $_SESSION['user_id'] = $user['id'];
        $_SESSION['username'] = $user['username'];
        $_SESSION['role'] = $user['role'];
        $_SESSION['login_time'] = time();
    }
    
    public static function requireRole($allowedRoles) {
        session_start();
        
        if (!isset($_SESSION['user_id'])) {
            header('Location: index.php');
            exit();
        }
        
        if (!in_array($_SESSION['role'], $allowedRoles)) {
            http_response_code(403);
            die('Access denied');
        }
    }
}
```

### Gatepass Workflow Engine

#### State Machine Implementation
```php
// includes/gatepass_workflow.php
class GatepassWorkflow {
    
    const STATUS_PENDING = 'pending';
    const STATUS_APPROVED = 'approved';
    const STATUS_DECLINED = 'declined';
    const STATUS_VERIFIED = 'verified';
    const STATUS_COMPLETED = 'completed';
    const STATUS_CANCELLED = 'cancelled';
    
    private static $allowedTransitions = [
        self::STATUS_PENDING => [self::STATUS_APPROVED, self::STATUS_DECLINED, self::STATUS_CANCELLED],
        self::STATUS_APPROVED => [self::STATUS_VERIFIED, self::STATUS_CANCELLED],
        self::STATUS_VERIFIED => [self::STATUS_COMPLETED],
        self::STATUS_DECLINED => [],
        self::STATUS_COMPLETED => [],
        self::STATUS_CANCELLED => []
    ];
    
    public static function canTransition($currentStatus, $newStatus) {
        return in_array($newStatus, self::$allowedTransitions[$currentStatus] ?? []);
    }
    
    public static function updateStatus($gatepassId, $newStatus, $userId, $remarks = null) {
        $db = DatabaseConnection::getInstance()->getConnection();
        
        // Get current status
        $stmt = $db->prepare("SELECT status FROM gatepasses WHERE id = ?");
        $stmt->bind_param("i", $gatepassId);
        $stmt->execute();
        $result = $stmt->get_result();
        $gatepass = $result->fetch_assoc();
        
        if (!$gatepass) {
            throw new Exception('Gatepass not found');
        }
        
        if (!self::canTransition($gatepass['status'], $newStatus)) {
            throw new Exception('Invalid status transition');
        }
        
        // Update status
        $updateFields = ['status = ?'];
        $params = [$newStatus];
        $types = 's';
        
        switch ($newStatus) {
            case self::STATUS_APPROVED:
                $updateFields[] = 'approved_by = ?, approval_date = NOW(), admin_remarks = ?';
                $params[] = $userId;
                $params[] = $remarks;
                $types .= 'is';
                break;
                
            case self::STATUS_VERIFIED:
                $updateFields[] = 'verified_by = ?, verification_date = NOW(), security_remarks = ?';
                $params[] = $userId;
                $params[] = $remarks;
                $types .= 'is';
                break;
                
            case self::STATUS_COMPLETED:
                $updateFields[] = 'completion_date = NOW()';
                break;
        }
        
        $sql = "UPDATE gatepasses SET " . implode(', ', $updateFields) . " WHERE id = ?";
        $params[] = $gatepassId;
        $types .= 'i';
        
        $stmt = $db->prepare($sql);
        $stmt->bind_param($types, ...$params);
        
        if ($stmt->execute()) {
            self::triggerNotifications($gatepassId, $newStatus);
            return true;
        }
        
        return false;
    }
}
```

### Translation System

#### Translation Cache Manager
```php
// includes/translation_manager.php
class TranslationManager {
    private static $cache = [];
    private static $db;
    
    public static function init() {
        self::$db = DatabaseConnection::getInstance()->getConnection();
    }
    
    public static function translate($text, $targetLang = 'hi') {
        // Check memory cache first
        $cacheKey = md5($text . $targetLang);
        if (isset(self::$cache[$cacheKey])) {
            return self::$cache[$cacheKey];
        }
        
        // Check database cache
        $cached = self::getCachedTranslation($text, $targetLang);
        if ($cached) {
            self::$cache[$cacheKey] = $cached;
            return $cached;
        }
        
        // Perform translation
        $translation = self::performTranslation($text, $targetLang);
        
        // Cache the result
        self::cacheTranslation($text, $translation, $targetLang);
        self::$cache[$cacheKey] = $translation;
        
        return $translation;
    }
    
    private static function performTranslation($text, $targetLang) {
        $apiKey = defined('GOOGLE_TRANSLATE_API_KEY') ? GOOGLE_TRANSLATE_API_KEY : null;
        
        if ($apiKey) {
            return self::translateWithAPI($text, $targetLang, $apiKey);
        } else {
            return self::translateWithFreeService($text, $targetLang);
        }
    }
    
    private static function translateWithFreeService($text, $targetLang) {
        $url = "https://translate.googleapis.com/translate_a/single?client=gtx&sl=en&tl={$targetLang}&dt=t&q=" . urlencode($text);
        
        $context = stream_context_create([
            'http' => [
                'timeout' => 5,
                'user_agent' => 'Mozilla/5.0 (compatible; GunayatanGatepass/1.0)'
            ]
        ]);
        
        $response = @file_get_contents($url, false, $context);
        
        if ($response) {
            $decoded = json_decode($response, true);
            if (isset($decoded[0][0][0])) {
                return $decoded[0][0][0];
            }
        }
        
        return $text; // Fallback to original text
    }
}
```

## 🔐 Security Best Practices

### Input Validation
```php
// includes/validator.php
class InputValidator {
    
    public static function validateGatepassData($data) {
        $errors = [];
        
        // Required field validation
        $required = ['from_location', 'to_location', 'material_type', 'purpose', 'departure_date'];
        foreach ($required as $field) {
            if (empty($data[$field])) {
                $errors[$field] = ucfirst(str_replace('_', ' ', $field)) . ' is required';
            }
        }
        
        // Date validation
        if (!empty($data['departure_date'])) {
            $date = DateTime::createFromFormat('Y-m-d', $data['departure_date']);
            if (!$date || $date->format('Y-m-d') !== $data['departure_date']) {
                $errors['departure_date'] = 'Invalid date format';
            } elseif ($date < new DateTime('today')) {
                $errors['departure_date'] = 'Departure date cannot be in the past';
            }
        }
        
        // Sanitize text inputs
        $textFields = ['from_location', 'to_location', 'material_type', 'purpose'];
        foreach ($textFields as $field) {
            if (isset($data[$field])) {
                $data[$field] = self::sanitizeText($data[$field]);
            }
        }
        
        return ['data' => $data, 'errors' => $errors];
    }
    
    private static function sanitizeText($text) {
        // Remove HTML tags and trim whitespace
        $text = strip_tags($text);
        $text = trim($text);
        
        // Remove potentially dangerous characters
        $text = preg_replace('/[<>"\']/', '', $text);
        
        return $text;
    }
}
```

### CSRF Protection
```php
// includes/csrf_protection.php
class CSRFProtection {
    
    public static function generateToken() {
        if (session_status() === PHP_SESSION_NONE) {
            session_start();
        }
        
        $token = bin2hex(random_bytes(32));
        $_SESSION['csrf_token'] = $token;
        $_SESSION['csrf_token_time'] = time();
        
        return $token;
    }
    
    public static function validateToken($token) {
        if (session_status() === PHP_SESSION_NONE) {
            session_start();
        }
        
        if (!isset($_SESSION['csrf_token']) || !isset($_SESSION['csrf_token_time'])) {
            return false;
        }
        
        // Token expires after 1 hour
        if (time() - $_SESSION['csrf_token_time'] > 3600) {
            unset($_SESSION['csrf_token'], $_SESSION['csrf_token_time']);
            return false;
        }
        
        return hash_equals($_SESSION['csrf_token'], $token);
    }
    
    public static function getTokenInput() {
        $token = self::generateToken();
        return '<input type="hidden" name="csrf_token" value="' . htmlspecialchars($token) . '">';
    }
}
```

## 🔔 Notification System Architecture

### Event-Driven Notifications
```php
// includes/notification_events.php
class NotificationEvents {
    
    private static $listeners = [];
    
    public static function addEventListener($event, $callback) {
        if (!isset(self::$listeners[$event])) {
            self::$listeners[$event] = [];
        }
        self::$listeners[$event][] = $callback;
    }
    
    public static function trigger($event, $data) {
        if (isset(self::$listeners[$event])) {
            foreach (self::$listeners[$event] as $callback) {
                call_user_func($callback, $data);
            }
        }
    }
}

// Register event listeners
NotificationEvents::addEventListener('gatepass.created', function($data) {
    NotificationManager::sendToAdmins(
        'New Gatepass Request',
        "A new gatepass request has been submitted by {$data['username']}",
        'gatepass',
        $data['gatepass_id']
    );
});

NotificationEvents::addEventListener('gatepass.approved', function($data) {
    NotificationManager::sendToUser(
        $data['user_id'],
        'Gatepass Approved',
        "Your gatepass request has been approved",
        'success',
        $data['gatepass_id']
    );
});
```

### Push Notification Service Worker
```javascript
// assets/js/sw.js - Service Worker for Push Notifications
self.addEventListener('push', function(event) {
    const data = event.data ? event.data.json() : {};
    
    const options = {
        title: data.title || 'Gunayatan Gatepass',
        body: data.body || 'You have a new notification',
        icon: '/assets/img/icon-192x192.png',
        badge: '/assets/img/badge-72x72.png',
        tag: data.tag || 'default',
        data: {
            url: data.url || '/',
            gatepass_id: data.gatepass_id
        },
        actions: [
            {
                action: 'view',
                title: 'View Details',
                icon: '/assets/img/view-icon.png'
            },
            {
                action: 'dismiss',
                title: 'Dismiss',
                icon: '/assets/img/dismiss-icon.png'
            }
        ],
        requireInteraction: data.priority === 'high'
    };
    
    event.waitUntil(
        self.registration.showNotification(options.title, options)
    );
});

self.addEventListener('notificationclick', function(event) {
    event.notification.close();
    
    if (event.action === 'view') {
        event.waitUntil(
            clients.openWindow(event.notification.data.url)
        );
    }
});
```

## 📊 API Development

### RESTful API Structure
```php
// api/base_api.php
abstract class BaseAPI {
    
    protected $method;
    protected $endpoint;
    protected $data;
    protected $headers;
    
    public function __construct() {
        $this->method = $_SERVER['REQUEST_METHOD'];
        $this->parseRequest();
        $this->setHeaders();
    }
    
    private function parseRequest() {
        $this->endpoint = $_GET['endpoint'] ?? '';
        
        switch ($this->method) {
            case 'GET':
                $this->data = $_GET;
                break;
            case 'POST':
            case 'PUT':
            case 'PATCH':
                $this->data = json_decode(file_get_contents('php://input'), true) ?: $_POST;
                break;
            case 'DELETE':
                $this->data = json_decode(file_get_contents('php://input'), true) ?: [];
                break;
        }
    }
    
    private function setHeaders() {
        header('Content-Type: application/json');
        header('Access-Control-Allow-Origin: *');
        header('Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS');
        header('Access-Control-Allow-Headers: Content-Type, Authorization');
        
        if ($this->method === 'OPTIONS') {
            http_response_code(200);
            exit();
        }
    }
    
    protected function response($data, $statusCode = 200) {
        http_response_code($statusCode);
        echo json_encode([
            'status' => $statusCode < 400 ? 'success' : 'error',
            'data' => $data,
            'timestamp' => date('c')
        ], JSON_PRETTY_PRINT);
        exit();
    }
    
    protected function error($message, $statusCode = 400) {
        $this->response(['error' => $message], $statusCode);
    }
    
    abstract public function handleRequest();
}
```

### API Authentication
```php
// api/auth_api.php
class AuthAPI extends BaseAPI {
    
    public function handleRequest() {
        switch ($this->endpoint) {
            case 'login':
                return $this->login();
            case 'refresh':
                return $this->refreshToken();
            case 'logout':
                return $this->logout();
            default:
                $this->error('Endpoint not found', 404);
        }
    }
    
    private function login() {
        if ($this->method !== 'POST') {
            $this->error('Method not allowed', 405);
        }
        
        $username = $this->data['username'] ?? '';
        $password = $this->data['password'] ?? '';
        
        if (empty($username) || empty($password)) {
            $this->error('Username and password required', 400);
        }
        
        try {
            $user = AuthenticationManager::authenticate($username, $password);
            $token = $this->generateJWT($user);
            
            $this->response([
                'token' => $token,
                'user' => [
                    'id' => $user['id'],
                    'username' => $user['username'],
                    'role' => $user['role'],
                    'full_name' => $user['full_name']
                ],
                'expires_in' => 3600 // 1 hour
            ]);
        } catch (Exception $e) {
            $this->error($e->getMessage(), 401);
        }
    }
    
    private function generateJWT($user) {
        $header = json_encode(['typ' => 'JWT', 'alg' => 'HS256']);
        $payload = json_encode([
            'user_id' => $user['id'],
            'username' => $user['username'],
            'role' => $user['role'],
            'iat' => time(),
            'exp' => time() + 3600
        ]);
        
        $base64Header = str_replace(['+', '/', '='], ['-', '_', ''], base64_encode($header));
        $base64Payload = str_replace(['+', '/', '='], ['-', '_', ''], base64_encode($payload));
        
        $signature = hash_hmac('sha256', $base64Header . "." . $base64Payload, JWT_SECRET, true);
        $base64Signature = str_replace(['+', '/', '='], ['-', '_', ''], base64_encode($signature));
        
        return $base64Header . "." . $base64Payload . "." . $base64Signature;
    }
}
```

## 🧪 Testing Framework

### Unit Testing with PHPUnit
```php
// tests/GatepassTest.php
use PHPUnit\Framework\TestCase;

class GatepassTest extends TestCase {
    
    private $gatepassModel;
    private $testUserId;
    
    protected function setUp(): void {
        // Set up test database connection
        $this->gatepassModel = new GatepassModel();
        $this->testUserId = $this->createTestUser();
    }
    
    public function testCreateGatepass() {
        $data = [
            'user_id' => $this->testUserId,
            'from_location' => 'Warehouse A',
            'to_location' => 'Site B',
            'material_type' => 'Construction',
            'purpose' => 'Project requirements',
            'departure_date' => date('Y-m-d', strtotime('+1 day'))
        ];
        
        $gatepassId = $this->gatepassModel->createGatepass($data);
        
        $this->assertIsInt($gatepassId);
        $this->assertGreaterThan(0, $gatepassId);
        
        // Verify gatepass was created
        $gatepass = $this->gatepassModel->getGatepassById($gatepassId);
        $this->assertEquals($data['from_location'], $gatepass['from_location']);
        $this->assertEquals('pending', $gatepass['status']);
    }
    
    public function testGatepassWorkflow() {
        // Create test gatepass
        $gatepassId = $this->createTestGatepass();
        
        // Test approval
        $result = GatepassWorkflow::updateStatus($gatepassId, 'approved', $this->testUserId, 'Approved for testing');
        $this->assertTrue($result);
        
        // Verify status change
        $gatepass = $this->gatepassModel->getGatepassById($gatepassId);
        $this->assertEquals('approved', $gatepass['status']);
        $this->assertNotNull($gatepass['approval_date']);
    }
    
    protected function tearDown(): void {
        // Clean up test data
        $this->cleanupTestData();
    }
}
```

### Integration Testing
```php
// tests/APITest.php
class APITest extends TestCase {
    
    private $client;
    private $authToken;
    
    protected function setUp(): void {
        $this->client = new \GuzzleHttp\Client(['base_uri' => 'http://localhost:8080/api/']);
        $this->authToken = $this->getAuthToken();
    }
    
    public function testCreateGatepassAPI() {
        $response = $this->client->post('gatepasses', [
            'headers' => ['Authorization' => 'Bearer ' . $this->authToken],
            'json' => [
                'from_location' => 'Test Location A',
                'to_location' => 'Test Location B',
                'material_type' => 'Test Materials',
                'purpose' => 'API Testing',
                'departure_date' => date('Y-m-d', strtotime('+1 day'))
            ]
        ]);
        
        $this->assertEquals(201, $response->getStatusCode());
        
        $data = json_decode($response->getBody(), true);
        $this->assertEquals('success', $data['status']);
        $this->assertArrayHasKey('gatepass_id', $data['data']);
    }
}
```

## 📈 Performance Optimization

### Database Query Optimization
```php
// includes/query_optimizer.php
class QueryOptimizer {
    
    public static function getGatepassesWithPagination($userId, $role, $page = 1, $limit = 10) {
        $db = DatabaseConnection::getInstance()->getConnection();
        $offset = ($page - 1) * $limit;
        
        // Build query based on role
        $whereClause = '';
        $params = [];
        $types = '';
        
        switch ($role) {
            case 'user':
                $whereClause = 'WHERE g.user_id = ?';
                $params[] = $userId;
                $types .= 'i';
                break;
            case 'admin':
            case 'superadmin':
                // Admins can see all gatepasses
                break;
            case 'security':
                $whereClause = 'WHERE g.status IN ("approved", "verified")';
                break;
        }
        
        $sql = "
            SELECT 
                g.id, g.gatepass_number, g.status, g.from_location, g.to_location,
                g.departure_date, g.created_at,
                u.full_name as created_by,
                COUNT(gi.id) as item_count
            FROM gatepasses g
            JOIN users u ON g.user_id = u.id
            LEFT JOIN gatepass_items gi ON g.id = gi.gatepass_id
            {$whereClause}
            GROUP BY g.id
            ORDER BY g.created_at DESC
            LIMIT ? OFFSET ?
        ";
        
        $params[] = $limit;
        $params[] = $offset;
        $types .= 'ii';
        
        $stmt = $db->prepare($sql);
        if (!empty($params)) {
            $stmt->bind_param($types, ...$params);
        }
        
        $stmt->execute();
        return $stmt->get_result()->fetch_all(MYSQLI_ASSOC);
    }
}
```

### Caching Implementation
```php
// includes/cache_manager.php
class CacheManager {
    
    private static $cache = [];
    private static $cacheDir = 'cache/';
    
    public static function get($key) {
        // Check memory cache first
        if (isset(self::$cache[$key])) {
            return self::$cache[$key];
        }
        
        // Check file cache
        $filename = self::$cacheDir . md5($key) . '.cache';
        if (file_exists($filename)) {
            $data = unserialize(file_get_contents($filename));
            if ($data['expires'] > time()) {
                self::$cache[$key] = $data['value'];
                return $data['value'];
            } else {
                unlink($filename); // Remove expired cache
            }
        }
        
        return null;
    }
    
    public static function set($key, $value, $ttl = 3600) {
        // Store in memory cache
        self::$cache[$key] = $value;
        
        // Store in file cache
        if (!is_dir(self::$cacheDir)) {
            mkdir(self::$cacheDir, 0755, true);
        }
        
        $filename = self::$cacheDir . md5($key) . '.cache';
        $data = [
            'value' => $value,
            'expires' => time() + $ttl
        ];
        
        file_put_contents($filename, serialize($data));
    }
    
    public static function delete($key) {
        unset(self::$cache[$key]);
        
        $filename = self::$cacheDir . md5($key) . '.cache';
        if (file_exists($filename)) {
            unlink($filename);
        }
    }
}
```

## 🔄 Deployment Pipeline

### CI/CD with GitHub Actions
```yaml
# .github/workflows/deploy.yml
name: Deploy Gunayatan Gatepass System

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    
    services:
      mysql:
        image: mysql:5.7
        env:
          MYSQL_ROOT_PASSWORD: password
          MYSQL_DATABASE: test_db
        options: >-
          --health-cmd="mysqladmin ping"
          --health-interval=10s
          --health-timeout=5s
          --health-retries=3

    steps:
    - uses: actions/checkout@v2
    
    - name: Setup PHP
      uses: shivammathur/setup-php@v2
      with:
        php-version: '7.4'
        extensions: mysqli, pdo, pdo_mysql
        
    - name: Install dependencies
      run: composer install --prefer-dist --no-progress
      
    - name: Setup database
      run: |
        mysql -h 127.0.0.1 -u root -ppassword test_db < database.sql
        
    - name: Run tests
      run: ./vendor/bin/phpunit tests/
      
  deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
    - uses: actions/checkout@v2
    
    - name: Deploy to production
      uses: appleboy/ssh-action@v0.1.2
      with:
        host: ${{ secrets.HOST }}
        username: ${{ secrets.USERNAME }}
        key: ${{ secrets.SSH_KEY }}
        script: |
          cd /var/www/html/gatepass
          git pull origin main
          composer install --no-dev --optimize-autoloader
          php maintenance/clear-cache.php
```

## 📝 Code Style Guidelines

### PHP Standards (PSR-12)
```php
<?php

declare(strict_types=1);

namespace Gunayatan\Gatepass;

/**
 * Example class following PSR-12 standards
 */
class ExampleClass
{
    private const DEFAULT_STATUS = 'pending';
    
    private string $property;
    private array $items = [];
    
    public function __construct(string $property)
    {
        $this->property = $property;
    }
    
    public function methodName(
        string $firstParam,
        int $secondParam,
        array $options = []
    ): bool {
        if ($firstParam === '') {
            throw new \InvalidArgumentException('First parameter cannot be empty');
        }
        
        foreach ($options as $key => $value) {
            if ($key === 'special') {
                $this->handleSpecialCase($value);
            }
        }
        
        return true;
    }
    
    private function handleSpecialCase($value): void
    {
        // Implementation here
    }
}
```

### JavaScript Standards (ES6+)
```javascript
// assets/js/modules/gatepass.js
class GatepassManager {
    constructor(apiEndpoint) {
        this.apiEndpoint = apiEndpoint;
        this.cache = new Map();
    }
    
    async createGatepass(data) {
        try {
            const response = await fetch(`${this.apiEndpoint}/gatepasses`, {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json',
                    'Authorization': `Bearer ${this.getToken()}`
                },
                body: JSON.stringify(data)
            });
            
            if (!response.ok) {
                throw new Error(`HTTP error! status: ${response.status}`);
            }
            
            const result = await response.json();
            this.cache.set(`gatepass_${result.data.id}`, result.data);
            
            return result;
        } catch (error) {
            console.error('Error creating gatepass:', error);
            throw error;
        }
    }
    
    getToken() {
        return localStorage.getItem('auth_token');
    }
}

// Usage
const gatepassManager = new GatepassManager('/api');
```

## 🤝 Contributing Guidelines

### Pull Request Process

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Make your changes** following code standards
4. **Add tests** for new functionality
5. **Update documentation** as needed
6. **Commit with meaningful messages**: `git commit -m "Add amazing feature"`
7. **Push to your fork**: `git push origin feature/amazing-feature`
8. **Create a Pull Request**

### Code Review Checklist

- [ ] Code follows PSR-12 standards
- [ ] All tests pass
- [ ] Security considerations addressed
- [ ] Performance impact assessed
- [ ] Documentation updated
- [ ] Backward compatibility maintained
- [ ] Error handling implemented
- [ ] Input validation added

## 📚 Useful Resources

### Documentation Links
- **[PHP Documentation](https://www.php.net/docs.php)** - Official PHP documentation
- **[MySQL Reference](https://dev.mysql.com/doc/)** - MySQL documentation
- **[Bootstrap 5](https://getbootstrap.com/docs/5.0/)** - Frontend framework
- **[PHPUnit](https://phpunit.de/documentation.html)** - Testing framework

### Development Tools
- **IDE**: PhpStorm, VS Code with PHP extensions
- **Database**: MySQL Workbench, phpMyAdmin
- **API Testing**: Postman, Insomnia
- **Version Control**: Git, GitHub Desktop

### Community Resources
- **[Stack Overflow](https://stackoverflow.com/questions/tagged/php)** - Q&A community
- **[PHP The Right Way](https://phptherightway.com/)** - Best practices guide
- **[GitHub Issues](https://github.com/piyushmaji524/gunayatan-gatepass/issues)** - Project issues and discussions

---

## 🎯 Next Steps

Ready to start developing? Here's what to do next:

1. **Set up your development environment** using the Docker or XAMPP guide above
2. **Explore the codebase** to understand the current implementation
3. **Check the [GitHub Issues](https://github.com/piyushmaji524/gunayatan-gatepass/issues)** for tasks to work on
4. **Join the discussion** in GitHub Discussions for questions and ideas
5. **Start contributing** by following the pull request process

Happy coding! 🚀

---

*This developer guide is continuously updated. For the latest information, check the [GitHub repository](https://github.com/piyushmaji524/gunayatan-gatepass).*
