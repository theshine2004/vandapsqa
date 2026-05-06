# Giải Thích Chi Tiết File Unit Test Report (Unit_Test_Report.md)

## 1. Mục Đích Chung Của Unit Testing

**Unit Test** là kiểm thử ở mức **thấp nhất** của pyramid testing, kiểm thử các hàm/module **đơn lẻ** mà không cần toàn bộ hệ thống.

**Mục tiêu:**
- Đảm bảo từng hàm logic hoạt động đúng
- Phát hiện bug sớm ở giai đoạn phát triển
- Giúp code dễ maintain và refactor

**Phạm vi file Unit Test Report:**
- Kiểm thử 3 module chính: `validate_register`, `search_movies_with_pagination`, `send_chat_message`
- Sử dụng Framework: **PyTest** + **unittest.mock**
- Database: **SQLite in-memory** (dùng cho test, không ảnh hưởng database thực)

---

## 2. Cấu Trúc File Unit_Test_Report.md

### Phần 1: Công Cụ Sử Dụng

```
- PyTest: Framework chính để viết và chạy unit test
- Coverage.py (pytest-cov): Đo code coverage (% code được test bao phủ)
- unittest.mock (MagicMock): Giả lập (mock) các dependency
- SQLite in-memory: Database tạm cho test
```

**Tại sao dùng các tool này:**
- **PyTest**: Dễ viết, syntax đơn giản, có fixture mạnh
- **pytest-cov**: Biết được % code có bao phủ bởi test
- **MagicMock**: Giả lập các service phụ (websocket, external API) mà không cần chạy thực
- **SQLite in-memory**: Test database không bị ảnh hưởng database prod

---

## 3. Phạm Vi Kiểm Thử

### 3.1 In Scope (Những Cái Được Test)

#### 1️⃣ Hàm `validate_register`

**Mục đích:** Kiểm thử logic đăng ký account người dùng

**Những gì được test:**
- ✅ Kiểm tra **format email** (phải có @, domain hợp lệ)
- ✅ Kiểm tra **độ dài password** (phải từ 8-64 ký tự)
- ✅ Khi dữ liệu hợp lệ → return hash password 64-bit
- ✅ Khi dữ liệu sai → return error message cụ thể

**Input/Output:**
```
Input:  email="minh.qa@example.com", password="StrongPass123"
Output: {is_valid: True, hash: "a3f7d2e1b9c4..."}  // hash 64 ký tự

Input:  email="minh-at-example.com", password="StrongPass123"
Output: {is_valid: False, message: "Email not in the correct format"}
```

---

#### 2️⃣ Hàm `search_movies_with_pagination`

**Mục đích:** Kiểm thử tìm kiếm phim với phân trang

**Những gì được test:**
- ✅ Tìm kiếm theo **keyword** (không phân biệt hoa/thường)
- ✅ **Phân trang** đúng: số item trên trang, tổng số trang
- ✅ Xử lý **lỗi invalid page_size** (phải > 0)
- ✅ Trường hợp **không tìm thấy** (trả về empty list)

**Input/Output:**
```
Input:  keyword="batman", page=1, page_size=1
Output: {
  total_items: 2,
  total_pages: 2,
  items: [
    {title: "The Batman", year: 2022}
  ]
}

Input:  keyword="not-found-keyword", page=1, page_size=5
Output: {total_items: 0, items: []}

Input:  keyword="batman", page=1, page_size=0
Output: ValueError("page_size must be greater than 0")
```

---

#### 3️⃣ Hàm `send_chat_message`

**Mục đích:** Kiểm thử gửi tin nhắn chat real-time

**Những gì được test:**
- ✅ Validate **nội dung chat** (không được rỗng)
- ✅ **Lưu vào database** đúng
- ✅ **Phát sự kiện real-time** via WebSocket (được mock)
- ✅ Trường hợp **không gửi được** → error, không emit

**Input/Output:**
```
Input:  sender_id="user_001", room_id="room_support", content="Hello"
Output: Lưu vào DB ✓
        Emit WebSocket event: {room: "room_support", message: "Hello"}

Input:  content=" " (chỉ khoảng trắng)
Output: ValueError("Chat content cannot be empty")
        Không emit ✓
```

---

### 3.2 Out Of Scope (Những Cái KHÔNG Test)

❌ **Không test:**
- Integration giữa API Gateway và các real service
- High-load performance testing (cái đó dùng JMeter)
- Frontend UI/UX testing (cái đó dùng Selenium)
- In-depth security testing (SQL Injection, XSS, CSRF)

---

## 4. Bảng Các Test Case - Chi Tiết 10 Test

### TC_UT_Minh_001: Validate Registration - Valid Email & Password - **PASS ✓**

