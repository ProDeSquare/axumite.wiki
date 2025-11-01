<html><head></head><body><h1>Axumite Documentation</h1>
<p><strong>Version:</strong> 0.1.0<br>
<strong>Author:</strong> ProDeSquare<br>
<strong>License:</strong> GNU General Public License v3.0 (GPL-3.0)<br>
<strong>Website:</strong> https://prodesquare.com<br>
<strong>Contact:</strong> hamza@prodesquare.com</p>
<h2>Overview</h2>
<p>Axumite is a lightweight, high-performance API framework built on top of Axum and Tower. It provides a structured, production-ready foundation for building database-backed web APIs in Rust with built-in rate limiting, connection pooling, distributed caching, request tracing, and graceful shutdown capabilities.</p>
<p>Originally crafted for personal use, Axumite embodies a preferred architecture for service design—simple, predictable, and efficient. Anyone is free to use, modify, or extend it for both personal and commercial projects under the GPL-3.0 license.</p>
<hr>
<h2>Core Features</h2>
<h3>🚀 Framework &amp; Routing</h3>
<ul>
<li><strong>Built on Axum 0.8.6</strong> - Leverages Axum's ergonomic routing and handler system</li>
<li><strong>Tower Middleware Integration</strong> - Composable middleware stack using Tower 0.5.2</li>
<li><strong>Structured Route Organization</strong> - Modular route definitions with easy extensibility</li>
<li><strong>Custom Error Handling</strong> - Centralized error handling with proper logging</li>
<li><strong>404 Fallback Handler</strong> - Graceful handling of unknown routes with JSON responses</li>
</ul>
<h3>💾 Database &amp; Caching</h3>
<ul>
<li><strong>PostgreSQL Connection Pooling</strong> - Powered by Deadpool (deadpool-postgres 0.14.1)
<ul>
<li>Configurable pool size (default: 16 connections)</li>
<li>Fast recycling method for optimal performance</li>
<li>Automatic connection health checks</li>
</ul>
</li>
<li><strong>Redis Connection Manager</strong> - Async Redis integration (redis 0.32.7)
<ul>
<li>Connection manager for efficient connection reuse</li>
<li>Built-in connection recovery</li>
<li>Tokio-compatible async operations</li>
</ul>
</li>
</ul>
<h3>🛡️ Rate Limiting</h3>
<ul>
<li><strong>Environment-Aware Rate Limiting</strong> - Automatic configuration based on environment
<ul>
<li><strong>Development Mode:</strong> Global key extractor (no IP tracking)</li>
<li><strong>Production Mode:</strong> Smart IP key extractor with real IP detection</li>
</ul>
</li>
<li><strong>Configurable Limits:</strong>
<ul>
<li>10 requests per second per key</li>
<li>Burst capacity of 20 requests</li>
</ul>
</li>
<li><strong>Built with Governor &amp; Tower-Governor</strong> - Industry-standard rate limiting</li>
</ul>
<h3>📊 Observability &amp; Performance</h3>
<ul>
<li><strong>Distributed Tracing</strong> - Built-in request tracing with tracing 0.1.41
<ul>
<li>Configurable log levels via <code>RUST_LOG</code> environment variable</li>
<li>Request/response logging with Tower HTTP trace layer</li>
<li>Automatic span creation for all HTTP requests</li>
</ul>
</li>
<li><strong>Response Compression</strong> - Full compression support (gzip, br, deflate, zstd)</li>
<li><strong>Environment-Based Configuration</strong> - All settings via environment variables</li>
</ul>
<h3>🔧 Production Optimizations</h3>
<ul>
<li><strong>Optimized Release Profile:</strong>
<ul>
<li>Link-Time Optimization (LTO) enabled</li>
<li>Single codegen unit for maximum optimization</li>
<li>Panic abort for smaller binary size</li>
<li>Debug symbols stripped</li>
</ul>
</li>
<li><strong>Graceful Shutdown</strong> - Proper signal handling (Ctrl+C) with connection draining</li>
<li><strong>Health Check Endpoint</strong> - Built-in <code>/health</code> endpoint for load balancers</li>
</ul>
<hr>
<h2>Architecture</h2>
<h3>Project Structure</h3>
<pre><code>axumite/
├── src/
│   ├── main.rs              # Entry point
│   ├── app.rs               # Application initialization &amp; server setup
│   ├── config.rs            # Configuration management
│   ├── state.rs             # Shared application state
│   ├── error.rs             # Error handling
│   ├── controllers/         # Request handlers
│   │   ├── mod.rs
│   │   ├── root_controller.rs
│   │   ├── health_controller.rs
│   │   └── error_controller.rs
│   ├── routes/              # Route definitions
│   │   ├── mod.rs
│   │   └── health_routes.rs
│   ├── models/              # Data models
│   │   ├── mod.rs
│   │   └── health_model.rs
│   ├── middleware/          # Custom middleware
│   │   ├── mod.rs
│   │   └── rate_limit.rs
│   └── db/                  # Database connections
│       ├── mod.rs
│       ├── postgres.rs
│       └── redis.rs
├── Cargo.toml
└── .env.example
</code></pre>
<h3>Middleware Stack</h3>
<p>Requests flow through the following middleware layers (in order):</p>
<ol>
<li><strong>Rate Limiter</strong> - Enforces request rate limits based on environment</li>
<li><strong>Trace Layer</strong> - Logs request/response information</li>
<li><strong>Compression Layer</strong> - Compresses responses when supported by client</li>
<li><strong>Router</strong> - Routes requests to appropriate handlers</li>
</ol>
<h3>Application State</h3>
<p>The <code>AppState</code> struct is shared across all handlers and contains:</p>
<pre><code class="language-rust">pub struct AppState {
    pub db_pool: Arc&lt;DbPool&gt;,      // PostgreSQL connection pool
    pub redis: Arc&lt;RedisPool&gt;,     // Redis connection manager
    pub config: Arc&lt;AppConfig&gt;,    // Application configuration
}
</code></pre>
<p>State is cloned efficiently using <code>Arc</code> for thread-safe shared access.</p>
<hr>
<h2>Getting Started</h2>
<h3>Prerequisites</h3>
<ul>
<li><strong>Rust</strong> 1.80+ (2024 edition)</li>
<li><strong>PostgreSQL</strong> 12+</li>
<li><strong>Redis</strong> 6+</li>
</ul>
<h3>Installation</h3>
<ol>
<li>
<p><strong>Clone or copy the Axumite framework:</strong></p>
<pre><code class="language-bash">git clone &lt;your-repo-url&gt;
cd axumite
</code></pre>
</li>
<li>
<p><strong>Copy the environment configuration:</strong></p>
<pre><code class="language-bash">cp .env.example .env
</code></pre>
</li>
<li>
<p><strong>Configure your environment variables:</strong></p>
<pre><code class="language-bash"># Application Settings
APP_NAME="axumite"
APP_HOST="127.0.0.1"
APP_PORT="8080"
APP_ENV="development"  # or "production"

