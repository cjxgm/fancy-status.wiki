## `prelude-Add-Optional-T-as-a-nullptrize-after-move-po.patch`

```cpp
From a58357e7e7dead856fa18f5c830fe657bcab310b Mon Sep 17 00:00:00 2001
From: =?UTF-8?q?Giumo=20Clanjor=20=28=E5=93=86=E5=95=A6=E6=AF=94=E7=8C=AB/?=
 =?UTF-8?q?=E5=85=B0=E5=A8=81=E4=B8=BE=29?= <cjxgm2@gmail.com>
Date: Sun, 4 Oct 2020 16:19:15 +0800
Subject: [PATCH 1/2] prelude: Add Optional<T*> as a nullptrize-after-move
 pointer

---
 src/prelude/optional.cpp | 103 +++++++++++++++++++++++++++++++++++++++
 src/prelude/optional.hpp |  73 +++++++++++++++++++++++++++
 src/prelude/prelude.hpp  |   1 +
 3 files changed, 177 insertions(+)
 create mode 100644 src/prelude/optional.cpp
 create mode 100644 src/prelude/optional.hpp

diff --git a/src/prelude/optional.cpp b/src/prelude/optional.cpp
new file mode 100644
index 0000000..847e29d
--- /dev/null
+++ b/src/prelude/optional.cpp
@@ -0,0 +1,103 @@
+#include "optional.hpp"
+#include "test.hpp"
+
+namespace fancy_status
+{
+    inline namespace prelude
+    {
+        FANCY_STATUS_TEST_CASE("optional: move semantics: before move") {
+            auto x = int{42};
+            auto a = Optional{&x};
+            auto b = Optional<int*>{};
+            FANCY_STATUS_TEST_CHECK_EQ(a.empty(), false);
+            FANCY_STATUS_TEST_CHECK_EQ(b.empty(), true);
+            FANCY_STATUS_TEST_CHECK_EQ(Span{a}.size(), size_t(1));
+            FANCY_STATUS_TEST_CHECK_EQ(Span{b}.size(), size_t(0));
+        };
+
+        FANCY_STATUS_TEST_CASE("optional: move semantics: after move") {
+            auto x = int{42};
+            auto a = Optional{&x};
+            auto b = Optional<int*>{};
+
+            b = move(a);
+
+            FANCY_STATUS_TEST_CHECK_EQ(a.empty(), true);
+            FANCY_STATUS_TEST_CHECK_EQ(b.empty(), false);
+            FANCY_STATUS_TEST_CHECK_EQ(Span{a}.size(), size_t(0));
+            FANCY_STATUS_TEST_CHECK_EQ(Span{b}.size(), size_t(1));
+        };
+
+        FANCY_STATUS_TEST_CASE("optional: iteration") {
+            auto x = int{42};
+            auto value = Optional{&x};
+            auto empty = Optional<int*>{};
+
+            auto sum = [] (Optional<int*> const& range) -> int {
+                auto result = int{};
+                for (auto x: range)
+                    result += *x;
+                return result;
+            };
+
+            auto num_iteration = [] (Optional<int*> const& range) -> int {
+                auto result = int{};
+                for (auto x: range) {
+                    (void) x;
+                    result++;
+                }
+                return result;
+            };
+
+            FANCY_STATUS_TEST_CHECK_EQ(sum(value), 42);
+            FANCY_STATUS_TEST_CHECK_EQ(sum(empty), 0);
+            FANCY_STATUS_TEST_CHECK_EQ(num_iteration(value), 1);
+            FANCY_STATUS_TEST_CHECK_EQ(num_iteration(empty), 0);
+        };
+
+        FANCY_STATUS_TEST_CASE("optional: retrieval") {
+            auto x = int{42};
+            auto a = Optional{&x};
+
+            FANCY_STATUS_TEST_CHECK_EQ((void*) *a, (void*) &x);
+            FANCY_STATUS_TEST_CHECK_EQ(**a, 42);
+            FANCY_STATUS_TEST_CHECK_EQ((void*) a.get(), (void*) &x);
+            FANCY_STATUS_TEST_CHECK_EQ((void*) static_cast<int* const&>(a), (void*) &x);
+        };
+
+        FANCY_STATUS_TEST_CASE("optional: reset: before reset") {
+            auto x = int{42};
+            auto a = Optional{&x};
+
+            FANCY_STATUS_TEST_CHECK_EQ((void*) *a, (void*) &x);
+        };
+
+        FANCY_STATUS_TEST_CASE("optional: reset: after reset") {
+            auto x = int{42};
+            auto a = Optional{&x};
+
+            auto y = int{42};
+            auto z = a.reset(&y);
+
+            FANCY_STATUS_TEST_CHECK_EQ((void*) *a, (void*) &y);
+            FANCY_STATUS_TEST_CHECK_EQ((void*) &x, (void*) z);
+        };
+
+        FANCY_STATUS_TEST_CASE("optional: clear: before clear") {
+            auto x = int{42};
+            auto a = Optional{&x};
+
+            FANCY_STATUS_TEST_CHECK_EQ((void*) *a, (void*) &x);
+        };
+
+        FANCY_STATUS_TEST_CASE("optional: clear: after clear") {
+            auto x = int{42};
+            auto a = Optional{&x};
+
+            a.clear();
+
+            FANCY_STATUS_TEST_CHECK_EQ((void*) *a, (void*) nullptr);
+        };
+    }
+}
+
diff --git a/src/prelude/optional.hpp b/src/prelude/optional.hpp
new file mode 100644
index 0000000..21cba78
--- /dev/null
+++ b/src/prelude/optional.hpp
@@ -0,0 +1,73 @@
+#pragma once
+#include "utility.hpp"
+#include "span.hpp"
+
+namespace fancy_status
+{
+    inline namespace prelude
+    {
+        template <class T>
+        struct Optional;
+
+        template <class T>
+        Optional(T) -> Optional<T>;
+
+        template <class T>
+        Span(Optional<T> const&) -> Span<T, false>;
+
+        template <class T>
+        struct Optional final
+        {
+            static_assert(sizeof(T) == 0, "Optional<T> only support pointers. Use Unique<T> instead.");
+        };
+
+        template <class T>
+        struct Optional<T*> final
+        {
+            using value_type = T*;
+            using reference = value_type&;
+            using const_reference = value_type const&;
+            using iterator = value_type*;
+            using const_iterator = value_type const*;
+
+            ~Optional() noexcept = default;
+            constexpr Optional(Optional&& x) noexcept: ptr{exchange(x.ptr, nullptr)} {}
+            constexpr auto operator = (Optional&& x) noexcept -> Optional& { ptr = exchange(x.ptr, nullptr); return *this; }
+            constexpr Optional(Optional const&) noexcept = delete;
+            constexpr auto operator = (Optional const&) noexcept -> Optional& = delete;
+
+            constexpr Optional() noexcept = default;
+            explicit constexpr Optional(value_type ptr) noexcept: ptr{ptr} {}
+
+            constexpr auto reset(value_type ptr_) noexcept -> value_type { return exchange(ptr, ptr_); }
+            constexpr auto operator = (value_type ptr_) noexcept -> Optional& { reset(ptr_); return *this; }
+
+            constexpr auto clear() noexcept -> void { reset(nullptr); }
+            constexpr auto operator = (nullptr_t) noexcept -> Optional& { clear(); return *this; }
+
+            constexpr auto get()       noexcept ->       reference { return ptr; }
+            constexpr auto get() const noexcept -> const_reference { return ptr; }
+            constexpr auto operator * ()       noexcept ->       reference { return get(); }
+            constexpr auto operator * () const noexcept -> const_reference { return get(); }
+            constexpr auto operator -> () const noexcept -> value_type { return get(); }
+            constexpr operator       reference ()       noexcept { return get(); }
+            constexpr operator const_reference () const noexcept { return get(); }
+
+            constexpr auto empty() const noexcept -> bool { return (ptr == nullptr); }
+            constexpr operator bool () const noexcept { return !empty(); }
+
+            constexpr auto begin() noexcept -> iterator { return &ptr; }
+            constexpr auto   end() noexcept -> iterator { return &ptr + !empty(); }
+
+            constexpr auto begin() const noexcept -> const_iterator { return &ptr; }
+            constexpr auto   end() const noexcept -> const_iterator { return &ptr + !empty(); }
+
+            constexpr auto cbegin() const noexcept -> const_iterator { return begin(); }
+            constexpr auto   cend() const noexcept -> const_iterator { return end(); }
+
+        private:
+            value_type ptr{};
+        };
+    }
+}
+
diff --git a/src/prelude/prelude.hpp b/src/prelude/prelude.hpp
index e80a265..38c061e 100644
--- a/src/prelude/prelude.hpp
+++ b/src/prelude/prelude.hpp
@@ -1,5 +1,6 @@
 #pragma once
 #include "assert.hpp"
+#include "optional.hpp"
 #include "print.hpp"
 #include "span.hpp"
 #include "string.hpp"
-- 
2.28.0

```