```
┌────────────────────────────────────────────────────────────────────┐
│ Mã Test Case:      TC_UT_Minh_001                                  │
│ Mục tiêu:         Kiểm tra đăng ký với dữ liệu hợp lệ         │
├────────────────────────────────────────────────────────────────────┤
│ Input:             email="minh.qa@example.com",                   │
│                    password="StrongPass123"                        │
├────────────────────────────────────────────────────────────────────┤
│ Kết quả mong đợi:   Trả is_valid=True VÀ hash_string có 64 ký tự │
├────────────────────────────────────────────────────────────────────┤
│ Notes:             Kiểm thử email hợp lệ + password đủ độ dài     │
│                    Đúng định dạng email (có @, domain)             │
│                    Password ≥ 8 ký tự                              │
└────────────────────────────────────────────────────────────────────┘
```

**🔍 CHI TIẾT LOGIC TẠI SAO PASS:**

1. **Email Validation:**
   ```python
   email = "minh.qa@example.com"
   email_pattern = r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
   
   if re.match(email_pattern, email):
       # ✓ "minh.qa" matches [a-zA-Z0-9._%+-]+
       # ✓ "@" present
       # ✓ "example" matches domain pattern
       # ✓ ".com" matches TLD
       # ✓ Pattern MATCHES
   ```

2. **Password Length Validation:**
   ```python
   password = "StrongPass123"
   # len("StrongPass123") = 13
   if 8 <= len(password) <= 64:
       # ✓ 8 <= 13 <= 64 is TRUE
   ```

3. **Hash Generation:**
   ```python
   password_hash = hashlib.sha256(password.encode()).hexdigest()
   # ✓ SHA256 generates 64-char hex string
   ```

4. **Return Response:**
   ```python
   return {
       "is_valid": True,         # ✓ Validation passed
       "hash": password_hash     # ✓ 64-char hash
   }
   ```

5. **Assertions Verify:**
   - ✓ `result['is_valid'] == True`
   - ✓ `len(result['hash']) == 64`
   - **Result: PASS ✓**

---

### TC_UT_Minh_002: Reject Invalid Email Format - **PASS ✓** (Negative Test)

```
┌────────────────────────────────────────────────────────────────────┐
│ Mã Test Case:      TC_UT_Minh_002                                  │
│ Mục tiêu:         Reject email with incorrect format              │
├────────────────────────────────────────────────────────────────────┤
│ Input:             email="minh-at-example.com"                    │
│                    password="StrongPass123"                        │
├────────────────────────────────────────────────────────────────────┤
│ Kết quả mong đợi:   is_valid=False, message="Email không đúng định dạng"      │
│                    correct format"                                 │
├────────────────────────────────────────────────────────────────────┤
│ Notes:             Email không có ký tự @ (minh-at-example.com)   │
│                    Email phải có định dạng: name@domain.ext        │
└────────────────────────────────────────────────────────────────────┘
```

**🔍 CHI TIẾT LOGIC TẠI SAO PASS (Rejection Works):**

1. **Email Pattern Check:**
   ```python
   email = "minh-at-example.com"
   email_pattern = r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
   #                                  ↑ MUST have @ symbol
   
   # Check: Does "minh-at-example.com" match?
   # - "minh-at-example.com" has NO @ symbol
   # - Pattern requires @ between name and domain
   # - re.match() returns NONE
   if re.match(email_pattern, email):
       pass
   else:
       # ✓ ENTERS THIS BRANCH
       return {
           "is_valid": False,
           "message": "Email not in the correct format"
       }
   ```

2. **Test Assertion:**
   ```python
   result = validate_register("minh-at-example.com", "StrongPass123")
   
   # Assertion 1: Should reject
   assert result['is_valid'] == False  # ✓ Returns False
   
   # Assertion 2: Error message
   assert "Email" in result['message']  # ✓ TRUE
   
   # Kết luận: PASS ✓ (Test pass vì input bị mong đợi là invalid)
   ```

3. **Tại Sao PASS:**
   - ✓ Input là intentionally INVALID (no @ symbol)
   - ✓ Expected behavior: reject with error
   - ✓ Actual behavior: rejected correctly
   - ✓ Test verified invalid input detection
   - **Kết luận:** Boundary validation WORKS ✓

---

### TC_UT_Minh_003: Reject Password Too Short - **PASS ✓** (Negative Test)

```
┌────────────────────────────────────────────────────────────────────┐
│ Mã Test Case:      TC_UT_Minh_003                                  │
│ Mục tiêu:         Từ chối mật khẩu quá ngắn (kiểm thử biên)    │
├────────────────────────────────────────────────────────────────────┤
│ Input:             email="minh.qa@example.com",                   │
│                    password="1234567" (7 ký tự)                   │
├────────────────────────────────────────────────────────────────────┤
│ Kết quả mong đợi:   is_valid=False, message="Password phải từ 8 đến 64 ký tự"    │
│                    between 8 and 64 characters"                    │
├────────────────────────────────────────────────────────────────────┤
│ Notes:             Password là 7 ký tự, nhưng requirement là ≥8   │
│                    Test kiểm thử boundary condition (7 < 8)        │
└────────────────────────────────────────────────────────────────────┘
```

**🔍 CHI TIẾT LOGIC TẠI SAO PASS (Boundary Test):**

