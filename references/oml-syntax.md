# OML (Object Mapping Language) Syntax Reference

## Contents
- [Structure](#structure)
- [Read vs Take](#read-vs-take)
- [Assignment Types](#assignment-types)
- [Pipe Functions](#pipe-functions)
- [Pattern Matching](#pattern-matching)
- [Aggregation](#aggregation)
- [SQL Queries](#sql-queries)
- [Privacy](#privacy)

## Structure

```oml
name : <model_name>
rule : <rule_pattern1>, <rule_pattern2>, ...
---
<assignments>
---
[<privacy_items>]
```

**Components:**
- `name`: Model name for this transformation
- `rule`: WPL rule patterns to match (wildcards supported)
- `assignments`: Field mappings and transformations
- `privacy` (optional): Privacy masking rules

## Read vs Take

### read (Non-destructive)
Can read same key multiple times. Checks destination first, then clones from source.
```oml
user_id = read(user_id) ;
another_ref = read(user_id) ;  # Still available
```

### take (Destructive)
Removes key from source after reading. Subsequent `take` fails.
```oml
user_id = take(user_id) ;
another_ref = take(user_id) ;  # ERROR: Already consumed
```

## Assignment Types

### Basic Assignment
```oml
# Direct read; fails if missing
user_id = read(user_id) ;

# With type annotation
occur_time : time = Time::now() ;
status : digit = read(status_code) ;
```

### Default Body
Provides fallback when field is missing.
```oml
pos_sn = read() { _ : chars(FALLBACK) } ;

# With conditional
region = read() {
  in (digit(1), digit(2)) => chars(North),
  _ => chars(Unknown) ;
};
```

### Format String (fmt)
```oml
occur_time : chars = fmt("{date} {time}", @date, @time) ;
full : chars = fmt("{user}-{city}", @user, read(city)) ;
name : chars = fmt("User: {user} from {region}", @user, @region) ;
```
- `@ref` is sugar for `read(ref)`
- At least 1 parameter required

### Wildcard Batch
```oml
aler* : auto = take() ;     # Take all fields starting with "aler"
* : auto = take() ;          # Take ALL fields
```

## Built-in Functions

OML provides built-in functions that can be used directly without pipe:

```oml
# Current time functions
event_time = Now::time() ;          # Current time
today = Now::date() ;               # Current date (YYYYMMDD)
current_hour = Now::hour() ;        # Current hour (YYYYMMDDHH)
```

## Pipe Functions

### Array Operations
```oml
# Get element by index
first = read(ports) | nth(0) ;               # Get first element (recommended)
second = read(ports) | nth(1) ;              # Get second element

# Legacy alias (still works)
first = read(ports) | arr_get(0) ;

# Convert array to JSON string
array_str : chars = read(ports) | to_json ;
```

### Object Operations
```oml
# New syntax (recommended)
host = read(obj) | get(host) ;               # Get object field
name = read(data) | get(name) ;              # Nested field access

# Legacy syntax (still works)
host = read(obj) | obj_get(host) ;
```

### Base64 Encoding/Decoding
```oml
# New syntax (recommended)
raw_b64 = read(payload) | base64_encode ;
payload = read(raw_b64) | base64_decode(Utf8) ;

# Legacy syntax (still works)
raw_b64 = read(payload) | base64_en ;
payload = read(raw_b64) | base64_de(Utf8) ;

# Supported encodings for base64_decode:
# - Utf8 (default): UTF-8 encoding
# - Gbk: GBK Chinese encoding
# - Imap: IMAP Base64 variant (escapes non-ASCII bytes)
```

### URL Operations
```oml
# New syntax (recommended)
host = read(uri) | url(host) ;           # Extract host
domain = read(uri) | url(domain) ;       # Extract domain
path = read(uri) | url(path) ;           # Extract path
uri = read(uri) | url(uri) ;             # Extract full URI
params = read(uri) | url(params) ;       # Extract query params

# Legacy syntax (still works)
host = read(uri) | url_get(host) ;
domain = read(uri) | url_get(domain) ;
```

### Path Operations
```oml
# Extract filename or directory from file path
filename = read(file_path) | path(name) ;    # "file.txt"
directory = read(file_path) | path(path) ;   # "C:/Users/test"
```

### Timestamp Conversion
```oml
# New syntax (recommended)
occur_ms = read(time) | Time::to_ts_zone(0, ms) ;      # UTC, milliseconds
occur_us = read(time) | Time::to_ts_zone(-8, us) ;     # PST, microseconds
occur_s = read(time) | Time::to_ts_zone(8, s) ;        # CST, seconds

# Shorthand forms
occur_s = read(time) | Time::to_ts ;                   # UTC+8, seconds
occur_ms = read(time) | Time::to_ts_ms ;               # UTC+8, milliseconds
occur_us = read(time) | Time::to_ts_us ;               # UTC+8, microseconds

# Legacy syntax (still works)
occur_ms = read(time) | to_timestamp_zone(0,ms) ;
```

### String Escaping
```oml
# HTML escape/unescape
escaped = read(text) | html_escape ;
unescaped = read(text) | html_unescape ;

# JSON escape/unescape
json_escaped = read(text) | json_escape ;
json_unescaped = read(text) | json_unescape ;

# String escape
str_escaped = read(text) | str_escape ;
```

### Type Conversion
```oml
# Convert to JSON string
json_str = read(obj) | to_json ;

# Type-annotated assignment (implicit conversion in many deployments)
str_val : chars = read(digit) ;

# IP to integer
ip_int = read(ip_addr) | ip4_to_int ;
```

### Conditional Skip
```oml
# New syntax (recommended)
optional = read(field) | skip_empty ;        # Skip if empty/missing

# Legacy syntax (still works)
optional = read(field) | skip_if_empty ;
```

### Chaining
```oml
result = read(input) | base64_de | to_json ;  # Chain multiple operations
```

## Pattern Matching

### Single Source Match
```oml
quarter = match read(month) {
  in (digit(1), digit(2), digit(3))   => chars(Q1),
  in (digit(4), digit(5), digit(6))   => chars(Q2),
  in (digit(7), digit(8), digit(9))   => chars(Q3),
  in (digit(10), digit(11), digit(12)) => chars(Q4),
  _ => chars(UNKNOWN) ;
};
```

### Double Source Match
```oml
result = match (read(city1), read(city2)) {
  (chars(a), chars(b)) => chars(ab),
  (chars(a), _) => chars(only_a),
  _ => chars(default) ;
};

# With IP matching
zone = match (read(src_ip), read(dst_ip)) {
  (ip(127.0.0.1), ip(127.0.0.100)) => chars(local),
  (ip(10.0.0.*), _) => chars(internal),
  _ => chars(external) ;
};
```

## Aggregation

### Object Aggregation (map)
```oml
# Create nested object
metrics : obj = object {
  cpu_free, memory_free : digit = read() ;
  process, disk_used = read() ;
};

# Nested objects
nested : obj = object {
  inner : obj = object {
    field1 : chars = read(a),
    field2 : digit = read(b)
  },
  outer : chars = read(c)
};
```

### Array Aggregation (collect)
```oml
# Collect specific keys
ports : array = collect read(keys:[sport,dport]) ;

# Collect wildcard keys
all_vals : array = collect read(keys:[metrics/*]) ;

# Collect all values
everything : array = collect read(keys:[*]) ;
```

## SQL Queries

### Basic Query
```oml
name, pinying = select name, pinying from example where pinying = read(py) ;
```

### IP Range Lookup
```oml
from_zone = select zone from zone
  where ip_start_int <= ip4_int(read(src_ip))
    and ip_end_int   >= ip4_int(read(src_ip)) ;
```

### Multiple Results
```oml
# Single result (first match)
user = select * from users where id = read(user_id) ;

# Multiple columns
name, email, city = select name, email, city from users where id = read(user_id) ;
```

### SQL Strict Mode
- Default: Only `[A-Za-z0-9_.]` and `*` allowed
- Disable: Set `OML_SQL_STRICT=0` (not recommended)

## Privacy

### Privacy Types

| Type | Description |
|------|-------------|
| `privacy_ip` | Mask IP addresses |
| `privacy_specify_ip` | Mask specific IPs |
| `privacy_id_card` | Mask ID card numbers |
| `privacy_mobile` | Mask phone numbers |
| `privacy_mail` | Mask email addresses |
| `privacy_domain` | Mask domain names |
| `privacy_specify_name` | Mask specific names |
| `privacy_specify_domain` | Mask specific domains |
| `privacy_specify_address` | Mask addresses |
| `privacy_specify_company` | Mask company names |
| `privacy_keymsg` | Mask sensitive messages |

### Usage
```oml
---
src_ip : privacy_ip
dst_ip : privacy_ip
pos_sn : privacy_keymsg
user_email : privacy_mail
phone : privacy_mobile
```

## Examples

### Simple Pass-Through
```oml
name : nginx_access
rule : /nginx/*
---
* : auto = take() ;
```

### Field Transformation
```oml
name : web_logs
rule : /nginx/*
---
# Timestamp conversion
event_time : time = read(timestamp) | to_timestamp_zone(0,ms) ;

# URL extraction
request_path = read(http_request) | url_get(path) ;
query_string = read(http_request) | url_get(params) ;

# Object aggregation
summary : obj = object {
  ip : ip = read(client_ip),
  ts : digit = read(event_time),
  path : chars = read(request_path),
  status : digit = read(http_status),
  bytes : digit = read(body_bytes)
};

# Pass through remaining fields
* : auto = take() ;
```

### Conditional Routing
```oml
name : route_by_status
rule : /app/*
---
# Route based on status code
status_class = match read(status) {
  in (digit(200), digit(201), digit(204)) => chars(success),
  in (digit(300), digit(301), digit(302)) => chars(redirect),
  in (digit(400), digit(404), digit(403)) => chars(client_error),
  in (digit(500), digit(502), digit(503)) => chars(server_error),
  _ => chars(unknown) ;
};

# All other fields
* : auto = take() ;
```

### Enrichment with SQL
```oml
name : enrich_geo
rule : /firewall/*
---
# GeoIP lookup
country, city = select country, city from geoip
  where ip_start_int <= ip4_int(read(src_ip))
    and ip_end_int   >= ip4_int(read(src_ip)) ;

# Threat intelligence lookup
is_threat : bool = select exists from threats
  where ip = read(dst_ip) ;

# Pass through
* : auto = take() ;
```

### Privacy Masking
```oml
name : sensitive_logs
rule : /auth/*
---
# Extract non-sensitive fields
event_time : time = read(ts) | to_timestamp_zone(0,ms) ;
auth_method : chars = read(method) ;
success : bool = read(status) ;

# Pass through (privacy section handles masking)
* : auto = take() ;

---
# Privacy masking
user_ip : privacy_ip
user_email : privacy_mail
phone : privacy_mobile
```

### Complex Transformation
```oml
name : network_analysis
rule : /netflow/*
---
# Parse network data
src : obj = object {
  ip : ip = read(src_ip),
  port : digit = read(src_port)
};

dst : obj = object {
  ip : ip = read(dst_ip),
  port : digit = read(dst_port)
};

# Calculate duration
duration_ms : digit = read(end_time) - read(start_time) ;

# Classify by port
service = match read(dst_port) {
  in (digit(80), digit(8080)) => chars(http),
  in (digit(443)) => chars(https),
  in (digit(22)) => chars(ssh),
  in (digit(3306)) => chars(mysql),
  _ => chars(unknown) ;
};

# Collect all ports
all_ports : array = collect read(keys:[src_port,dst_port]) ;

# Add timestamp
event_time : time = read(start_time) | to_timestamp_zone(0,ms) ;
```
