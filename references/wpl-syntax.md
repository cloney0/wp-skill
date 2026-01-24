# WPL (Warp Parse Language) Syntax Reference

## Contents
- [Structure](#structure)
- [Data Types](#data-types)
- [Field Syntax](#field-syntax)
- [Group Semantics](#group-semantics)
- [Separators](#separators)
- [Field Functions](#field-functions)
- [Annotations](#annotations)
- [Plugins](#plugins)

## Structure

```wpl
package <name> {
  rule <rule_name> {
    [<preproc_pipe>]
    (<fields>)[length][sep]
  }
}
```

**Components:**
- `package`: Namespace for rules (e.g., `/nginx/`, `/app/auth/`)
- `rule`: Rule name, can include path separators
- `preproc_pipe`: Optional preprocessing pipeline
- `fields`: Field definitions to extract
- `length`: Max fields to match (e.g., `[3]`, `[*]`)
- `sep`: Group-level separator

## Data Types

### Basic Types
| Type | Description | Example |
|------|-------------|---------|
| `bool` | Boolean value | `true`, `false` |
| `chars` | Text string | `hello world` |
| `digit` | Integer number | `123`, `-456` |
| `float` | Floating point | `3.14`, `-0.5` |
| `_` | Skip/ignore | - |
| `sn` | Signed number | `+100`, `-50` |

### Time Types
| Type | Description | Example |
|------|-------------|---------|
| `time` | Generic time | Custom format |
| `time_iso` | ISO 8601 | `2024-01-15T10:30:00Z` |
| `time_3339` | RFC 3339 | `2024-01-15 10:30:00+08:00` |
| `time_2822` | RFC 2822 | `Mon, 15 Jan 2024 10:30:00 GMT` |
| `time/clf` | Common Log Format | `15/Jan/2024:10:30:00 +0000` |
| `time_timestamp` | Unix timestamp | `1705315800` |

### Network Types
| Type | Description | Example |
|------|-------------|---------|
| `ip` | IP address (v4/v6) | `192.168.1.1`, `::1` |
| `ip_net` | IP with CIDR | `192.168.1.0/24` |
| `port` | Port number | `80`, `443` |

### HTTP Types
| Type | Description | Example |
|------|-------------|---------|
| `http/request` | HTTP request line | `GET /path HTTP/1.1` |
| `http/status` | Status code | `200`, `404` |
| `http/agent` | User-Agent header | `Mozilla/5.0...` |
| `http/method` | HTTP method | `GET`, `POST` |

### Structured Types
| Type | Description | Usage |
|------|-------------|-------|
| `kv` / `kvarr` | Key-Value pairs | `kv(key@field)`, `kvarr(key@field)` |
| `json` | JSON object | `json(chars@msg)` |
| `exact_json` | Strict JSON | Validates structure |
| `array[/subtype]` | JSON array | `array/digit`, `array/ip` |
| `array` | Generic array | `array` for any array type |
| `obj` | Object structure | Nested object |
| `base64` | Base64 field | `base64@field` |

### JSON Path Syntax
Access nested JSON fields using path notation:

```wpl
# Simple field
json(chars@message)

# Nested path with dot notation
json(chars@data/nested/value)

# Array index access
json(chars@items/[0]/name)

# Deep nested path
json(chars@obj/[0]/one/two)

# Multiple paths
json(
    chars@msg,
    chars@access_ip,
    chars@update_time,
    chars@attack_result,
    chars@ip,
    base64@packet_data | (symbol(user:), chars:user_name)
)
```

### Other Types
| Type | Description |
|------|-------------|
| `hex` | Hexadecimal string |
| `base64` | Base64 encoded |
| `symbol` | Exact literal match |
| `peek_symbol` | Lookahead match |
| `proto_text` | Protocol buffer text |
| `id_card` | ID card number |
| `mobile_phone` | Phone number |
| `auto` | Auto-detect type |

## Field Syntax

```
[repeat] DataType [(subfields)] [:name] [[length]] [format] [sep] [| pipe]
```

### Repeat
```wpl
3*ip         # Match 3 IPs
*chars       # Match unlimited chars
```

### Naming
```wpl
ip:src_ip         # Name the field
digit:status_code # Name for OML reference
```

### Length Limit
```wpl
chars[100]:msg    # Max 100 chars
digit[10]:id      # Max 10 digits
```

### Format

**Scope delimiters:**
```wpl
time<[,]>         # Match content within [ ]
chars<{,}>        # Match content within { }
```

**Quotes:**
```wpl
chars"            # Quoted string (both ends)
http/request"     # Match quoted request
```

**Count:**
```wpl
2*_               # Skip exactly 2 fields (repeat `_`)
5*_               # Skip exactly 5 fields (repeat `_`)
```

### Separator
```wpl
digit\,           # Comma separator
ip\|              # Pipe separator
chars\|\|         # Double pipe
chars\s           # Space
chars\0           # Read to end of line
```

## Field Order Requirements

**WPL parsing rules MUST strictly follow the original log field order.**

### Why Must Fields Be in Order?

WPL uses **sequential parsing** mechanism:
- Parser matches fields from left to right, one by one
- After a field matches successfully, the next field starts matching from the end position of the previous match
- Incorrect field order causes parsing failures or incorrect data extraction

### Correct Example

```wpl
# Log: 192.168.1.1 [2024-01-15] GET /path 200
rule correct {
  (ip, time<[ ]>, chars, chars", digit)  # ✅ Follows original order
}
```

### Incorrect Example

```wpl
# Log: 192.168.1.1 [2024-01-15] GET /path 200
rule wrong {
  (time<[ ]>, ip, chars, chars", digit)  # ❌ Wrong order, parsing fails
}
```

### Special Cases

| Group Type | Order Behavior |
|------------|----------------|
| `seq` (default) | All fields must match in order |
| `alt` | Try alternatives in order; first success stops |
| `opt` | Optional field, but still defined in original order |
| `some_of` | Match as many as possible in defined order |
| `kv()` | Sub-fields extracted in definition order |
| `json()` | Fields extracted in definition order |

## Group Semantics

### seq (default)
Match all fields in order; any failure fails the group.
```wpl
(ip, time, digit)     # All must match
```

### alt (alternative)
Try fields in order; first success stops.
```wpl
alt(ip, chars)        # Try IP, then text
```

### opt (optional)
Try first field once; failure doesn't error.
```wpl
opt(ip:proxy_ip)      # May not exist
```

### some_of
Match as many fields as possible.
```wpl
some_of(ip, digit)    # Match any combination
```

### Compatibility Note (No Nested Groups)

Some WPL deployments treat `()` as `seq()` but **do not allow embedding group operators like `alt()` / `opt()` inside `seq()`**. In that case:

- Prefer strict `seq` rules with only flat fields inside `()`.
- For polymorphic fields (e.g. digit-or-dash), parse as `chars` and normalize later in OML.
- If you must model alternatives in WPL, split into multiple `rule`s (one per variant) and map them to the same OML model.

## Separators

### Priority (high to low)
1. **Field-level** (priority 3): `digit\,` - Overrides
2. **Group-level** (priority 2): `(ip, digit)\,` - Default
3. **Inherited** (priority 1): From context or space

### Special Values
- `\s` = space
- `\0` or `0` = read to end of line

### Examples
```wpl
# Field-level overrides group-level
(ip, chars\,, digit)      # chars uses comma, others use space

# Group-level separator
(ip, digit)\|             # Both fields use pipe
```

## Field Functions (Pipe)

WPL has two levels of pipe operations:

### Preprocessing Pipe (Line-level)
- **Syntax:** `|step1|step2|`
- **Scope:** Entire raw input
- **Timing:** Before field parsing
- **Use case:** Decode entire line before extracting fields

```wpl
|decode/base64|
(json(chars@user))
```

### Field-level Pipe
- **Syntax:** `|function1()| |function2()|`
- **Scope:** Parsed field set
- **Timing:** After field parsing
- **Use case:** Validate or transform specific fields

```wpl
(json |f_has(status) |f_digit_in(status, [200, 201]))
```

### Sub-Parsing
Parse a field into sub-fields after extraction.

**HTTP request line sub-parsing:**
```wpl
chars:request_line" | (http/method:request_method, chars:request_url, chars:request_protocol)
```

**Base64 decode then parse:**
```wpl
base64@packet_data | (
    symbol(user:),
    chars:user_name,
    symbol(password:),
    chars:password
)
```

**Array element parsing:**
```wpl
chars:array_raw | (array/chars:array_vals)
chars:array_raw | (array/digit:num_vals)
chars:array_raw | (array/ip:ip_vals)
```

### Field Validation Functions

#### Field Set Operations (f_ prefix)

Check fields directly without taking them first:

```wpl
# Check if field exists
(json |f_has(status))

# Check field equals string
(json |f_chars_has(status, success))

# Check field not equals string
(json |f_chars_not_has(level, error))

# Check field in string list
(json |f_chars_in(method, [GET, POST]))

# Check field equals number
(json |f_digit_has(code, 200))

# Check field in number list
(json |f_digit_in(status, [200, 201]))

# Check IP in list
(json |f_ip_in(client_ip, [127.0.0.1]))
```

#### Active Field Operations

Use `take()` to select active field, then validate:

```wpl
# Check if active field exists
(json(chars@name) |take(name) |has())

# Check active field equals string
(json(chars@status) |take(status) |chars_has(success))

# Check active field not equals string
(json(chars@level) |take(level) |chars_not_has(error))

# Check active field in list
(json(chars@method) |take(method) |chars_in([GET, POST]))

# Check active field equals number
(json(digit@code) |take(code) |digit_has(200))

# Check active field in number list
(json(digit@status) |take(status) |digit_in([200, 201]))

# Check active IP in list
(json(ip@client_ip) |take(client_ip) |ip_in([127.0.0.1]))
```

### Conversion Functions

```wpl
# JSON unescape active field
json(chars@message) |take(message) |json_unescape()

# Base64 decode active field
json(chars@payload) |take(payload) |base64_decode()
```

### Selector Functions

```wpl
# Take specified field as active
(json |take(name) |chars_has(admin))

# Take last field as active
(json(chars@a, chars@b, chars@c) |last() |chars_has(value))
```

## Annotations

```wpl
#[tag(sys:"ids"), copy_raw(name:"raw_payload")]
package test {
  #[tag(t3:"sub")]
  rule x { (digit,time) }
}
```

**Supported values:**
- Quoted strings: `#[tag(desc:"中文 标记")]`
- Raw strings: `#[tag(path:r#"C:\Path"#)]`

## Subfields

Used with `kv`, `json`, `array` types.

```wpl
kv(
  time@access_time,
  ip@sip,
  opt(digit)@dns_type
)
```

**Syntax:**
- `( <sub_field> [, <sub_field>]* )`
- Default key: `*` (wildcard)
- Explicit key: `@ref/path`
- Optional: `opt(DataType)`

## Preprocessing Pipe

Executes before field parsing on entire input.

```wpl
|decode/base64|unquote/unescape|
```

**Built-in steps:**
- `decode/base64` - Base64 decode entire line
- `decode/hex` - Hex decode entire line
- `unquote/unescape` - Remove quotes and unescape
- `plg_pipe/<name>` - Custom preprocessing extension

**Examples:**

```wpl
# Base64 decode before parsing
rule base64_log {
  |decode/base64|
  (json(chars@user, digit@code))
}

# Hex decode
rule hex_log {
  |decode/hex|
  (chars:data)
}

# Multiple steps
rule multi_preproc {
  |decode/base64|unquote/unescape|
  (json(chars@path))
}

# Custom plugin
rule custom_preproc {
  |plg_pipe/dayu|
  (json(_@_origin, _@payload/packet_data))
}
```

## Plugins

External implementation via registered plugins.

```wpl
rule test_plugin {
  plg_pipe(id: dayu) {
    (json(_@_origin,_@payload/packet_data))
  }
}
```

## Examples

### Nginx Access Log
```wpl
package /nginx/ {
  rule access {
    (
	      ip:client_ip,
	      2*_,
	      time/clf:timestamp<[,]>,
      http/request",
      http/status,
      digit:body_bytes,
      chars",
      http/agent"
    )
  }
}
```

### Nginx with Field Validation
```wpl
package /nginx/ {
  rule access_validated {
    (
	      ip:client_ip,
	      2*_,
	      time/clf:timestamp<[,]>,
      http/request",
      http/status,
      digit:body_bytes,
      chars",
      http/agent"
    )
    |f_has(client_ip)
    |f_digit_in(http_status, [200, 201, 204])
  }
}
```

### Key-Value Log
```wpl
package /app/ {
  rule kv_log {
    kv(
      time@timestamp,
      ip@src,
      digit@code,
      chars@msg
    )
  }
}
```

### JSON Payload
```wpl
package /api/ {
  rule json_log {
    json(
      chars@message,
      ip@src_ip,
      array/digit@ports,
      kv(data@nested)@metadata
    )
  }
}
```

### Complex Log with Alternatives
```wpl
package /mixed/ {
  # Compatibility-friendly: split into multiple rules (no nested group operators)
  rule flexible_code {
    (ip:src, digit:code, time_iso:ts)
  }
  rule flexible_error {
    (ip:src, chars:error, time_iso:ts)
  }
}
```

### Base64 Encoded Log
```wpl
package /encoded/ {
  rule base64_json {
    |decode/base64|
    json(chars@user, digit@code)
  }
}
```

### JSON Path with Nested Access
```wpl
package /nested/ {
  rule deep_json {
    json(
      chars@user/name,
      digit@user/age,
      chars@items/[0]/id,
      chars@data/nested/value
    )
  }
}
```

### AWS ALB Access Log
```wpl
package /aws/alb/ {
  rule access {
    (
      chars:log_type,
      time_3339:timestamp,
      chars:elb,
      chars:client_host,
      chars:target_host,
      float:request_processing_time,
      float:target_processing_time,
      float:response_processing_time,
      chars:elb_status_code,
      chars:target_status_code,
      digit:received_bytes,
      digit:sent_bytes,
      chars:request_line" | (http/method:request_method, chars:request_url, chars:request_protocol),
      chars:user_agent",
      chars:ssl_cipher",
      chars:ssl_protocol",
      chars:target_group_arn,
      chars:trace_id",
      chars:domain",
      chars:chosen_cert_arn",
      chars:matched_rule_priority,
      time_3339:request_creation_time,
      chars:actions_executed",
      chars:redirect_url",
      chars:error_reason",
      chars:target_port_list",
      chars:target_status_code_list",
      chars:classification",
      chars:classification_reason",
      chars:traceability_id
    )
  }
}
```