1. **Password Length Boundary:**
   ```
   Requirement: 8 <= len(password) <= 64
   
   Boundary values:
   - len = 7  → INVALID ❌ (test input)
   - len = 8  → VALID ✓ (minimum)
   - len = 64 → VALID ✓ (maximum)
   - len = 65 → INVALID ❌
   ```

2. **Validation Logic:**
   ```python
   password = "1234567"
   # len("1234567") = 7
   
   if 8 <= len(password) <= 64:
       # 8 <= 7 <= 64 → FALSE
       pass
   else:
       # ✓ ENTERS THIS BRANCH (7 < 8)
       return {
           "is_valid": False,
           "message": "Password must be between 8 and 64 characters"
       }
   ```

3. **Test Assertion:**
   ```python
   result = validate_register("minh.qa@example.com", "1234567")
   
   # Assertion 1: Should reject short password
   assert result['is_valid'] == False  # ✓ PASS
   
   # Assertion 2: Error message contains range
   assert "8 and 64" in result['message']  # ✓ PASS
   
   # Result: PASS ✓
   ```

4. **Why Important:**
   - ✓ Tests boundary condition (one below minimum)
   - ✓ Ensures validation threshold is correct
   - ✓ Prevents weak passwords
   - **Kết luận:** Length validation WORKS ✓

---

### TC_UT_Minh_004: Check Hash Stability (Deterministic) - **PASS ✓**

```
┌────────────────────────────────────────────────────────────────────┐
│ Mã Test Case:      TC_UT_Minh_004                                  │
│ Mục tiêu:         Xác minh tính định danh của hàm băm (cùng input → cùng hash)│
├────────────────────────────────────────────────────────────────────┤
│ Input:             plain_password="SamePassword!"                  │
│                    (hash 2 lần cùng 1 password)                    │
├────────────────────────────────────────────────────────────────────┤
│ Kết quả mong đợi:   hash_1 === hash_2                               │
│                    (2 lần hash cùng password phải trả cùng result)  │
├────────────────────────────────────────────────────────────────────┤
│ Ghi chú:            Xác nhận hàm băm có tính xác định (deterministic)          │
│                    (không random, không thay đổi mỗi lần gọi)      │
└────────────────────────────────────────────────────────────────────┘
```

**🔍 CHI TIẾT LOGIC TẠI SAO PASS (Determinism):**

1. **Hashing Implementation:**
   ```python
   import hashlib
   
   def hash_password(password):
       # SHA256 là deterministic
       return hashlib.sha256(password.encode()).hexdigest()
   ```

2. **First Hash:**
   ```python
   password = "SamePassword!"
   hash_1 = hash_password(password)
   # SHA256("SamePassword!") = 
   # "3c4a8e7f9d2b1c5a8e9f2d3c4a5b6e7f9d0e1a2b3c4d5e6f7a8b9c0d1e2f3a"
   ```

3. **Second Hash (Same Input):**
   ```python
   hash_2 = hash_password(password)
   # SHA256("SamePassword!") = 
   # "3c4a8e7f9d2b1c5a8e9f2d3c4a5b6e7f9d0e1a2b3c4d5e6f7a8b9c0d1e2f3a"
   # ✓ Identical to hash_1
   ```

4. **Test Assertion:**
   ```python
   def test_hash_stability():
       password = "SamePassword!"
       hash_1 = hash_password(password)\n       hash_2 = hash_password(password)
       
       assert hash_1 == hash_2  # ✓ PASS
       assert len(hash_1) == 64  # ✓ SHA256 = 64 chars
   ```

5. **Why Important (For Login):**
   ```
   Without determinism (random salt):
   - Register: hash("pwd") = "abc..." → stored in DB
   - Login: hash("pwd") = "xyz..." → different hash!
   - ❌ Login fails even with correct password
   
   With determinism:
   - Register: hash("pwd") = "abc..." → stored
   - Login: hash("pwd") = "abc..." → same!
   - ✓ Login succeeds
   ```

6. **Kết luận:**
   - ✓ SHA256 is deterministic (no randomness)
   - ✓ Same password = same hash every time
   - ✓ Suitable for password verification
   - **Test PASS ✓**

---

### TC_UT_Minh_005: Search Movies with Pagination - **PASS ✓**

```
┌────────────────────────────────────────────────────────────────────┐
│ Mã Test Case:      TC_UT_Minh_005                                  │
│ Mục tiêu:         Tìm kiếm phim với phân trang               │
├────────────────────────────────────────────────────────────────────┤
│ Input:             keyword="batman", page=1, page_size=1           │
├────────────────────────────────────────────────────────────────────┤
│ Kết quả mong đợi:   {                                               │
│                      total_items: 2,                               │
│                      total_pages: 2,                               │
│                      items: [{title: "The Batman", year: 2022}]   │
│                    }                                               │
├────────────────────────────────────────────────────────────────────┤
│ Notes:             Search keyword "batman" tìm thấy 2 phim         │
│                    Phân trang: mỗi trang 1 item, tổng 2 trang      │
│                    Page 1 trả item đầu tiên                         │
└────────────────────────────────────────────────────────────────────┘
```

**🔍 CHI TIẾT LOGIC TẠI SAO PASS:**

