# Computer Storage & Memory Hierarchy — Revision Note

## 1. The main idea

A computer has **different places to keep data**.

The basic rule is:

> **The closer data is to the CPU, the faster it can usually be accessed — but the storage is smaller and more expensive.**

Think of a person working at a desk:

```text
In your hand       → fastest, tiny
On your desk       → very fast, small
In your drawer     → fast, bigger
In your cabinet    → slower, bigger
In your room       → slower, much bigger
In a warehouse     → very slow, huge
```

A computer has a similar hierarchy:

```text
CPU Registers
      ↓
L1 Cache
      ↓
L2 Cache
      ↓
L3 Cache
      ↓
RAM
      ↓
SSD
      ↓
HDD
```

Generally, going downward means:

```text
Speed       ↓
Latency     ↑
Capacity    ↑
Cost per GB ↓
```

---

# 2. Volatile vs Persistent Storage

There are two important categories.

### Volatile memory

Data disappears when power is turned off.

```text
Registers
L1 Cache
L2 Cache
L3 Cache
RAM
```

### Persistent storage

Data remains after power is turned off.

```text
SSD
HDD
USB drive
SD card
```

So:

```text
Power OFF

Registers  ❌
L1         ❌
L2         ❌
L3         ❌
RAM        ❌

SSD        ✅
HDD        ✅
```

---

# 3. CPU Registers

Registers are extremely small storage locations **inside the CPU**.

They hold values that the CPU is actively working with.

For example:

```text
10 + 20
```

Conceptually:

```text
Register A = 10
Register B = 20

CPU calculates:

A + B = 30
```

### Important

Registers are generally the **fastest storage the CPU directly uses for computation**.

But they are extremely limited in capacity.

You cannot store:

```text
32 GB
100 GB
1 TB
```

inside CPU registers.

---

# 4. L1 Cache

L1 is the **smallest and fastest CPU cache**.

It is extremely close to each CPU core.

Modern CPUs commonly have separate:

```text
L1 Instruction Cache
L1 Data Cache
```

Conceptually:

```text
CPU Core
 ├── L1 Instruction Cache
 └── L1 Data Cache
```

Typical size is in the **tens of KB per core**, depending on the CPU.

Think:

> Things sitting directly on your desk.

---

# 5. L2 Cache

L2 is:

* larger than L1
* slower than L1
* still extremely fast

Depending on the CPU, L2 can be hundreds of KB to several MB.

Think:

> Things inside your desk drawer.

The CPU generally checks the cache hierarchy to find data before going farther out to RAM.

---

# 6. L3 Cache

L3 is:

* larger than L1/L2
* slower than L1/L2
* often shared by multiple CPU cores

Conceptually:

```text
Core 1 → L1
       → L2

Core 2 → L1
       → L2

Core 3 → L1
       → L2

Core 4 → L1
       → L2

          ↓

         L3
```

Think:

> A cabinet shared by everyone in the room.

---

# 7. RAM

RAM is much larger than CPU caches.

Typical computers may have:

```text
8 GB
16 GB
32 GB
64 GB
128 GB
...
```

The operating system and running applications actively use RAM.

For example:

```text
Chrome
VS Code
Laravel
MySQL
Docker
```

all need RAM while running.

But RAM is significantly slower than CPU caches.

---

# 8. SSD

SSD is **persistent storage**.

It keeps data even after shutdown.

Examples:

```text
Operating system
Laravel project
Database files
Images
Videos
Documents
```

When an application needs data that isn't already in RAM, the operating system may need to retrieve it from the SSD and load it into memory.

SSD is much slower than RAM, but much faster than traditional HDDs.

---

# 9. HDD

HDD is also persistent storage.

Unlike SSD, HDD uses:

```text
Spinning magnetic disks
+
Moving read/write head
```

SSD:

```text
Electronic memory
```

HDD:

```text
Mechanical movement
```

Because of this mechanical movement, HDD latency is generally much higher than SSD latency.

---

# 10. Speed hierarchy

The simplified hierarchy is:

```text
                         FASTEST
                            ↑

                     CPU Registers
                            ↓
                         L1 Cache
                            ↓
                         L2 Cache
                            ↓
                         L3 Cache
                            ↓
                            RAM
                            ↓
                           SSD
                            ↓
                           HDD

                            ↓
                         SLOWEST
```

Do not focus on exact numbers initially.

Remember the **order and relative difference**.

---

# 11. Approximate latency

Exact latency depends on the CPU, RAM, SSD, architecture, workload, etc.

A useful mental model is:

| Storage  |        Approximate latency |
| -------- | -------------------------: |
| Register |  ~1 CPU cycle conceptually |
| L1       |            ~1–5 CPU cycles |
| L2       |               ~5–15 cycles |
| L3       |             ~20–60+ cycles |
| RAM      |                ~50–150+ ns |
| NVMe SSD |    ~tens to hundreds of µs |
| SATA SSD | generally higher than NVMe |
| HDD      |              ~milliseconds |

The important point:

> **The farther the CPU has to go, the more it waits.**

---

# 12. CPU cycles

Suppose a CPU runs at:

```text
4 GHz
```

That means approximately:

```text
4 billion cycles per second
```

One cycle is roughly:

```text
0.25 nanoseconds
```

So even something that takes:

```text
100 nanoseconds
```

can represent a significant number of CPU cycles.

This is why RAM can feel "slow" from the CPU's perspective even though 100 ns sounds incredibly fast to a human.

