# CS 306 - Introduction to IT Security (Java)

Message authentication code (MAC) assignment: build a CBC-MAC on top of AES using the provided `MacSkeleton`.

## How to run

```bash
javac *.java
java Main                      # MAC the sample message and verify it
java Main "message" "key" <hex tag>
```

## Projects

| Project | Changes | Checked |
|---|---|---|
| Mac.java | 4 fixes | Valid tags verify; a changed message or the all-zero tag is rejected (the original accepted the zero tag for any message). |

## Changes in detail

The original code and structure were kept; each item below says what was wrong and what was done.

### Mac.java - CBC-MAC

`mac()` produces a tag for a message; `verify()` checks a tag.

- **Security bug:** `mac()` returned a freshly allocated, never-written array, so every tag was all zeros. Any message verified against the all-zero tag. It now returns the final CBC block.
- Plain CBC-MAC is only secure for fixed-length messages (tags for two messages let an attacker forge one for their concatenation). The message length is now prepended as the first block.
- Encryption errors were printed and ignored, giving a partial tag; they now throw.
- `verify` uses a constant-time comparison (`MessageDigest.isEqual`).

*Checked:* Valid tags verify; a changed message or the all-zero tag is rejected (the original accepted the zero tag for any message).