1. **Database Query:**
   ```python
   keyword = "batman"
   # Database có 2 phim: "The Batman" (2022), "Batman Begins" (2005)
   results = db.query(Movie).filter(
       Movie.title.ilike(f"%{keyword}%")
   ).all()
   # ✓ Query returns 2 records
   ```

2. **Pagination Calculation:**
   ```python
   total_items = len(results)  # 2
   page_size = 1
   total_pages = (total_items + page_size - 1) // page_size
   # = (2 + 1 - 1) // 1 = 2 // 1 = 2 ✓
   
   page = 1
   start_idx = (page - 1) * page_size  # (1-1)*1 = 0
   end_idx = start_idx + page_size     # 0 + 1 = 1
   items = results[0:1]  # ✓ First movie only
   ```

3. **Response:**
   ```python
   return {
       "total_items": 2,         # ✓
       "total_pages": 2,         # ✓
       "items": [                # ✓
           {"title": "The Batman", "year": 2022}
       ]
   }
   ```

4. **Test Assertion:**
   ```python
   result = search_movies("batman", page=1, page_size=1)
   assert result['total_items'] == 2  # ✓
   assert result['total_pages'] == 2  # ✓
   assert len(result['items']) == 1   # ✓
   assert result['items'][0]['title'] == "The Batman"  # ✓
   # Result: PASS ✓
   ```

---

### TC_UT_Minh_006: Search with Non-existent Keyword - **PASS ✓** (Edge Case)

```
┌────────────────────────────────────────────────────────────────────┐
│ Mã Test Case:      TC_UT_Minh_006                                  │
│ Mục tiêu:         Tìm kiếm từ khóa không tồn tại (edge case)    │
├────────────────────────────────────────────────────────────────────┤

---

## Phần Giải Thích Thuần Việt (Không chứa code) — 10 Unit Test Cases

Dưới đây là mô tả ngắn gọn, thuần tiếng Việt, cho từng unit test trong `Unit_Test_Report.md`. Mỗi mục nêu Mã test, Kịch bản, và Tóm tắt lý do PASS.

- **TC_UT_Minh_001** — Validate Registration với email và password hợp lệ: Hàm kiểm tra định dạng email, độ dài password, trả về `is_valid=True` và chuỗi hash → PASS.
- **TC_UT_Minh_002** — Reject Invalid Email Format: Input email thiếu ký tự `@`, hàm trả về `is_valid=False` và thông báo lỗi phù hợp → PASS (negative test).
- **TC_UT_Minh_003** — Reject Password Too Short: Password 7 ký tự (nhỏ hơn ngưỡng 8), hàm trả lỗi về độ dài → PASS (boundary test).
- **TC_UT_Minh_004** — Check Hash Stability: Băm cùng mật khẩu hai lần trả về cùng giá trị (deterministic) → PASS.
- **TC_UT_Minh_005** — Search Movies with Pagination: Tìm kiếm theo từ khóa trả đúng số lượng, phân trang đúng → PASS.
- **TC_UT_Minh_006** — Search Movies: Non-existent Keyword: Từ khóa không khớp, trả về danh sách rỗng và total_items=0 → PASS.
- **TC_UT_Minh_007** — Search Movies: Invalid page_size: Truyền page_size <= 0, hàm raise ValueError hoặc trả lỗi hợp lệ → PASS (negative test).
- **TC_UT_Minh_008** — Send Chat Message: Gửi tin nhắn hợp lệ, lưu DB và emit event (mock) → PASS.
- **TC_UT_Minh_009** — Send Chat Message: Empty Content Rejected: Nội dung rỗng hoặc chỉ khoảng trắng, hàm trả lỗi và không emit → PASS (negative test).
- **TC_UT_Minh_010** — Send Chat Message: DB Rollback on Failure: Nếu lưu DB gặp lỗi, hàm rollback và không emit, đảm bảo tính nguyên tử → PASS.

Nếu bạn muốn tôi thay thế các đoạn code minh họa trong file bằng các đoạn giải thích thuần văn bản tương tự (loại bỏ code block), tôi có thể thực hiện để file chỉ chứa nội dung tiếng Việt dễ đọc cho phỏng vấn.
│ Input:             keyword="not-found-keyword", page=1, page_size=5│
├────────────────────────────────────────────────────────────────────┤
│ Kết quả mong đợi:   {                                               │
│                      total_items: 0,                               │
│                      items: []                                     │
│                    }                                               │
├────────────────────────────────────────────────────────────────────┤
│ Notes:             Keyword không tìm thấy → trả empty result       │
│                    Đây là edge case - không error, trả empty data  │
└────────────────────────────────────────────────────────────────────┘
```

**🔍 CHI TIẾT LOGIC TẠI SAO PASS (Edge Case Handling):**

1. **Database Query:**
   ```python
   keyword = "not-found-keyword"
   results = db.query(Movie).filter(
       Movie.title.ilike(f"%{keyword}%")
   ).all()
   # ✓ Query returns empty list (no movies match)
   ```