---

# 13. Cache Hit and Cache Miss

This is an important concept.

Suppose the CPU needs some data.

It looks for it in the cache hierarchy.

Conceptually:

```text
CPU
 ↓
L1
 │
 ├── HIT → Found! ✅
 │
 └── MISS
       ↓
      L2
       │
       ├── HIT → Found! ✅
       │
       └── MISS
             ↓
            L3
             │
             ├── HIT → Found! ✅
             │
             └── MISS
                   ↓
                  RAM
```

### Cache hit

The requested data is found.

```text
L1 HIT
L2 HIT
L3 HIT
```

Good — less waiting.

### Cache miss

The requested data isn't found at that level.

```text
L1 MISS
```

The CPU needs to look farther away.

A cache miss therefore can increase latency.

---

# 14. What exactly is a cache?

A cache is basically:

> **A faster temporary copy of data that exists somewhere slower.**

For example:

```text
RAM
 ↓
Frequently used data
 ↓
CPU Cache
```

The CPU keeps useful data close to itself so it doesn't repeatedly have to access slower memory.

---

# 15. CPU Cache vs Redis Cache

Don't confuse these.

### CPU cache

```text
CPU
 ├── L1
 ├── L2
 └── L3
```

This is hardware-level caching.

Latency is generally discussed in:

```text
CPU cycles
nanoseconds
```

### Redis

Redis is an **application-level in-memory data store**.

For example:

```text
Laravel
   ↓
Redis
   ↓
RAM
```

Redis itself runs in RAM, but accessing Redis usually involves application/system/network overhead.

Its latency is typically in a completely different range from L1/L2 CPU cache.

So:

```text
CPU L1 Cache
        ↓
~nanoseconds / CPU cycles

RAM
        ↓
~tens/hundreds of nanoseconds

Redis
        ↓
often microseconds

SSD
        ↓
tens/hundreds of microseconds or more

HDD
        ↓
milliseconds
```

These are rough mental ranges, not universal exact measurements.

---

# 16. Why not make everything L1?

Because L1 is:

```text
Very fast
Very small
Expensive per byte
```

RAM is:

```text
Slower
Much larger
Cheaper per GB
```

SSD is:

```text
Much slower
Much larger
Much cheaper per GB
```

So computer architecture uses a hierarchy.

```text
             FAST
              ↑
       Small + expensive
              │
          Registers
             L1
             L2
             L3
             RAM
             SSD
             HDD
              │
              ↓
       Large + cheaper
             SLOW
```

---

# 17. Capacity ≠ Speed

Having more storage does not automatically make it faster.

For example:

```text
64 GB RAM
```

doesn't mean the RAM is twice as fast as:

```text
32 GB RAM
```

Similarly:

```text
1 TB SSD
```

doesn't automatically mean it is faster than:

```text
512 GB SSD
```

Always separate:

```text
Capacity
Performance
Latency
Bandwidth
```

They are different concepts.

---

# 18. One important correction

Don't imagine that every piece of data literally travels through:

```text
Register
 ↓
L1
 ↓
L2
 ↓
L3
 ↓
RAM
 ↓
SSD
```

every time.

That's a simplified mental model.

The real hardware is more complicated.

A better beginner mental model is:

> **Registers are where the CPU directly works with values, while CPU caches keep copies of frequently needed memory data close to the CPU.**

---

# 19. How this connects to backend development

This hierarchy continues beyond the hardware.

For example, a Laravel application might look like:

```text
Browser
   ↓
Nginx
   ↓
Laravel
   ↓
Redis
   ↓
MySQL
```

Underneath Laravel:

```text
Laravel/PHP process
        ↓
       RAM
        ↓
     CPU Cache
        ↓
      CPU
```

And MySQL itself can use memory heavily:

```text
MySQL
  ↓
Buffer Pool / Memory
  ↓
SSD
```

So a real system has **multiple levels of caching and storage**.

---

# 20. The big picture

A useful mental model is:

```text
                    CPU
                     │
              ┌──────┴──────┐
              │             │
          Registers       Cores
                            │
                            ↓
                           L1
                            ↓
                           L2
                            ↓
                           L3
                            ↓
                           RAM
                            ↓
                    ┌───────┴───────┐
                    │               │
                   SSD             HDD
```

And the further down we go:

```text
              Faster
                 ↑
                 │
          Registers
              L1
              L2
              L3
              RAM
              SSD
              HDD
                 │
                 ↓
              Slower
```

While generally:

```text
              Smaller
                 ↑
                 │
          Registers
              L1
              L2
              L3
              RAM
              SSD
              HDD
                 │
                 ↓
              Larger
```

---

# 21. The rule to remember

If you forget everything else, remember this:

> ### **Closer to CPU = usually faster, smaller, and more expensive.**
>
> ### **Farther from CPU = usually slower, larger, and cheaper.**

And this is one of the fundamental ideas behind **computer architecture and system design**.

```text
                 CPU
                  │
          ┌───────┴───────┐
          │               │
      Registers        Execution
          │
         L1
          │
         L2
          │
         L3
          │
         RAM
          │
         SSD
          │
         HDD

   ← Faster / Smaller
   ← More expensive per byte

   Slower / Larger →
   Cheaper per byte →
```

### Quick revision formula

**Registers → L1 → L2 → L3 → RAM → SSD → HDD**

Remember the sequence first. Then remember:

**Speed ↓ | Latency ↑ | Capacity ↑ | Cost/GB ↓**
