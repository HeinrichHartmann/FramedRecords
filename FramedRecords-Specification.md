# YAML Framed Records

**Version:** 0.1.0-draft
**Status:** Working Draft

## Abstract

YAML Framed Records is a generic file format for storing sequences of **framed records**. Each record consists of a structured **frame** (header) followed by an arbitrary **body** (payload). The format defaults to YAML for frames and treats bodies as binary-safe byte sequences.

Key features:

- **Familiar**: Uses the same `---` delimiter syntax as Jekyll/Hugo style fontmatter + markdown post
- **Human-readable**: YAML frames are easy to read and edit
- **Appendable**: Records can be appended without rewriting the file
- **Binary-safe**: Binary body foramts are supported
- **Delimiter-safe**: Leveled delimiters prevent collision with body content

## 1. Structure

A file contains zero or more **records**. Each record has:

1. **Opening delimiter** — marks the start of a record
2. **Frame** — structured metadata (YAML by default)
3. **Body delimiter** — separates frame from body
4. **Body** — arbitrary content (text or binary)

```
┌─────────────────────────┐
│ ---                     │  ← opening delimiter
│ key: value              │  ← frame (YAML)
│ ---                     │  ← body delimiter
│ body content...         │  ← body (bytes)
├─────────────────────────┤
│ ---                     │
│ key: value              │
│ ---                     │
│ body content...         │
├─────────────────────────┤
│ ---                     │
│ ...                     │
```

## 2. Delimiters

### 2.1 Basic Delimiter

Three hyphens on their own line:

```
---
```

### 2.2 Extended Delimiters

When body content contains `---`, use a **extended delimiter** by appending arbitrary characters from `[=+-]`:

```
---
---=
---==
---+=
---===
```

A record's opening and body delimiters must use the same symbols. 
The body extends until a line with the exact same delimiter is found.

### 2.3 Example: Embedding Markdown with Frontmatter

```
---
title: How to use frontmatter
---
Here's a markdown file with its own frontmatter:

---
title: Nested document
author: Someone
---=+=

This content contains --- delimiters but they're
safely embedded because we opened with ---=.

---=+=
title: Next record
---
Back to normal. No collisions here.
---
```

## 3. Frame Format

### 3.1 Default: YAML

Frames are parsed as YAML by default. This provides:
- Familiar syntax (Jekyll, Hugo, Obsidian)
- Rich data types (strings, numbers, lists, objects)
- Human readability and editability

```yaml
---
from: alice@example.com
to: bob@example.com
subject: Meeting tomorrow
tags:
  - work
  - urgent
---
```

### 3.2 Alternative Formats

## 4. Body

### 4.1 Text Bodies (Scan Mode)

By default, bodies are UTF-8 text. The parser scans line-by-line until finding a matching delimiter.

```
---
title: Simple note
---
This is plain text content.
Multiple lines are fine.
```

### 4.2 Binary Bodies (Seek Mode)

For binary content or bodies containing delimiters, use `@meta.content-length`:

```yaml
---
@meta:
  content-length: 2048
filename: image.png
---
<2048 bytes read directly, no delimiter scanning>
---
```

Seek mode:
- Reads exactly `content-length` bytes
- Allows arbitrary binary data
- Enables efficient random access
- Required when body may contain delimiter sequences

## 5. Reserved Metadata: `@meta`

The `@meta` key is reserved for format-level metadata and is **not** passed to applications as a frame field.

### 5.1 Defined Fields

| Field | Type | Description |
|-------|------|-------------|
| `content-length` | int | Body size in bytes (enables seek mode) |
| `checksum` | string | `algorithm:hex` body integrity check |
| `encoding` | string | Body encoding: `utf-8` (default), `binary`, `base64` |
| `frame-format` | string | Frame format: `yaml` (default), `json`, `toml` |
| `timestamp` | string | ISO 8601 record creation time |

### 5.2 Checksums

Format: `algorithm:hexvalue`

```yaml
@meta:
  checksum: sha256:e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
```

Supported: `sha256` (recommended), `sha1`, `md5`, `crc32`

## 6. File Extensions

The file extension reflects the **body content type**:

| Extension | Body Type | Example Use |
|-----------|-----------|-------------|
| `.md` | Markdown | Email drafts, documents |
| `.txt` | Plain text | Notes, logs |
| `.log` | Log entries | Application logs |
| `.json` | JSON data | Data records |

A single-record file is identical to standard frontmatter format, ensuring compatibility with existing tools.

## 7. Grammar (ABNF)

```abnf
file        = *record

record      = open-delim frame body-delim body

open-delim  = "---" [level] LF
body-delim  = "---" [level] LF
level       = 1*( "=" / "+" / "-" )

frame       = *( line )          ; parsed as YAML
body        = *OCTET             ; until next delimiter or EOF

LF          = %x0A
```

## 8. Parsing Algorithm

```
function parse(stream):
    records = []

    while not EOF:
        # 1. Read opening delimiter
        line = readline()
        assert line starts with "---"
        level = line[3:]

        # 2. Read frame until body delimiter
        frame_lines = []
        while True:
            line = readline()
            if line == "---" + level:
                break
            frame_lines.append(line)

        frame = yaml.safe_load(frame_lines)
        meta = frame.pop("@meta", {})

        # 3. Read body
        if "content-length" in meta:
            body = read_bytes(meta["content-length"])
        else:
            body = scan_until_delimiter(level)

        records.append(Record(frame, body, meta))

    return records
```

## 9. Examples

### 9.1 Email Drafts (`drafts.md`)

```
---
from: alice@example.com
to: bob@example.com
subject: Meeting tomorrow
---
Hi Bob,

Are we still on for tomorrow at 3pm?

Alice

---
from: alice@example.com
to: team@example.com
subject: Project update
---
Team,

Quick status update on the project...
```

### 9.2 Structured Logs (`app.log`)

```
---
@meta:
  timestamp: 2024-01-15T10:30:00.123Z
level: INFO
service: api
---
Server started on port 8080

---
@meta:
  timestamp: 2024-01-15T10:30:05.456Z
level: ERROR
service: api
trace_id: abc-123
---
Connection refused: database unavailable

Stack trace:
  at db.connect (db.py:45)
  at api.handle (api.py:120)
```

### 9.3 Binary Attachments

```
---
@meta:
  content-length: 1024
  checksum: sha256:abc123...
  encoding: binary
filename: photo.jpg
content-type: image/jpeg
---
<1024 bytes of JPEG data>
---
@meta:
  content-length: 512
filename: document.pdf
---
<512 bytes of PDF data>
```

## 10. Appending Records

To append a new record:

1. Seek to end of file
2. Write newline if file doesn't end with one
3. Write opening delimiter
4. Write frame (YAML)
5. Write body delimiter
6. Write body

For crash safety, implementations should use atomic operations or write to a temporary file first.

## 11. Security Considerations

### 11.1 YAML Safety

Always use safe YAML loading (`yaml.safe_load()`) to prevent code execution from malicious frames.

### 11.2 Size Limits

Implementations should enforce limits:
- Maximum frame size (e.g., 1 MB)
- Maximum body size (e.g., 100 MB)
- Maximum records per file
- Maximum delimiter level length

### 11.3 Path Traversal

Sanitize frame values like `filename` before filesystem operations.

## 12. Comparison

| Feature | Framed Records | YAML Multi-Doc | MIME Multipart | JSON Lines |
|---------|---------------|----------------|----------------|------------|
| Appendable | Yes | Yes | No | Yes |
| Binary bodies | Yes | No | Yes | Base64 |
| Human readable | Yes | Yes | Partial | Yes |
| Delimiter collision | Leveled | None | Boundary | N/A |
| Random access | With length | No | No | Yes |
| Familiar syntax | Jekyll-like | YAML | RFC 822 | JSON |

## 13. Prior Art

- **Jekyll/Hugo frontmatter**: Same `---` delimiters, YAML syntax
- **YAML multi-document**: Similar structure, but no arbitrary body content
- **MIME multipart**: Framed structure, but complex boundary handling
- **Lua long brackets**: Inspiration for leveled delimiters (`[=[...]=]`)
- **HTTP chunked encoding**: Length-prefixed content model
- **RecordIO**: Binary framed record format

---

*This specification is a working draft and subject to change.*