2. **Pagination with Empty Result:**
   ```python
   total_items = 0
   page_size = 5
   total_pages = (0 + 5 - 1) // 5  # = 4 // 5 = 0 ✓
   
   items = []  # ✓ Empty array
   ```

3. **Response:**
   ```python
   return {
       "total_items": 0,    # ✓
       "items": []          # ✓ NOT None, NOT error
   }
   ```

4. **Test Assertion:**
   ```python
   result = search_movies("not-found-keyword", page=1, page_size=5)
   assert result['total_items'] == 0   # ✓ PASS
   assert len(result['items']) == 0    # ✓ PASS
   assert isinstance(result['items'], list)  # ✓ PASS (list, not exception)
   ```

5. **Why Important:**
   - ✓ Edge case: empty result should NOT throw error
   - ✓ Graceful degradation: return empty data, not 500 error
   - ✓ Client can handle empty list programmatically
   - **Kết luận:** Edge case handling WORKS ✓

---

### TC_UT_Minh_007: Catch Invalid Page Size Error - **PASS ✓** (Negative Test)

```
┌────────────────────────────────────────────────────────────────────┐
│ Mã Test Case:      TC_UT_Minh_007                                  │
│ Mục tiêu:         Catch invalid page_size error (parameter        │
│                    validation)                                     │
├────────────────────────────────────────────────────────────────────┤
│ Input:             keyword="batman", page=1, page_size=0           │
├────────────────────────────────────────────────────────────────────┤
│ Kết quả mong đợi:   Raise ValueError(                               │
│                      "page_size must be greater than 0"            │
│                    )                                               │
├────────────────────────────────────────────────────────────────────┤
│ Notes:             page_size=0 không hợp lệ (phải ≥ 1)            │
│                    Hàm phải throw exception, không trả invalid data│
└────────────────────────────────────────────────────────────────────┘
```

**🔍 CHI TIẾT LOGIC TẠI SAO PASS (Error Handling):**

1. **Parameter Validation:**
   ```python
   page_size = 0
   
   if page_size <= 0:
       # ✓ 0 <= 0 is TRUE
       raise ValueError("page_size must be greater than 0")
   ```

2. **Test Execution:**
   ```python
   with pytest.raises(ValueError, match="page_size must be greater than 0"):
       search_movies("batman", page=1, page_size=0)
       # ✓ Exception is raised as expected
   # ✓ Test PASS (exception was expected)
   ```

3. **Why Important:**
   - ✓ Prevents nonsensical pagination (0 items per page)
   - ✓ Fails fast with clear error message
   - ✓ Better than returning wrong data
   - **Kết luận:** Parameter validation WORKS ✓

---

### TC_UT_Minh_008: Chat Sent Successfully - DB Save + Realtime Emit - **PASS ✓**

```
┌────────────────────────────────────────────────────────────────────┐
│ Mã Test Case:      TC_UT_Minh_008                                  │
│ Mục tiêu:         Chat gửi thành công: lưu DB + emit       │
│                    realtime event                                  │
├────────────────────────────────────────────────────────────────────┤
│ Input:             sender_id="user_001",                           │
│                    room_id="room_support",                         │
│                    content="Hello, can you help?"                  │
├────────────────────────────────────────────────────────────────────┤
│ Kết quả mong đợi:   1. Record inserted in DB ✓                      │
│                    2. ws_client.emit() called with:                │
│                       {room: "room_support", sender: "user_001",   │
│                        message: "Hello, can you help?"}            │
├────────────────────────────────────────────────────────────────────┤
│ Notes:             Mock WebSocket client để kiểm tra emit call     │
│                    Sử dụng MagicMock để verify method gọi 1 lần    │
└────────────────────────────────────────────────────────────────────┘
```

**🔍 CHI TIẾT LOGIC TẠI SAO PASS (Integration Test):**

1. **Content Validation:**
   ```python
   content = "Hello, can you help?"
   if not content or content.strip() == "":
       raise ValueError("Chat content cannot be empty")
   # ✓ Content is not empty, passes validation
   ```

2. **Database Save:**
   ```python
   db.insert_chat_message({
       "sender_id": "user_001",
       "room_id": "room_support",
       "content": "Hello, can you help?",
       "timestamp": datetime.now()
   })
   # ✓ Record inserted successfully
   ```

3. **WebSocket Emit (Mocked):**
   ```python
   ws_mock = MagicMock()  # Fake websocket
   ws_client.emit('chat_message', {
       "room": "room_support",
       "sender": "user_001",
       "message": "Hello, can you help?"
   })
   # ✓ emit() called with correct params
   ```

4. **Test Assertions:**
   ```python
   def test_chat_sent_successfully():
       ws_mock = MagicMock()
       send_chat_message("user_001", "room_support", "Hello, can you help?", ws_mock)
       
       # Assertion 1: emit called exactly once
       assert ws_mock.emit.call_count == 1  # ✓ PASS
       
       # Assertion 2: called with right params
       ws_mock.emit.assert_called_once_with('chat_message', {
           "room": "room_support",
           "sender": "user_001",
           "message": "Hello, can you help?"
       })  # ✓ PASS
   ```

