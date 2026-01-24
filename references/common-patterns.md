# Common Log Patterns

## Contents
- [Nginx/Apache Access Logs](#nginxapache-access-logs)
- [Syslog](#syslog)
- [Key-Value Logs](#key-value-logs)
- [JSON Logs](#json-logs)
- [Application Logs](#application-logs)
- [Network/Firewall Logs](#networkfirewall-logs)
- [Database Logs](#database-logs)

## Nginx/Apache Access Logs

### Standard Combined Format

**Input:**
```
127.0.0.1 - - [10/Oct/2023:13:55:36 +0000] "GET /api/users HTTP/1.1" 200 1234 "-" "Mozilla/5.0"
```

**WPL:**
```wpl
package /web/ {
  rule combined {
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

**OML:**
```oml
name : web_access
rule : /web/*
---
event_time : time = read(timestamp) | Time::to_ts_zone(0, ms) ;
# For HTTP request lines, use WPL sub-parsing instead of url() in OML
# The http_request field is extracted in WPL, use it directly or parse in WPL
summary : obj = object {
  ip : ip = read(client_ip),
  ts : digit = read(event_time),
  request : chars = read(http_request),
  status : digit = read(http_status),
  bytes : digit = read(body_bytes)
};
```

**Note**: To extract HTTP method, path, and version separately, use WPL sub-parsing:
```wpl
http/request:http_request" | (http/method:method, chars:path, chars:version)
```

### Nginx with Custom Format

**Input:**
```
192.168.1.100 - user1 [10/Oct/2023:14:30:00 +0800] "POST /api/login HTTP/1.1" 200 532 0.003
```

**WPL:**
```wpl
package /nginx/custom/ {
  rule access {
    (
      ip:client_ip,
      _,
      chars:user_id,
      time/clf:timestamp<[,]>,
      http/request",
      http/status,
      digit:body_bytes,
      float:request_time
    )
  }
}
```

**OML:**
```oml
name : nginx_custom
rule : /nginx/custom/*
---
event_time : time = read(timestamp) | Time::to_ts_zone(8,ms) ;
* : auto = take() ;
```

## Syslog

### RFC 3164 Syslog

**Input:**
```
Oct 11 22:14:15 server01 sshd[1234]: Failed password for root from 192.168.1.50 port 22 ssh2
```

**WPL:**
```wpl
package /syslog/ {
  rule rfc3164 {
    (
      time_2822:timestamp,
      chars:hostname,
      chars:program,
      chars<[\[\]]>:process_id,
      chars:message
    )
  }
}
```

**OML:**
```oml
name : syslog
rule : /syslog/*
---
event_time : time = read(timestamp) | Time::to_ts_zone(0,ms) ;
process : obj = object {
  name : chars = read(program),
  pid : digit = read(process_id)
};
host : obj = object {
  name : chars = read(hostname)
};
```

### RFC 5424 Syslog

**Input:**
```
<34>1 2003-10-11T22:14:15.003Z server01 sshd 1234 ID47 [exampleSDID@32473 iut="3" eventSource="Application"] Failed password
```

**WPL:**
```wpl
package /syslog/ {
  rule rfc5424 {
    (
      digit<[\[\]]>:priority,
      digit:version,
      time_3339:timestamp,
      chars:hostname,
      chars:app_name,
      chars:proc_id,
      chars:msg_id,
      chars<[\[\]]>:structured_data,
      chars:message
    )
  }
}
```

## Key-Value Logs

### Space-Separated KV

**Input:**
```
time=2023-10-11T14:30:00Z src=192.168.1.100 dst=10.0.0.50 sport=54321 dport=443 protocol=tcp action=allow
```

**WPL:**
```wpl
package /kv/ {
  rule firewall {
    kv(
      time_iso@timestamp,
      ip@src,
      ip@dst,
      digit@sport,
      digit@dport,
      chars@protocol,
      chars@action
    )
  }
}
```

**OML:**
```oml
name : firewall_kv
rule : /kv/*
---
event_time : time = read(timestamp) | Time::to_ts_zone(0,ms) ;
connection : obj = object {
  src_ip : ip = read(src),
  src_port : digit = read(sport),
  dst_ip : ip = read(dst),
  dst_port : digit = read(dport),
  protocol : chars = read(protocol)
};
action : chars = read(action) ;
```

### Equals-Separated KV

**Input:**
```
level=INFO msg="User logged in" user_id=12345 session=abc-xyz duration=5.2s
```

**WPL:**
```wpl
package /app/ {
  rule app_log {
    kv(
      chars@level,
      chars@msg,
      digit@user_id,
      chars@session,
      chars@duration
    )
  }
}
```

## JSON Logs

### Simple JSON

**Input:**
```
{"timestamp":"2023-10-11T14:30:00Z","level":"INFO","message":"Request processed","user_id":12345,"duration_ms":53}
```

**WPL:**
```wpl
package /json/ {
  rule simple {
    json(
      time_iso@timestamp,
      chars@level,
      chars@message,
      digit@user_id,
      digit@duration_ms
    )
  }
}
```

**OML:**
```oml
name : json_simple
rule : /json/*
---
event_time : time = read(timestamp) | Time::to_ts_zone(0,ms) ;
log : obj = object {
  level : chars = read(level),
  msg : chars = read(message),
  user : digit = read(user_id),
  duration : digit = read(duration_ms)
};
```

### Nested JSON

**Input:**
```
{"time":"2023-10-11T14:30:00Z","source":{"ip":"192.168.1.100","port":54321},"target":{"service":"api","endpoint":"/users"},"status":200}
```

**WPL:**
```wpl
package /json/nested/ {
  rule nested {
    json(
      chars@time,
      obj(source)@src,
      obj(target)@tgt,
      digit@status
    )
  }
}
```

**OML:**
```oml
name : json_nested
rule : /json/nested/*
---
src_data : obj = object {
  ip : ip = read(src/ip),
  port : digit = read(src/port)
};
tgt_data : obj = object {
  service : chars = read(tgt/service),
  endpoint : chars = read(tgt/endpoint)
};
status : digit = read(status) ;
```

### JSON with Arrays

**Input:**
```
{"event":"connection","ips":["192.168.1.100","192.168.1.101"],"ports":[80,443,8080],"count":3}
```

**WPL:**
```wpl
package /json/array/ {
  rule with_array {
    json(
      chars@event,
      array/ip@ips,
      array/digit@ports,
      digit@count
    )
  }
}
```

**OML:**
```oml
name : json_array
rule : /json/array/*
---
event_type : chars = read(event) ;
all_ips : array = collect read(keys:[ips/*]) ;
all_ports : array = collect read(keys:[ports/*]) ;
connection_count : digit = read(count) ;
```

## Application Logs

### Multi-Format Application Log

**Input:**
```
[2023-10-11 14:30:00] INFO UserService.login - User login successful: user_id=12345 ip=192.168.1.100
```

**WPL:**
```wpl
package /app/ {
  rule app_log {
    (
      chars<[\[\]]>:timestamp,
      chars:level,
      chars:class,
      chars:method,
      chars:message,
      kv(
        digit@user_id,
        ip@ip
      )
    )
  }
}
```

**OML:**
```oml
name : application_log
rule : /app/*
---
event_time : time = read(timestamp) | Time::to_ts_zone(0,ms) ;
class_method : chars = fmt("{class}.{method}", @class, @method) ;
user : obj = object {
  id : digit = read(user_id),
  ip : ip = read(ip)
};
* : auto = take() ;
```

### Error Log with Stack Trace

**Input:**
```
[ERROR] 2023-10-11 14:30:00 - Database connection failed: timeout=30s retry=3 error="Connection refused"
```

**WPL:**
```wpl
package /app/error/ {
  rule error_log {
    (
      chars<[\[\]]>:level,
      chars:timestamp,
      chars:error_message,
      kv(
        chars@timeout,
        digit@retry,
        chars@error
      )
    )
  }
}
```

## Network/Firewall Logs

### Cisco Firewall Log

**Input:**
```
Oct 11 14:30:00 firewall01 %ASA-6-302014: Teardown TCP connection 12345 for outside:192.168.1.100/54321 to inside:10.0.0.50/443 duration 0:00:05 bytes 1523
```

**WPL:**
```wpl
package /firewall/cisco/ {
  rule asa {
    (
      time_2822:timestamp,
      chars:hostname,
      chars<[%\[\]]>:facility_severity_mnemonic,
      chars:message,
      chars:action,
      chars:protocol,
      digit:connection_id,
      chars:src_zone,
      chars<[:\/\s]>:src_ip,
      digit:src_port,
      chars:dst_zone,
      chars<[:\/\s]>:dst_ip,
      digit:dst_port,
      chars:duration,
      chars:bytes
    )
  }
}
```

### Suricata IDS Log

**Input (JSON EVE format):**
```
{"timestamp":"2023-10-11T14:30:00.123+00:00","event_type":"alert","src_ip":"192.168.1.100","src_port":54321,"dest_ip":"10.0.0.50","dest_port":443,"proto":"TCP","alert":{"signature":"ET MALWARE Suspicious","severity":1}}
```

**WPL:**
```wpl
package /suricata/ {
  rule eve {
    json(
      time_3339@timestamp,
      chars@event_type,
      ip@src_ip,
      digit@src_port,
      ip@dest_ip,
      digit@dest_port,
      chars@proto,
      obj(alert)@alert
    )
  }
}
```

**OML:**
```oml
name : suricata_eve
rule : /suricata/* ---
event_time : time = read(timestamp) | Time::to_ts_zone(0,ms) ;
alert_info : obj = object {
  signature : chars = read(alert/signature),
  severity : digit = read(alert/severity)
};
network : obj = object {
  src_ip : ip = read(src_ip),
  src_port : digit = read(src_port),
  dst_ip : ip = read(dest_ip),
  dst_port : digit = read(dest_port),
  protocol : chars = read(proto)
};
```

## Database Logs

### MySQL Slow Query Log

**Input:**
```
# Time: 2023-10-11T14:30:00.123456Z
# User@Host: appuser@apphost (appuser) @  [192.168.1.100]
# Query_time: 2.345678  Lock_time: 0.000123 Rows_sent: 100  Rows_examined: 1000000
SET timestamp=1697005800;
SELECT * FROM users WHERE status = 'active';
```

**WPL:**
```wpl
package /mysql/slow/ {
  rule slow_query {
    (
      chars"# Time:",
      time_3339:timestamp,
      chars"# User@Host:",
      chars:user,
      chars"# Query_time:",
      float:query_time,
      chars"Lock_time:",
      float:lock_time,
      chars"Rows_sent:",
      digit:rows_sent,
      chars"Rows_examined:",
      digit:rows_examined,
      chars:sql_query
    )
  }
}
```

**OML:**
```oml
name : mysql_slow
rule : /mysql/slow/* ---
query_time_ms : digit = read(query_time) * 1000 ;
lock_time_ms : digit = read(lock_time) * 1000 ;
performance : obj = object {
  query_time : float = read(query_time),
  lock_time : float = read(lock_time),
  rows_sent : digit = read(rows_sent),
  rows_examined : digit = read(rows_examined)
};
user_info : chars = read(user) ;
sql : chars = read(sql_query) ;
```

### PostgreSQL Log

**Input:**
```
2023-10-11 14:30:00.123 UTC [123] LOG: duration: 1234.567 ms statement: SELECT * FROM users WHERE id = 123;
```

**WPL:**
```wpl
package /postgresql/ {
  rule query_log {
    (
      time_3339:timestamp,
      chars:timezone,
      chars<[\[\]]>:process_id,
      chars:level,
      chars:duration_text,
      float:duration_ms,
      chars"statement:",
      chars:sql_query
    )
  }
}
```