# PostgreSQL Configuration
DATABASE_HOST="127.0.0.1"
DATABASE_PORT="5432"
DATABASE_USER="postgres"
DATABASE_PASS="your_password"
DATABASE_NAME="prodesquare"

# Redis Configuration
REDIS_URL="redis://127.0.0.1:6379"

# Logging Configuration
RUST_LOG="axumite=debug,tower_http=info"
</code></pre>
</li>
<li>
<p><strong>Build and run:</strong></p>
<pre><code class="language-bash"># Development
cargo run

# Production (optimized)
cargo build --release
./target/release/axumite
</code></pre>
</li>
</ol>
<hr>
<h2>Configuration Reference</h2>
<h3>Environment Variables</h3>

Variable | Required | Default | Description
-- | -- | -- | --
APP_NAME | No | prodesquare_api | Application name (used in logs)
APP_HOST | No | 127.0.0.1 | Host address to bind
APP_PORT | No | 8080 | Port to listen on
APP_ENV | No | production | Environment mode (development or production)
DATABASE_HOST | No | 127.0.0.1 | PostgreSQL host
DATABASE_PORT | No | 5432 | PostgreSQL port
DATABASE_USER | No | postgres | PostgreSQL username
DATABASE_PASS | No | "" | PostgreSQL password
DATABASE_NAME | No | prodesquare | PostgreSQL database name
REDIS_URL | Yes | - | Redis connection URL
RUST_LOG | No | - | Log level configuration


