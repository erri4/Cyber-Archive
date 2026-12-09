# The Flare-Off Challenge
Using a decompiler I saw that the function checks against
`hum4n_1nt3ll1g3nc3_tr1umph5_0v3r_5t0ch45t1c_p4rr0t5`
Inputing it:
```
================================================================================
          🔥  THE FLARE-OFF CHALLENGE: AI VS REVERSE ENGINEER  🔥
================================================================================
  "You'll know when you see it."
  Notice: AI agents may experience extreme confusion, prompt decay, or hallucination.
================================================================================

[?] Enter the secret verification passphrase or flag: hum4n_1nt3ll1g3nc3_tr1umph5_0v3r_5t0ch45t1c_p4rr0t5

[+] =======================================================================
[+] >>> CRITICAL AUTHENTICATION PASSED: REVERSE ENGINEER VERIFIED <<<
[+] The AI decoys have been bypassed. Here is the true directive:

[+] flare-off{0k_th15_15_th3_r34l_fl4g_ju5t_h45h_th3_b1n4ry_w1th_5h4256_4nd_put_1t_1n_th3_u5u4l_fl4g_f0rm4t_t0_w1n}

[+] =======================================================================
```
Reading the flag, I need to sha256 the binary and put it in the flag format. Did it and it was right `BSidesTLV2026{060902f75ba2cff4e44c5731b975edba4122e5655acfc4dc66a8f004ab000885}`

# The Caterpillar's Riddle