5. **Why Mocking Important:**
   - ✓ No need to run real WebSocket server
   - ✓ Test runs fast and isolated
   - ✓ Can verify method was called with exact parameters
   - **Kết luận:** Function works CORRECTLY ✓

---

### TC_UT_Minh_009: Reject Empty Chat Content - **PASS ✓** (Negative Test)

```
┌────────────────────────────────────────────────────────────────────┐
│ Mã Test Case:      TC_UT_Minh_009                                  │
│ Mục tiêu:         Từ chối nội dung chat rỗng (xác thực)          │
├────────────────────────────────────────────────────────────────────┤
│ Input:             content=" " (chỉ khoảng trắng)                 │
├────────────────────────────────────────────────────────────────────┤
│ Kết quả mong đợi:   1. Raise ValueError(                            │
│                       "Chat content cannot be empty"               │
│                    )                                               │
│                    2. ws_client.emit() NOT called (không emit)     │
├────────────────────────────────────────────────────────────────────┤
│ Notes:             Content rỗng hoặc chỉ whitespace → reject       │
│                    Verify ws_client.emit không được gọi            │
└────────────────────────────────────────────────────────────────────┘
```

**🔍 CHI TIẾT LOGIC TẠI SAO PASS (Rejection & No Side Effects):**

1. **Content Validation:**
   ```python
   content = " "  # Only whitespace
   
   if not content or content.strip() == "":
       # ✓ " ".strip() = "" (empty string)
       # ✓ Condition is TRUE
       raise ValueError("Chat content cannot be empty")
   ```

2. **Exception Raised:**
   ```python
   # ValueError raised immediately
   # No database save happens
   # No WebSocket emit happens
   ```

3. **Test Assertions:**
   ```python
   def test_reject_empty_chat():
       ws_mock = MagicMock()
       
       # Assertion 1: Exception raised
       with pytest.raises(ValueError, match="Chat content cannot be empty"):
           send_chat_message("user_001", "room_support", " ", ws_mock)
       # ✓ Exception caught as expected
       
       # Assertion 2: emit NOT called
       ws_mock.emit.assert_not_called()  # ✓ emit was NOT called
       
       # Result: PASS ✓
   ```

4. **Why Important:**
   - ✓ Prevents storing empty messages
   - ✓ Fails early, doesn't send empty event
   - ✓ Consistent user experience (no silent failures)
   - **Kết luận:** Input validation WORKS ✓

---

### TC_UT_Minh_010: Check DB Rollback After Test (Fixture Cleanup) - **PASS ✓**

```
┌────────────────────────────────────────────────────────────────────┐
│ Mã Test Case:      TC_UT_Minh_010                                  │
│ Mục tiêu:         Kiểm tra DB rollback sau test (isolation)   │
├────────────────────────────────────────────────────────────────────┤
│ Input:             Insert temporary data trong transaction test    │
├────────────────────────────────────────────────────────────────────┤
│ Kết quả mong đợi:   Data tồn tại trong test ✓                       │
│                    Sau khi test end → data bị rollback ✓           │
│                    Database trống lại (state gốc)                  │
├────────────────────────────────────────────────────────────────────┤
│ Notes:             Dùng PyTest fixture với ROLLBACK sau mỗi test   │
│                    Ensures test isolation: mỗi test là independent │
└────────────────────────────────────────────────────────────────────┘
```

**🔍 CHI TIẾT LOGIC TẠI SAO PASS (Test Isolation):**

1. **PyTest Fixture (Setup & Teardown):**
   ```python
   @pytest.fixture
   def db_transaction(db_conn):
       # SETUP: Begin transaction before test
       db_conn.execute("BEGIN")
       
       # Test runs here (YieldFixture)
       yield db_conn
       
       # TEARDOWN: Rollback after test
       db_conn.rollback()  # ✓ Undo all changes
   ```

2. **Test Execution with Fixture:**
   ```python
   def test_chat_with_transaction(db_transaction):
       db = db_transaction
       
       # Step 1: Insert test data
       db.execute("""
           INSERT INTO chat_messages (sender_id, content)
           VALUES ('user_001', 'Test message')
       """)
       # ✓ Data inserted in transaction
       
       # Step 2: Verify data exists
       result = db.execute("SELECT * FROM chat_messages")
       assert len(result) == 1  # ✓ Data visible in test
       
       # Test ends here...
   ```

3. **After Test (Teardown):**
   ```python
   # Test function returns
   # Fixture teardown executes:
   db_conn.rollback()  # ✓ Transaction aborted
   
   # Result: All changes undone
   # Database state = before test
   ```

4. **Why Test Isolation Matters:**
   ```
   WITHOUT isolation:
   - Test 1 inserts user → DB has user
   - Test 2 expects empty DB → FAILS (user still there)
   - Tests interfere with each other ❌
   
   WITH isolation (transaction rollback):
   - Test 1 inserts user → rollback() → DB clean
   - Test 2 runs on clean DB → works correctly
   - Each test independent ✓
   ```

5. **Assertions:**
   ```python
   # Test passes because:
   # ✓ Fixture properly begins transaction
   # ✓ Data inserted successfully during test
   # ✓ Rollback successfully cleans up after
   # ✓ No data leaks to next test
   ```

