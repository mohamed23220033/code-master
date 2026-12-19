# Before / After examples

Real patterns Code Master improves — and the *why* behind each change.

## 1. Guard clauses & consistent returns (Python)

**Before**

```python
def process(data):
    if data:
        if len(data) > 0:
            r = []
            for x in data:
                if x != None:
                    if x > 0:
                        r.append(x * 2)
            return r
    return None
```

**After**

```python
def process(data: list[int]) -> list[int]:
    """Double the positive numbers in *data*."""
    if not data:
        return []
    return [x * 2 for x in data if x is not None and x > 0]
```

**Why:** early return replaces 4 levels of nesting; the function always
returns a list (no surprise `None` for callers to handle); `is not None`
is the Python idiom; the comprehension states intent directly.

## 2. Don't swallow errors (Python)

**Before**

```python
try:
    save(user)
except:
    pass
```

**After**

```python
try:
    save(user)
except DatabaseError:
    logger.exception("Failed to save user %s", user.id)
    raise
```

**Why:** silent failures hide data loss. Catch the specific error, log
with context, and re-raise so the caller can decide how to recover.

## 3. Validate at the boundary (JavaScript/TypeScript)

**Before**

```typescript
app.post("/users", (req, res) => {
  db.insert(req.body);
  res.send("ok");
});
```

**After**

```typescript
app.post("/users", (req, res) => {
  const { name, email } = req.body ?? {};
  if (!name || !email?.includes("@")) {
    return res.status(400).json({ error: "name and a valid email are required" });
  }
  db.insert({ name, email });
  res.status(201).send("ok");
});
```

**Why:** never trust request bodies — pick the fields you need, validate
them, and return a proper error status. This also stops mass-assignment
(e.g. a client sending `{ "isAdmin": true }`).

## 4. Extract the third copy (any language)

Two similar blocks are fine. When the same logic appears a third time,
extract it — but only then. Premature abstraction makes code *harder*
to change, not easier.

---

Want to add an example? See [CONTRIBUTING.md](../CONTRIBUTING.md).