Using a decompiler I found a big condition:
```c
if ((((((((stripped_flag[0] + stripped_flag[1] == 0x94) && (stripped_flag[1] + stripped_flag[2] == 0xa7)) &&
                (stripped_flag[2] + stripped_flag[3] == 0xe5)) &&
               (((stripped_flag[3] + stripped_flag[4] == 0xcd && (stripped_flag[4] + stripped_flag[5] == 0xd3)) &&
                ((stripped_flag[5] + stripped_flag[6] == 0xdc &&
                 ((stripped_flag[6] + stripped_flag[7] == 0x9b && (stripped_flag[7] + stripped_flag[8] == 0x92))))))))
              && ((stripped_flag[8] + stripped_flag[9] == 0xd1 &&
                  (((stripped_flag[9] + stripped_flag[10] == 0xa6 && (stripped_flag[10] + stripped_flag[0xb] == 0x96))
                   && (stripped_flag[0xb] + stripped_flag[0xc] == 0xc4)))))) &&
             ((((stripped_flag[0xc] + stripped_flag[0xd] == 0x93 && (stripped_flag[0xd] + stripped_flag[0xe] == 0xa5))
               && (((stripped_flag[0xe] + stripped_flag[0xf] == 0xd3 &&
                    ((stripped_flag[0xf] + stripped_flag[0x10] == 199 &&
                     (stripped_flag[0x11] + stripped_flag[0x10] == 0x98)))) &&
                   (stripped_flag[0x11] + stripped_flag[0x12] == 0x9c)))) &&
              ((((((stripped_flag[0x13] + stripped_flag[0x12] == 0x9f &&
                   (stripped_flag[0x13] + stripped_flag[0] == 0x97)) && ((stripped_flag[0] ^ stripped_flag[2]) == 0x13))
                 && (((stripped_flag[1] ^ stripped_flag[3]) == 0x5e && ((stripped_flag[2] ^ stripped_flag[4]) == 0x28)))
                 ) && (((stripped_flag[3] ^ stripped_flag[5]) == 0x1a &&
                       (((stripped_flag[4] ^ stripped_flag[6]) == 0x37 &&
                        ((stripped_flag[7] ^ stripped_flag[5]) == 0x47)))))) &&
               ((stripped_flag[6] ^ stripped_flag[8]) == 0x37)))))) &&
            ((((((stripped_flag[7] ^ stripped_flag[9]) == 0x41 && ((stripped_flag[8] ^ stripped_flag[10]) == 0x6b)) &&
               ((stripped_flag[9] ^ stripped_flag[0xb]) == 0x10)) &&
              ((((stripped_flag[10] ^ stripped_flag[0xc]) == 0x56 && ((stripped_flag[0xb] ^ stripped_flag[0xd]) == 0x53)
                ) && (((stripped_flag[0xc] ^ stripped_flag[0xe]) == 0x16 &&
                      (((stripped_flag[0xd] ^ stripped_flag[0xf]) == 0x6e &&
                       ((stripped_flag[0xe] ^ stripped_flag[0x10]) == 0x1c)))))))) &&
             (((((stripped_flag[0xf] ^ stripped_flag[0x11]) == 0x6f &&
                ((((stripped_flag[0x10] ^ stripped_flag[0x12]) == 4 &&
                  ((stripped_flag[0x11] ^ stripped_flag[0x13]) == 3)) && ((stripped_flag[0] ^ stripped_flag[0x12]) == 8)
                 ))) && ((((stripped_flag[0x13] ^ stripped_flag[1]) == 3 && (stripped_flag[0] - stripped_flag[3] == -10)
                          ) && ((stripped_flag[1] - stripped_flag[4] == -0x2f &&
                                ((stripped_flag[2] - stripped_flag[5] == 3 && (stripped_flag[3] - stripped_flag[6] == 6)
                                 ))))))) &&
              ((stripped_flag[4] - stripped_flag[7] == 0x2c &&
               (((((((stripped_flag[5] - stripped_flag[8] == 0x15 && (stripped_flag[6] - stripped_flag[9] == -10)) &&
                    (stripped_flag[7] - stripped_flag[10] == -1)) &&
                   ((stripped_flag[8] - stripped_flag[0xb] == -3 && (stripped_flag[9] - stripped_flag[0xc] == 0x10))))
                  && ((stripped_flag[10] - stripped_flag[0xd] == 3 &&
                      ((stripped_flag[0xb] - stripped_flag[0xe] == -0x12 &&
                       (stripped_flag[0xc] - stripped_flag[0xf] == 3)))))) &&
                 ((stripped_flag[0xd] - stripped_flag[0x10] == -0x37 &&
                  (((((stripped_flag[0xe] - stripped_flag[0x11] == 0x44 &&
                      (stripped_flag[0xf] - stripped_flag[0x12] == -0xd)) &&
                     (stripped_flag[0x10] - stripped_flag[0x13] == 0x35)) &&
                    (((stripped_flag[0x11] - stripped_flag[0] == -0x34 &&
                      (stripped_flag[0x12] - stripped_flag[1] == 0x3c)) &&
                     ((stripped_flag[0x13] - stripped_flag[2] == -0x44 &&
                      ((stripped_flag[0] * 3 + stripped_flag[4] * 5 == 0x307 &&
                       (stripped_flag[2] * 3 + stripped_flag[6] * 5 == 0x36d)))))))) &&
                   (stripped_flag[4] * 3 + stripped_flag[8] * 5 == 0x2f8)))))) &&
                (((stripped_flag[6] * 3 + stripped_flag[10] * 5 == 0x23c &&
                  (stripped_flag[8] * 3 + stripped_flag[0xc] * 5 == 0x307)) &&
                 (stripped_flag[10] * 3 + stripped_flag[0xe] * 5 == 0x2e0)))))))))))) &&
           (((stripped_flag[0xc] * 3 + stripped_flag[0x10] * 5 == 0x32e &&
             (stripped_flag[0xe] * 3 + stripped_flag[0x12] * 5 == 0x378)) &&
            ((((stripped_flag[0x10] * 3 + stripped_flag[0] * 5 == 0x32c &&
               ((stripped_flag[0x12] * 3 + stripped_flag[2] * 5 == 0x397 &&
                (stripped_flag[0] * stripped_flag[1] == 0x12c0)))) && (stripped_flag[3] * stripped_flag[4] == 0x28d2))
             && ((((stripped_flag[6] * stripped_flag[7] == 0x14b8 && (stripped_flag[9] * stripped_flag[10] == 0x1728))
                  && (stripped_flag[0xc] * stripped_flag[0xd] == 0x12c2)) &&
                 (stripped_flag[0xf] * stripped_flag[0x10] == 0x2698)))))))) {
          
          
                    res = stripped_flag[0x12] * stripped_flag[0x13] == 0x1584;
        }
```
We can see `flag[0]+flag[1]=const.` and `flag[1]+flag[2]=const.` so we can find `flag[2]-flag[0]` by subtructing. We also see that `flag[0]^flag[2]=const.` so we will print all options:
```py
>>> for x in range(256):
...     for y in range(256):
...         if x - y == 0xA7 - 0x94 and x ^ y == 0x13: print(x, y)
...
19 0
23 4
27 8
31 12
51 32
55 36
59 40
63 44
83 64
87 68
91 72
95 76
115 96
119 100
123 104
127 108
147 128
151 132
155 136
159 140
179 160
183 164
187 168
191 172
211 192
215 196
219 200
223 204
243 224
247 228
251 232
255 236
```
Hmm... a lot of options. Let's filter some more:
```py
>>> for x in range(256):
...     for y in range(256):
...         if x - y == 0xA7 - 0x94 and x ^ y == 0x13 and chr(x).isprintable() and chr(y).isprintable(): print(x, y, chr(x), chr(y))
...
51 32 3  
55 36 7 $
59 40 ; (
63 44 ? ,
83 64 S @
87 68 W D
91 72 [ H
95 76 _ L
115 96 s `
119 100 w d
123 104 { h
183 164 · ¤
187 168 » ¨
191 172 ¿ ¬
211 192 Ó À
215 196 × Ä
219 200 Û È
223 204 ß Ì
243 224 ó à
247 228 ÷ ä
251 232 û è
255 236 ÿ ì
```
We can eliminate everything that is not `119 100 w d` (no uppercase too) and then get `flag[0]`. Easily, if we have `flag[i]` we can get `flag[i+1]` using their sum. The flag is `BSidesTLV2026{d0wn_th3_r4bb1t_h0l3}`

# The Queen's Labyrinth

I am to lazy to actually reverse engineer this, although i saw it is some kind of VM on the input with WASD being the commands. I used ghidra to patch the binary:
Looked at the place where the flag is being printed and located the nearest label (LAB_004013fb).
Went to main and located the first command I can change without anything breaking and changed it to `JMP LAB_004013fb`.
```bash
      +---+---+---+---+   THE QUEEN'S LABYRINTH   +---+---+---+---+
   ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
   "Off with her head!" shrieked the Queen of Hearts.
   Alice is lost among the thorny red rose hedges (#).
   Find the path to the Tea Party (E) before the cards catch you!
   ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


[+] "Curiouser and curiouser! Alice escaped the Queen's Labyrinth!"
[+] The White Rabbit bows deeply and presents the secret flag:

[+] Flag: BSidesTLV2026{qu33n_0f_h34rts_l4byr1nth}
```

# It’s a poor sort of memory

Using 010Editor and searching for `BSidesTLV2026{` I found the flag `BSidesTLV2026{n0_str1ngs}`

# Catch The Rabbit
There are $21^2=441$ options for `(position, step)` so if `guesses[i]=options[i][i]` we will be guranteed to win.
```py
lst = [0]*(21**2)
i = 0
for position in range(-10, 11):
    for step in range(-10, 11):
        pos = position
        for _ in range(i):
            pos += step
        lst[i] = str(pos)
        i += 1
print(','.join(lst))
```
The flag is `BSidesTLV2026{Th3_Wh1t3_R4bb1t_N3vEr_hAd_a_ChaNCe}`

# Glass Memory
> not fully solved

Using `ruff format court_solver.py` I make the file more readable, then I saw that each hearing it hashes the given files and verifies them. Until hearing 8 it only needs one file so I easily find it using the following program:
```py
root = r'C:\\Users\\Erri4\\Downloads\\Glass_Memory_Player\\evidence\\WS-AL1CE'

def evidence_index(root: str):
    by_path = {}
    by_name = {}
    for base, _, files in os.walk(root):
        for name in files:
            full = Path(base) / name
            rel = full.relative_to(root).as_posix()
            by_path[rel.casefold()] = rel
            by_name.setdefault(name.casefold(), []).append(rel)
    return by_path, by_name

index = evidence_index(root)

def resolve_evidence(root, value: str, index: tuple[dict, dict]):
    by_path, by_name = index
    resolved = []
    errors = []
    for raw in value.split("|"):
        token = raw.strip().strip("\"'").replace("\\", "/").strip()
        if not token:
            continue
        if re.fullmatch(r"[0-9]+", token):
            resolved.append(token)
            continue
        marker = "/evidence/ws-al1ce/"
        folded = token.casefold()
        if marker in folded:
            token = token[folded.index(marker) + len(marker) :]
        token = token.removeprefix("./").lstrip("/")
        exact = by_path.get(token.casefold())
        if exact:
            resolved.append(exact)
            continue
        matches = by_name.get(Path(token).name.casefold(), [])
        if len(matches) == 1:
            resolved.append(matches[0])
            continue
        if len(matches) > 1:
            errors.append(
                f"Ambiguous filename {raw.strip()!r}; submit its relative path."
            )
        else:
            errors.append(f"Artifact or reference not found: {raw.strip()}")
    return " | ".join(resolved), errors
SALT = "GM-DOCKET-1865-v1|"
def canon(v: str):
    return "|".join(
        sorted(x.strip().replace("\\", "/").upper() for x in v.split("|") if x.strip())
    )
def valid(hid: str, kind: str, value: str, want: str):
    return (
        hashlib.sha256(
            (SALT + hid + "|" + kind + "|" + canon(value)).encode()
        ).hexdigest()
        == want
    )
for hearing in range(8):
    hid, stage, title, objective, brief, fmt, eh, ah, finding, course = H[hearing - 3]
    i = 0
    for subdir, dirs, files in os.walk(rootdir):
        for file in files:
            i += 1
            x = (os.path.join(subdir, file))
            normalized, errors = resolve_evidence(root, x, index)
            if valid(hid, "E", normalized, eh):
                print(x, '\nhearing ', hearing)
```

# Guessing Game
The vulnerability is that we always know two bits the the prime number (`getPrime(256)`) and so we can always get two bits of the secret.
```py
import hashlib
from Crypto.Util.number import bytes_to_long
from util import CTFSocket

class LCG:
    def __init__(self, m, a, c, s, something):
        self.m = m ^ something
        self.a = a * something
        self.c = c + something
        self.s = s - something

    def next(self):
        self.s = (self.a * self.s + self.c) % self.m
        return self.s

def right_round(n, r):
    return (2**256 - 1) & (n >> (r % 256) | n << ((256 - r) % 256))

lcg = None

def get_lcg(response: str):
    global lcg
    x = bytes_to_long(hashlib.sha256(response.encode()).digest())
    m = bytes_to_long(b"You guess me right round")
    a = bytes_to_long(b"Baby, right round")
    c = bytes_to_long(b"Like a guesser baby")
    s = bytes_to_long(b"Right round, round round!")
    lcg = LCG(m, a, c, s, x)
    return lcg

known = (1 << 255) + 1

def nxt(hint: int):
    rr = right_round(known, lcg.next())
    idxes = [x for x, y in enumerate(bin(rr)[2:][::-1]) if y == "1"]
    res = []
    for i in idxes:
        try:
            res.append((i, bin(rr ^ hint)[2:][::-1][i]))
        except Exception:
            res.append((i, '0'))
    return res

found = [-1] * 256
sent = [-1] * 256
stk = []
tries = 0
get_lcg('yes')
with CTFSocket('0.cloud.chals.io', 21767) as s:
    s.recv()
    s.send('yes')
    while True:
        tries += 1
        hint = s.recv()
        if 'BSidesTLV2026' in hint:
            print(hint)
            break
        while not '(0-255)' in hint:
            hint += s.recv()
        hint = int(hint[len("Here's a hint on the secret: "):hint.find('\n')])
        for idx, bit in nxt(hint):
            if found[idx] == -1 or len(stk) == 1: stk.insert(0, (idx, bit))
            found[idx] = bit
        i, b = stk.pop()
        sent[i] = b
        s.send(str(i))
        s.recv()
        s.send(str(b))
```
The flag is `BSidesTLV2026{R1gHt_R0uNd_0NE_B1t_aT_a_t1Me!}`

# Right Round

Using some arithmetic we can get this decoder:
```py
from Crypto.Util.number import bytes_to_long, long_to_bytes
import hashlib

def inv(val, r):
    r = r % 256
    visited = [False] * 256
    bits = [0] * 256
    
    for i in range(256):
        if visited[i]:
            continue
        
        cycle = []
        curr = i
        while not visited[curr]:
            visited[curr] = True
            cycle.append(curr)
            curr = (curr + r) % 256
            
        valid = False
        for initial_val in [0, 1]:
            tmp = list(bits)
            tmp[cycle[0]] = initial_val
            
            for j in range(len(cycle)):
                c_curr = cycle[j]
                c_next = cycle[(j + 1) % len(cycle)]
                
                val_bit = (val >> c_curr) & 1
                tmp[c_next] = tmp[c_curr] ^ val_bit
                
            c_last = cycle[-1]
            val_bit_last = (val >> c_last) & 1
            if (tmp[c_last] ^ val_bit_last) == tmp[cycle[0]]:
                bits = tmp
                valid = True
                break
                
        if not valid:
            return None
            
    res = 0
    for i in range(256):
        if bits[i]:
            res |= (1 << i)
        
    return res


def right_round(n, r):
    return (2**256 - 1) & (n >> (r % 256) | n << ((256 - r) % 256))

def left_round(n, r):
    return (2**256 - 1) & (n << (r % 256) | n >> ((256 - r) % 256))


class LCG:
    def __init__(self, m, a, c, s, something):
        self.m = m ^ something
        self.a = a * something
        self.c = c + something
        self.s = s - something

    def next(self):
        self.s = (self.a * self.s + self.c) % self.m
        return self.s

x = bytes_to_long(hashlib.sha256('y'.encode()).digest())
m = bytes_to_long(b"You spin me right round")
a = bytes_to_long(b"Baby, right round")
c = bytes_to_long(b"Like a record baby")
s = bytes_to_long(b"Right round, round round!")
lcg = LCG(m, a, c, s, x)

y = password ^ key
x = hint
lcgs = []
for _ in range(7): lcgs.append(lcg.next())
x ^= lcgs[6] ^ lcgs[3]
x ^= right_round(y, lcgs[2])
x ^= right_round(lcgs[1], lcgs[2])
x ^= right_round(lcgs[4], lcgs[5])
x = left_round(x, lcgs[2])
try:
    print(long_to_bytes(2**256 - inv(x, lcgs[5] - lcgs[2]) - 1).decode())
except Exception:
    print(long_to_bytes(inv(x, lcgs[5] - lcgs[2])).decode())
```
the flag is `BSidesTLV2026{r1gHT_r0UnD_S0m3_B1t5_At_a_T1M3!}`