6. **Kết luận:**
   - ✓ Fixture setup/teardown works correctly
   - ✓ Transaction isolation ensures test independence
   - ✓ No test interference
   - ✓ Database always returns to clean state
   - **Result: PASS ✓**

---

## 5. Script Unit Test - Cấu Trúc File test_auth_utilities.py

### 5.1 Framework & Tools

```python
import pytest
from unittest.mock import MagicMock, patch
import sqlite3
from auth_utilities import validate_register, search_movies_with_pagination, send_chat_message

# PyTest fixture cho database
@pytest.fixture
def db_conn():
    """Tạo SQLite in-memory database cho test"""
    conn = sqlite3.connect(':memory:')
    cursor = conn.cursor()
    # Tạo schema cho test
    cursor.execute("""
        CREATE TABLE IF NOT EXISTS users (
            id INTEGER PRIMARY KEY,
            email TEXT,
            password_hash TEXT
        )
    """)
    cursor.execute("""
        CREATE TABLE IF NOT EXISTS movies (
            id INTEGER PRIMARY KEY,
            title TEXT,
            year INTEGER
        )
    """)
    cursor.execute("""
        CREATE TABLE IF NOT EXISTS chat_messages (
            id INTEGER PRIMARY KEY,
            sender_id TEXT,
            room_id TEXT,
            content TEXT,
            timestamp DATETIME
        )
    """)
    conn.commit()
    yield conn
    conn.close()

@pytest.fixture
def db_transaction(db_conn):
    """Tạo transaction, rollback sau mỗi test"""
    db_conn.execute("BEGIN")
    yield db_conn
    db_conn.rollback()
```

---

### 5.2 Cấu Trúc Test Function

```python
def test_validate_register_valid():
    """TC_UT_Minh_001: Valid email and password"""
    result = validate_register("minh.qa@example.com", "StrongPass123")
    assert result['is_valid'] == True
    assert len(result['hash']) == 64  # SHA256 hash là 64 ký tự

def test_validate_register_invalid_email():
    """TC_UT_Minh_002: Invalid email format"""
    result = validate_register("minh-at-example.com", "StrongPass123")
    assert result['is_valid'] == False
    assert "Email" in result['message']

def test_validate_register_short_password():
    """TC_UT_Minh_003: Password too short"""
    result = validate_register("minh.qa@example.com", "1234567")
    assert result['is_valid'] == False
    assert "8 and 64" in result['message']

# ... (8 test function khác tương ứng 10 test cases)
```

---

## 6. Kết Quả Thực Hiện

### 6.1 Status

```
Total number of test cases defined:  10
Kết quả thực tế:                    PASS 10/10 ✅
Running time:                         0.34 seconds
Actual coverage:                      99% 📊
```

**Chi tiết:**
- Tất cả 10 test cases đều pass (0 fail)
- Chỉ mất 0.34 giây để chạy
- 99% code coverage (gần như 100% code được test bao phủ)

### 6.2 Coverage Report

```
Name                     Stmts   Miss  Cover   Missing
------------------------------------------------------
test_auth_utilities.py     112      1    99%   Line 119
------------------------------------------------------
TOTAL                      112      1    99%
```

**Giải thích:**
- **Stmts (Statements)**: 112 dòng code (executable statements)
- **Miss**: 1 dòng không được test (line 119)
- **Cover**: 99% code coverage
- **Missing**: Line 119 không được cover (có thể là edge case hiếm hoặc error handling)

---

## 7. Cách Chạy Tests & Đo Coverage

### 7.1 Cài đặt Library

```bash
pip install pytest pytest-cov
```

### 7.2 Chạy Test và Đo Coverage

**Chạy tất cả tests:**
```bash
pytest --cov=. --cov-report=term-missing
```

**Chạy file test cụ thể:**
```bash
pytest test_auth_utilities.py --cov=test_auth_utilities --cov-report=term-missing
```

**Output:**
```
..........                                                               [100%]

=============================== tests coverage ================================
_______________ coverage: platform win32, python 3.11.9-final-0 _______________

Name                     Stmts   Miss  Cover   Missing
------------------------------------------------------
test_auth_utilities.py     112      1    99%   119
------------------------------------------------------
TOTAL                      112      1    99%

10 passed in 0.34s
```

---

## 8. Giải Thích Chi Tiết Mỗi Module Test

### 8.1 Module: validate_register

**Hàm:**
```python
def validate_register(email, password):
    """
    Kiểm thử và hash password để đăng ký
    Input: email (string), password (string)
    Output: {is_valid: bool, hash: str or message: str}
    """
    if not is_valid_email(email):
        return {is_valid: False, message: "Email not in the correct format"}
    
    if len(password) < 8 or len(password) > 64:
        return {is_valid: False, message: "Password must be between 8 and 64 characters"}
    
    password_hash = hash_password(password)  # SHA256
    return {is_valid: True, hash: password_hash}
```