***

## `prelude-Add-Unique-T-to-manage-owning-pointers.patch`

```cpp
From 91aa7078ae218bf9b442d208f52dbbc9a3189f9b Mon Sep 17 00:00:00 2001
From: =?UTF-8?q?Giumo=20Clanjor=20=28=E5=93=86=E5=95=A6=E6=AF=94=E7=8C=AB/?=
 =?UTF-8?q?=E5=85=B0=E5=A8=81=E4=B8=BE=29?= <cjxgm2@gmail.com>
Date: Sun, 4 Oct 2020 16:19:29 +0800
Subject: [PATCH 2/2] prelude: Add Unique<T> to manage owning pointers

---
 src/prelude/prelude.hpp |  1 +
 src/prelude/unique.hpp  | 58 +++++++++++++++++++++++++++++++++++++++++
 2 files changed, 59 insertions(+)
 create mode 100644 src/prelude/unique.hpp

diff --git a/src/prelude/prelude.hpp b/src/prelude/prelude.hpp
index 38c061e..b78ecf4 100644
--- a/src/prelude/prelude.hpp
+++ b/src/prelude/prelude.hpp
@@ -7,5 +7,6 @@
 #include "style.hpp"
 #include "test.hpp"
 #include "types.hpp"
+#include "unique.hpp"
 #include "utility.hpp"
 
diff --git a/src/prelude/unique.hpp b/src/prelude/unique.hpp
new file mode 100644
index 0000000..16187b0
--- /dev/null
+++ b/src/prelude/unique.hpp
@@ -0,0 +1,58 @@
+#pragma once
+#include "optional.hpp"
+#include "utility.hpp"
+
+namespace fancy_status
+{
+    inline namespace prelude
+    {
+        template <class T>
+        struct Unique final
+        {
+            using value_type = T;
+            using pointer = T*;
+            using reference = T&;
+
+            ~Unique() noexcept { if (ptr) delete *ptr; }
+            constexpr Unique(Unique&&) noexcept = default;
+            constexpr auto operator = (Unique&&) noexcept -> Unique& = default;
+            constexpr Unique(Unique const&) noexcept = delete;
+            constexpr auto operator = (Unique const&) noexcept -> Unique& = delete;
+
+            constexpr Unique() noexcept = default;
+            explicit constexpr Unique(pointer x) noexcept: ptr{x} {}
+
+            constexpr auto release() noexcept -> pointer { return ptr.reset(nullptr); }
+
+            constexpr auto reset(pointer ptr_) noexcept -> void { if (ptr) { delete *ptr; } ptr.reset(ptr_); }
+            constexpr auto operator = (pointer ptr_) noexcept -> Unique& { reset(ptr_); return *this; }
+
+            constexpr auto clear() noexcept -> void { reset(nullptr); }
+            constexpr auto operator = (nullptr_t) noexcept -> Unique& { clear(); return *this; }
+
+            constexpr auto get() const noexcept -> pointer { return *ptr; }
+            constexpr auto operator * () const noexcept -> reference { return *get(); }
+            constexpr auto operator -> () const noexcept -> reference { return *get(); }
+            constexpr operator pointer () const noexcept { return get(); }
+
+            constexpr auto empty() const noexcept -> bool { return ptr.empty(); }
+            constexpr operator bool () const noexcept { return bool(ptr); }
+
+        private:
+            Optional<T*> ptr{};
+        };
+
+        template <class T, class... Args>
+        auto make_unique(Args&&... args)
+            noexcept(
+                true
+                && (... && noexcept(Args(forward<Args>(args))))
+                && noexcept(T{forward<Args>(args)...})
+            )
+        -> Unique<T>
+        {
+            return Unique<T>{new T{forward<Args>(args)...}};
+        }
+    }
+}
+
-- 
2.28.0

```