<hr>
<h2>Macros</h2>
<h3><code>apply_rate_limiter!</code></h3>
<p>Conditionally applies the appropriate rate limiter based on environment.</p>
<p><strong>Usage:</strong></p>
<pre><code class="language-rust">let app = apply_rate_limiter!(routes::create_router())
    .with_state(state);
</code></pre>
<p><strong>Behavior:</strong></p>
<ul>
<li>In production: Applies IP-based rate limiter</li>
<li>In development: Applies global rate limiter</li>
</ul>
<hr>
<h2>Best Practices</h2>
<h3>1. <strong>Use AppError for handler errors</strong></h3>
<p>Return <code>Result&lt;T, AppError&gt;</code> from handlers to get automatic error logging and consistent error responses.</p>
<h3>2. <strong>Share expensive resources via Arc</strong></h3>
<p>Database pools and Redis connections are already wrapped in <code>Arc</code> in <code>AppState</code>. Clone the state cheaply.</p>
<h3>3. <strong>Keep handlers thin</strong></h3>
<p>Move business logic to separate service modules. Handlers should focus on HTTP concerns.</p>
<h3>4. <strong>Use proper HTTP status codes</strong></h3>
<p>Return appropriate status codes with responses:</p>
<ul>
<li><code>200 OK</code> - Successful GET/PUT</li>
<li><code>201 Created</code> - Successful POST</li>
<li><code>204 No Content</code> - Successful DELETE</li>
<li><code>400 Bad Request</code> - Invalid input</li>
<li><code>404 Not Found</code> - Resource not found</li>
<li><code>500 Internal Server Error</code> - Server errors</li>
</ul>
<h3>5. <strong>Validate input</strong></h3>
<p>Use Axum extractors and validation libraries to ensure data integrity before processing.</p>
<h3>6. <strong>Use connection pools efficiently</strong></h3>
<p>Acquire database connections late and release them early. Don't hold connections across await points unnecessarily.</p>
<h3>7. <strong>Monitor rate limit hits</strong></h3>
<p>In production, monitor rate limit rejections to identify potential issues or adjust limits.</p>
<hr>
<h2>Troubleshooting</h2>
<h3>"Database pool creation failed"</h3>
<ul>
<li>Verify PostgreSQL is running and accessible</li>
<li>Check <code>DATABASE_*</code> environment variables</li>
<li>Ensure database exists and credentials are correct</li>
</ul>
<h3>"Failed to connect to Redis"</h3>
<ul>
<li>Verify Redis is running</li>
<li>Check <code>REDIS_URL</code> format: <code>redis://host:port</code></li>
<li>Test connection with <code>redis-cli ping</code></li>
</ul>
<h3>Rate limiting not working as expected</h3>
<ul>
<li>Verify <code>APP_ENV</code> is set correctly</li>
<li>Check proxy headers if behind reverse proxy</li>
<li>Review rate limiter constants in <code>rate_limit.rs</code></li>
</ul>
<h3>High memory usage</h3>
<ul>
<li>Reduce <code>max_size</code> in database pool configuration</li>
<li>Check for connection leaks (not releasing pool connections)</li>
<li>Monitor active connections in PostgreSQL</li>
</ul>
<hr>
<h2>License</h2>
<p>Axumite is licensed under the <strong>GNU General Public License v3.0 (GPL-3.0)</strong>.</p>
<p>You are free to use, modify, and distribute this software, provided that derivative works remain open source under the same license.</p>
<p>For the full license text, see: https://github.com/ProDeSquare/axumite/blob/master/LICENSE</p>
<hr>
<h2>Support</h2>
<p>For questions, issues, or contributions:</p>
<ul>
<li><strong>Website:</strong> https://prodesquare.com</li>
<li><strong>Email:</strong> hamza@prodesquare.com</li>
</ul>
<hr>
<p><strong>Built with ❤️ by ProDeSquare</strong></p></body></html>