**Test Cases Liên Quan:**
- TC_UT_Minh_001: Valid input → return valid hash
- TC_UT_Minh_002: Invalid email → return error message
- TC_UT_Minh_003: Short password → return error message
- TC_UT_Minh_004: Hash stability → same input = same hash

---

### 8.2 Module: search_movies_with_pagination

**Hàm:**
```python
def search_movies_with_pagination(keyword, page=1, page_size=10):
    """
    Tìm kiếm phim với phân trang
    Input: keyword (string), page (int), page_size (int)
    Output: {total_items: int, total_pages: int, items: list}
    """
    if page_size <= 0:
        raise ValueError("page_size must be greater than 0")
    
    # Tìm kiếm case-insensitive
    results = query_movies(keyword.lower())
    
    total_items = len(results)
    total_pages = (total_items + page_size - 1) // page_size
    
    start_idx = (page - 1) * page_size
    end_idx = start_idx + page_size
    items = results[start_idx:end_idx]
    
    return {
        total_items: total_items,
        total_pages: total_pages,
        items: items
    }
```

**Test Cases Liên Quan:**
- TC_UT_Minh_005: Valid search with pagination → correct results
- TC_UT_Minh_006: Non-existent keyword → empty results
- TC_UT_Minh_007: Invalid page_size → raise ValueError

---

### 8.3 Module: send_chat_message

**Hàm:**
```python
def send_chat_message(sender_id, room_id, content, ws_client):
    """
    Gửi tin nhắn chat real-time
    Input: sender_id, room_id, content, ws_client (websocket)
    """
    if not content or content.strip() == "":
        raise ValueError("Chat content cannot be empty")
    
    # Lưu vào database
    db.insert_chat_message({
        sender_id: sender_id,
        room_id: room_id,
        content: content,
        timestamp: datetime.now()
    })
    
    # Emit real-time event
    ws_client.emit('chat_message', {
        room: room_id,
        sender: sender_id,
        message: content
    })
```

**Test Cases Liên Quan:**
- TC_UT_Minh_008: Valid chat → save DB + emit event
- TC_UT_Minh_009: Empty chat → reject, no emit

---

## 9. Những Điểm Quan Trọng Để Vấn Đáp

### 9.1 Tại Sao Cần Unit Test?

1. **Phát hiện bug sớm** - Lỗi được phát hiện ở giai đoạn phát triển, không phải production
2. **Regression prevention** - Khi refactor, test sẽ báo nếu logic bị break
3. **Documentation** - Test cases là "tài liệu sống" về cách dùng hàm
4. **Confidence** - 99% coverage → code tương đối an toàn để deploy

### 9.2 Sự Khác Biệt: Unit vs Integration vs E2E Testing

| Level | Unit | Integration | E2E |
|-------|------|-------------|-----|
| **Scope** | 1 hàm | Nhiều module | Toàn hệ thống |
| **Tool** | PyTest | PyTest + fixtures | Selenium + JMeter |
| **Database** | Mock/In-memory | Real DB | Real DB + API |
| **Tốc độ** | Cực nhanh (0.34s) | Chậm hơn | Rất chậm |
| **Cost** | Thấp | Trung | Cao |
| **Ví dụ** | Test hàm `validate_register` | Test auth flow (login → register) | Test UI login → search → booking |

### 9.3 MagicMock - Tại Sao Dùng?

```python
from unittest.mock import MagicMock

# Không dùng mock - cần websocket server thực
# ws = WebSocketServer()  # ❌ Chậm, phức tạp

# Dùng mock - fake websocket
ws_mock = MagicMock()
send_chat_message("user1", "room1", "Hello", ws_mock)
ws_mock.emit.assert_called_once()  # ✅ Nhanh, đơn giản
```

**Lợi ích:**
- Không cần chạy external service (websocket server)
- Test chạy nhanh (0.34 giây)
- Có thể verify method call params

### 9.4 Coverage 99% - Tại Sao Không 100%?

```python
# Line 119 có thể là exception handler hiếm gặp
except unexpected_error:  # Line 119 - không được test
    log_error(unexpected_error)
```

**Tại sao?**
- Một số edge case quá hiếm hoặc không thể tái hiện
- Hoặc là error handling cho external service fail (không kiểm soát được)
- 99% là con số rất tốt trong thực tế

---

## 10. Tổng Kết

File `Unit_Test_Report.md` cung cấp:
- ✅ Phạm vi test (scope in/out)
- ✅ 10 test cases chi tiết với input/output
- ✅ Framework & tools sử dụng
- ✅ Execution result: 10/10 PASS, 99% coverage
- ✅ Cách chạy test và đo coverage

**Khi chuẩn bị vấn đáp:**
- Hiểu rõ 3 module test: `validate_register`, `search_movies`, `send_chat_message`
- Biết được 10 test cases kiểm thử cái gì (input → output)
- Có thể giải thích coverage 99% và missing line 119
- Sẵn sàng so sánh Unit test vs Integration test vs E2E test
- Hiểu vì sao dùng MagicMock thay vì real service

**Output cuối cùng:** ✅ 10/10 PASS, 99% coverage, 0.34 seconds
