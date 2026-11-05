# ISP sensor setfile: selection, lens-shading patching and upload (M4, M5, A18 Pro Macs)

**Label: vendor-disassembly-derived — RESTRICTED.** Contains Apple constants, equations and
byte layouts. Not for the untainted tree.

Scope: the host-built "setfile" that is loaded into the camera ISP at camera power-on, which is the
28,660-byte upload seen on `Mac16,5` (16" M4 Max MacBook Pro, board `J616c`, magic `0x22240106`).
Baselines: macOS 26.6.2 (25G83) for M4 / A18 Pro, macOS 27.2 (26B123) for M5.

Coverage of the five requested classes:

| Class | Camera-bearing boards in 26.6.2 / 27.2 |
|---|---|
| M4 / M4 Pro / M4 Max (`t8132`, `t6041`) | present |
| A18 Pro (`t8140`) | present (`J700`) |
| M5 / M5 Pro / M5 Max (`t8142`, `t6050`) | present |
| M6-class | **none.** The only newer SoC in the 27.2 trees is `t8152` (`J873g`, `Mac18,5`), and it has no ISP node. The `J775*` / `J873s` boards are `t6050` and have no ISP node. Nothing to tabulate. |

Deliverable files (all in this directory):

* `tables/<OS>_<name>.bin` — every embedded table, byte-exact, for both OS versions (74 files) plus `tables/SHA256SUMS`.
* Section 8 — the manifest of tables.

---

## 1. Summary

1. The upload is **one embedded table, patched in place, sent whole.** Its length is the table's
   length (28,660 bytes for the `0x22240106` table). No bytes are appended and none removed.
2. The patching touches exactly three places for the `0x2224` table:
   * the lens-shading section (tag `0xC003`): four 49×49 gain planes are regenerated from the ISP's
     per-module lens-shading grid reply; in each of the four plane descriptors the max-value field is
     rewritten and one fix-up field is cleared;
   * the marker section (tag `0xA2A`): one byte is set to 1;
   * the radial-gain section (tag `0xC404`): 257 entries and one shift value are recomputed from the
     freshly patched lens-shading planes.
3. Inputs that matter for the `0x2224` table: ISP reply `0x507` (grid geometry and bit depth), ISP
   reply `0x511` (grid coordinates and samples), and a handful of constants (Section 6).
4. **The raw NVM/EEPROM reply (`0x501`) and the `iCCl` factory record are not inputs to the setfile
   builder** in either OS version. The host keeps at most the first 16 bytes of the `0x501` data
   (module identification). `iCCl`/`FCCl` records are delivered to the ISP as separate data-file
   uploads (Section 7), not merged into the setfile. If a captured trace shows the 28,660-byte
   buffer varying with `iCCl`, the variation is not coming from this builder.

---

## 2. Table container format

All multi-byte fields little-endian.

```
0x00  u8[4]  magic        e.g. 22 24 01 06   (written big-endian as 0x22240106)
0x04  u32    producer value (22042 for 0x2224). Not read by the host builder.
0x08  u32[2] zero
0x10  u32    entry count N (32 for 0x2224)
0x14  entries, back to back
```

Entry:

```
+0   u32  L        payload length, counted from the next byte
+4   u32  zero
+8   u16  tag
+10  ...  rest of payload (L-6 bytes)
next entry at (entry + L + 4)
```

The table length is the end of entry N-1 (28,660 for `0x2224`; 28,708 for `0x2226_01XX`).
"Section pointer" below means entry + 4 (the first byte after the length field); all section
offsets in this document are relative to that pointer.

Magic = `<4 hex digits of the file name>` + two bytes (`01 06` for `2224_01XX`). Same for every table.

### 2.1 Directory of the `0x2224` table (identical in 26.6.2 and 27.2)

| # | tag | L | # | tag | L | # | tag | L |
|---|---|---|---|---|---|---|---|---|
| 0 | `c003` | 0x4b64 | 11 | `8319` | 0x10 | 22 | `8104` | 0x20 |
| 1 | `c005` | 0x44 | 12 | `8312` | 0x14 | 23-25 | `011c` ×3 | 0x18 |
| 2 | `c00b` | 0x210 | 13 | `8313` | 0x20 | 26 | `0806` | 0x14 |
| 3 | `8307` | 0x181c | 14 | `8311` | 0x40 | 27 | `0a2a` | 0x10 |
| 4 | `c009` | 0x48 | 15 | `8316` | 0x28 | 28 | `c404` | 0x210 |
| 5 | `8314` | 0x10 | 16 | `8317` | 0x14 | 29 | `0221` | 0x14 |
| 6 | `8315` | 0x10 | 17 | `8318` | 0x4c | 30 | `0a27` | 0x14 |
| 7 | `8309` | 0x88 | 18 | `831a` | 0x368 | 31 | `050f` | 0x34 |
| 8 | `8322` | 0x28 | 19 | `8305` | 0x10 | | | |
| 9 | `830a` | 0x40 | 20-22 | `8104` ×3 | 0x20 | | | |
| 10 | `830b` | 0x78 | | | | | | |

(Entries 20-22 are the three `8104` rows; 23-25 the three `011c` rows.)

Tags the host builder looks up in any table: `c003`, `c01c`, `c01f`, `c021`, `0a37`, `0a2a`,
`c404`, `c406`, `c407`, `c408`. All other sections are opaque and are sent unchanged.
Section presence per table is in Section 8. The `0x2224`, `0x2226_01XX` and `0x2226_02XX` tables
contain only `c003`, `0a2a`, `c404` of that list.

---

## 3. Choosing the table

Inputs: `S` = sensor model ID reported by the ISP for the channel (the ID the user calls "select the
exact sensor"); `T` = the one-byte device-tree property `sensor-type` on the `isp` node
(`isp0` on the Pro/Max boards); `F` = a per-module flag byte (only used for `S=0x913`);
`C` = ISP channel index.

Order of preference for the bytes that are sent:

1. File `/usr/local/share/firmware/isp/cam<C>setfile.dat`, if readable in full.
2. File named in the table row (e.g. `/usr/local/share/firmware/isp/2224_01XX.dat`), if readable in full.
3. The embedded table.

A file replaces the table wholesale; its length is the length sent.

### 3.1 Selection rules (26.6.2 and 27.2 are identical except the `S=0x958` row)

| S | condition on T / other | Table |
|---|---|---|
| 0x405 | `T & ~1 == 0x1e` | `9724_01XX` |
| 0x405 | else | `9723_01XX` |
| 0x514 | — | `2820_01XX` |
| 0x558 | `T == 9` or `T == 0x10` | `1922_02XX` |
| 0x558 | `T == 0x70` | `1925_03XX` |
| 0x558 | else | `1921_01XX` |
| 0x572 | — | `1020_03XX` |
| 0x573 | — | `0019_02XX` |
| 0x614 | `T & ~1 == 0x1e` | `2924_01XX` |
| 0x614 | else | `2921_02XX` |
| 0x633 | `T ∈ {0x45,0x46}` | `3624_02XX` |
| 0x633 | `T ∈ {0x47,0x48}` | `3624_01XX` |
| 0x633 | else | `3623_01XX` |
| 0x713 | — | `4723_01XX` |
| 0x714 | — | `2022_01XX` |
| 0x803, 0x853 | — | `7623_01XX` |
| 0x814 | — | `2123_01XX` |
| 0x903 | `T ∈ {0x61,0x62}` | `7425_01XX` |
| 0x903 | else | `7424_01XX` |
| 0x904 | `T ∈ {0x63,0x4f}` | `7525_01XX` |
| 0x904 | else | `7524_01XX` |
| 0x913 | `T == 0x43` and `F == 0` | `4523_01XX` |
| 0x913 | `T ∈ {0x45,0x46}` | `4524_01XX` |
| 0x913 | else | `4523_02XX` |
| 0x914 | — | `2325_01XX` |
| 0x923 | `T ∈ {0x69,0x3f}` | `8825_01XX` |
| 0x923 | else | `8824_01XX` |
| **0x958** | **26.6.2: any T** | **`2224_01XX`** |
| **0x958** | **27.2: `T ∈ {0x78,0x85,0x86}`** | **`2226_02XX`** |
| **0x958** | **27.2: `T ∈ {0xb9,0xba,0xbb,0xbc}`** | **`2226_01XX`** |
| **0x958** | **27.2: else** | **`2224_01XX`** |
| 0x972 | `T ∈ {0x61,0x62}` | `3525_01XX` |
| 0x972 | `T == 0x63` | `3525_02XX` |
| 0x972 | else | `3524_01XX` |
| 0x973 | — | `4425_01XX` |
| 0x982 | — | `7324_01XX` |
| 0xd56 | channel record field `== 2` | `6222_01XX` |
| 0xd56 | else | `6221_01XX` |
| 0x5068, 0x506c | — | `0225_01XX` |
| any other S | — | no embedded table (only an on-disk file can supply one) |

### 3.2 Per-board result (device-tree `sensor-type` is identical in 26.6.2 and 27.2)

| Class | Board | Model ID | SoC | `T` |
|---|---|---|---|---|
| M4 | J604 | Mac16,1 | t8132 | 0x2e |
| M4 | J623 | Mac16,2 | t8132 | 0x2f |
| M4 | J624 | Mac16,3 | t8132 | 0x2f |
| M4 | J713 | Mac16,12 | t8132 | 0x17 (the `ispRtb` node says 0x2e; the `isp` node is the one read) |
| M4 | J715 | Mac16,13 | t8132 | 0x18 |
| M4 Pro/Max | J614c / J614s / J616c / J616s | Mac16,6 / 16,8 / 16,5 / 16,7 | t6041 | 0x05 |
| A18 Pro | J700 | Mac17,5 | t8140 | **0x70** |
| M5 | J704 | Mac17,2 | t8142 | 0x3a |
| M5 | J813 / J815 | Mac17,3 / 17,4 | t8142 | 0x71 / 0x72 |
| M5 Pro/Max | J714c / J714s / J716c / J716s | Mac17,7 / 17,9 / 17,6 / 17,8 | t6050 | 0x73 / 0x74 / 0x75 / 0x76 |

Results:

* No M4, M4 Pro/Max, M5 or M5 Pro/Max board matches any `T`-specific rule in Section 3.1. For these
  boards the table depends on `S` alone. **S = 0x958 gives `2224_01XX` in both OS versions.** The
  new 27.2 rows (`2226_*`) need `T` values (0x78, 0x85, 0x86, 0xb9-0xbc) that no shipped board has.
* A18 Pro (`T = 0x70`): the only `T`-specific hit is `S = 0x558` → `1925_03XX`.
* Which `S` each board's module reports is not stored in the OS; it comes from the ISP at run
  time. Confirmed by the user's capture: `S = 0x958` on J616c.

---

## 4. Inputs obtained from the ISP

Commands are issued per channel through the camera kernel interface and the replies are cached
per channel. The user-space builder reads the cached copies. Fields not listed are not used by
the builder.

### 4.1 Command `0x507` — per-module lens-shading info

Request: 0x14 bytes. `u16 @4 = 0x0507`, `u32 @8 = module index`.

Reply (written back into the same buffer):

| Offset | Size | Meaning |
|---|---|---|
| 0x0c | u8 | `nx`: grid points in X (must be ≤ 27) |
| 0x0d | u8 | `ny`: grid points in Y (must be ≤ 38) |
| 0x0e | u16 | `len`: byte length of the sample array (must be ≤ 0x2010) |
| 0x10 | u8 | `bits`: sample bit depth |

### 4.2 Command `0x511` — per-module lens-shading grid data

Request: `len + 0x114` bytes, zeroed. `u16 @4 = 0x0511`, `u32 @8 = module index`. `len` is from 4.1.

Reply:

| Offset | Size | Meaning |
|---|---|---|
| 0x0c | u8 | non-zero = data valid |
| 0x10 | f32[nx] | X grid coordinates, normalised 0..1 across the half-resolution image width |
| 0x7c | f32[ny] | Y grid coordinates, normalised 0..1 across the half-resolution image height |
| 0x114 | u8[len] | samples |

Samples are four planes of `nx*ny` values, plane-major, row-major inside a plane (index
`k*nx*ny + y*nx + x`). Each value is u8 if `bits ≤ 8`, otherwise u16 little-endian. So
`len = 4*nx*ny*(1 or 2)`.

The reply is accepted into the cache only if `nx ≤ 27`, `ny ≤ 38`, `len ≤ 0x2010`, and
(`valid == 0` or `bits > 7`).

### 4.3 Cached record as the builder sees it (0x211c bytes per channel)

| Offset | Size | Content |
|---|---|---|
| 0x0000 | u8 | `nx` |
| 0x0001 | u8 | `ny` |
| 0x0004 | f32[27] | X coordinates (first `nx` used) |
| 0x0070 | f32[38] | Y coordinates (first `ny` used) |
| 0x0108 | u8[0x2010] | samples (first `len` used) |
| 0x2118 | u16 | `len` |
| 0x211a | u8 | `bits` |
| 0x211b | u8 | bit 0 = valid (set when 0x511 reply `+0x0c` was non-zero) |

If bit 0 of byte 0x211b is clear, the lens-shading patch (Section 5.4) is skipped, unless the
interpolation mode is 2 (Section 6).

### 4.4 Commands that do not feed the `0x2224` setfile

* `0x501` (sensor NVM): the host retains `min(reply[0x10], 16)` bytes from reply offset 0x14.
  Nothing else from it is used.
* `0x520`, `0x525`, `0x529`: fill three other cached records (sizes 0x2068, 0x0a84, 0x1114) that
  only the sections `c01c`, `c01f` and the second-stage path of `0a37` consume. The `0x2224`,
  `0x2226_*` tables have none of those sections, so these replies are not used.

---

## 5. Building the 28,660-byte buffer for table `0x2224`

Let `B` be the byte buffer holding the table (copy of the embedded table, or a file per Section 3).
Let `P` be the pointer to section `c003` (entry + 4).

### 5.1 Header of section `c003`

All offsets relative to `P`:

| Offset | Size | Meaning | Value in `2224` |
|---|---|---|---|
| 0x04 | u16 | tag | 0xc003 |
| 0x0e | u16 | `W` full-resolution image width | 3072 |
| 0x10 | u16 | `H` full-resolution image height | 3024 |
| 0x12 + 0x12·k | descriptor k, k = 0..3 | see 5.2 | |
| 0x5a | u16 | total sample count of all planes | 9604 |
| 0x5c | u16[ ] | gain samples, plane after plane | 4 × 2401 |

`W2 = W/2`, `H2 = H/2` (integer halves; 1536 and 1512).

### 5.2 Plane descriptor (0x12 bytes, relative to descriptor start)

| Offset | Size | Meaning | `2224` value (k=0..3) |
|---|---|---|---|
| 0x00 | u16 | `maxv`: largest gain value in the plane | 0xffff (overwritten, 5.4) |
| 0x02 | u16 | `xstep` (half-res pixels between grid columns) | 32 |
| 0x04 | u16 | `ystep` | 32 |
| 0x06 | u32 | `base`: index of the plane's first sample, in u16 units from `P+0x5c` | 0, 2401, 4802, 7203 |
| 0x0a | u16 | `x0` (half-res pixels, first column) | 0 |
| 0x0c | u16 | `y0` | 0 |
| 0x0e | u16 | `cols` | 49 |
| 0x10 | u16 | `rows` | 49 |

The shipped table carries **0x0062** in the u16 at descriptor offset 0x08 in all four descriptors
(that u16 is the upper half of the 32-bit `base` field at 0x06). Section 5.3 clears it.

### 5.3 Pre-checks and the descriptor fix-up

1. For all four descriptors: `cols` and `rows` must equal the values in the first descriptor
   (`cols == u16@P+0x20`, `rows == u16@P+0x22`). `base` must be an exact multiple of `cols*rows`.
2. **If `cols*rows < 0x5556`, set the u16 at descriptor offset 0x08 to 0 in each of the four
   descriptors.** This is a change to the uploaded bytes. (49×49 = 2401 → applies.)

If a check fails the process aborts.

### 5.4 Regenerating the four gain planes

Applies when: the cached record is valid (4.3) **or** the interpolation mode is 2, and LSC
adjustment is enabled for the sensor (Section 6; enabled for `S=0x958`).

Parameters for `S = 0x958`: `pct = 84`, `yoff = -156`, `xoff = 0`, `maxClamp = 0xffff`,
mode = 1 (Section 6).

Notation: `nx, ny, bits` and arrays `X[0..nx)`, `Y[0..ny)` and samples `v_k[y][x]` from Section 4.

Half-resolution optical centre and offsets:

```
cxo = trunc_toward_zero(xoff/2)            // 0
cyo = trunc_toward_zero(yoff/2)            // -78
cx  = (W2 + 1)/2.0 + cxo                   // 768.5   (double)
cy  = (H2 + 1)/2.0 + cyo                   // 678.5
```

Scale for the stored gain samples:

```
s = (1 << (bits - 8)) * 250.0              // 250 for 8-bit, 1000 for 10-bit
```

For each plane k = 0..3, with the plane's descriptor `d`:

**(a) Ideal map.** For every cell (col c, row r), `c < d.cols`, `r < d.rows`:

```
px = d.x0 + c*d.xstep ;  py = d.y0 + r*d.ystep           // half-res pixels
rad(px,py) = sqrt((px - cx)^2 + (py - cy)^2)
rmax   = max over ALL cells of the plane of rad(px,py)    // 1151.4767 for 2224
T      = tan( acos( (pct/100)^0.25 ) )                    // 0.30181029 for pct=84
ideal  = cos( atan( rad * T / rmax ) ) ^ 4                // doubles, libm pow/cos/atan
```

(The corner of the farthest grid cell therefore has `ideal = pct/100`.)

**(b) Measured map** (skipped if mode == 2). For every cell `(px, py)` as above:

1. Search: `ix` = smallest i in [0,nx) with `px < (float)X[i]*(float)W2`; `ix = nx` if none.
   `iy` = smallest j in [0,ny) with `py < (float)Y[j]*(float)H2`; `iy = ny` if none.
   (Float product, compared as double.)
2. If `ix >= 2 && ix <= nx-2 && iy >= 2 && iy <= ny-2 && mode != 0`, use **bicubic**; otherwise **bilinear**.
3. Bilinear:
   ```
   i  = (ix == 0) ? 0 : ix-1 ;  i  = min(i,  nx-2)
   j  = (iy == 0) ? 0 : iy-1 ;  j  = min(j,  ny-2)
   xl = (double)(float)(int)(X[i]  *W2) ;  xr = (double)(float)(int)(X[i+1]*W2)
   yt = (double)(float)(int)(Y[j]  *H2) ;  yb = (double)(float)(int)(Y[j+1]*H2)
   dx0 = px - xl ; dx1 = xr - px ; dy0 = py - yt ; dy1 = yb - py
   A=v[j][i]/s  B=v[j][i+1]/s  C=v[j+1][i]/s  D=v[j+1][i+1]/s
   m = ( dy1*((dx1*A + dx0*B)/(dx0+dx1)) + dy0*((dx1*C + dx0*D)/(dx0+dx1)) ) / (dy0+dy1)
   m = min(m, 1.0) ;  m = max(m, 1.0/s)
   ```
4. Bicubic: gather the 4×4 block `v[iy-2+b][ix-2+a]/s`, a,b = 0..3; knots
   `kx[a] = X[ix-2+a]`, `ky[b] = Y[iy-2+b]`.
   ```
   tx = (px/W2 - X[ix-1]) / (X[ix]   - X[ix-1])
   ty = (py/H2 - Y[iy-1]) / (Y[iy]   - Y[iy-1])
   ```
   For each column a: `col[a] = cubic(ty, v[iy-2..iy+1][ix-2+a]/s, ky)`; then
   `m = cubic(tx, col[0..3], kx)`; then clamp `m` to `[1.0/s, 1.0]`.

   `cubic(t, p[0..3], k[0..3])` (non-uniform Hermite):
   ```
   h1 = k[1]-k[0] ; h2 = k[2]-k[1] ; h3 = k[3]-k[2]
   a  = (p[2]-p[1])/h2
   m1 = h2 * (double)(float)( a + ((p[1]-p[0])/h1 - (p[2]-p[0])/(h1+h2)) )
   m2 = h2 * (double)(float)( (p[3]-p[2])/h3 + (a - (p[3]-p[1])/(h2+h3)) )
   c0 = p[1] ;  c1 = m1
   c2 = 3*p[2] - 3*p[1] - 2*m1 - m2
   c3 = -2*p[2] + 2*p[1] + m1 + m2
   result = c0 + t*(c1 + t*(c2 + t*c3))
   ```
   (`(double)(float)` = round the intermediate to IEEE binary32.)

**(c) Store.**

```
for each cell in row-major order (index r*cols + c):
    val = (mode == 2) ? 4096 : (uint32) min( ideal/measured * 4096.0 , (double)maxClamp )
    write u16 val at P + 0x5c + 2*(d.base + index)
maxv = largest val written          // 0 if the plane has no cells
write u16 maxv at descriptor offset 0x00
```

`(uint32)` is truncation toward zero.

The planes are processed independently; sample plane `k` of the ISP data feeds descriptor `k`.
For `bits ≤ 8` the samples are read as u8, for `bits ≥ 9` as u16.

### 5.5 Marker section `0a2a`

After the planes are written, set the byte at section-`0a2a` offset 0x0c to 1.

### 5.6 Radial gains, section `c404`

Run after 5.4, on the patched `c003` data. Applies when the radial-gain switch is on (default on).
Section `c406` is absent in the `2224/2226` tables (its handling is in 5.6.1).

```
W, H = u16@P+0x0e , u16@P+0x10                       // full resolution 3072, 3024
cx = 0 + W/2.0 ; cy = (-156) + H/2.0                  // float: 1536.0, 1356.0   (xoff=0, yoff=-156)
corners = (0,0), (W,0), (0,H), (W,H)
dc[j]   = sqrt((cx-corner_x)^2 + (cy-corner_y)^2)     // float
R       = max_j dc[j]                                 // 2267.492 for 2224
shift   = (int) log2f(R * 0.00390625)                 // 3 for 2224
step    = 0x100 << (shift & 31)                       // 2048 for 2224
write s16 shift at c404 offset 0x0c
acc[0..256] = 0.0 (double) ; cnt[0..256] = 0
for each plane k (0..3), each corner j (0..3), for i = 0..256:
    r  = min( (float)(i*step) / 256.0f , R )          // i*step as unsigned int
    x  = ( cx + r*(corner_x - cx)/dc[j] ) * 0.5       // double, half-res coordinates
    y  = ( cy + r*(corner_y - cy)/dc[j] ) * 0.5
    c  = clamp( trunc(x / d_k.xstep), 0, d_k.cols-2 ) // trunc toward zero, negatives -> 0
    rw = clamp( trunc(y / d_k.ystep), 0, d_k.rows-2 )
    A,B = G_k[rw][c], G_k[rw][c+1] ;  C,D = G_k[rw+1][c], G_k[rw+1][c+1]   // u16 / 4096.0f
    dx0 = x - c*xstep ; dx1 = (c+1)*xstep - x ; dy0 = y - rw*ystep ; dy1 = (rw+1)*ystep - y
    v   = ( dy1*((dx1*A + dx0*B)/(dx0+dx1)) + dy0*((dx1*C + dx0*D)/(dx0+dx1)) ) / (dy0+dy1)
    acc[i] += v ; cnt[i] += 1
for i = 0..256:
    avg = acc[i]/cnt[i]                               // cnt[i] = 16
    write s16 (int)((1.0/avg)*4096.0) at c404 offset 0x0e + 2*i
```

`G_k` is the plane in the freshly patched `c003` (after 5.4). The descriptor's `x0`, `y0` are not
used here. Section `c404` ends exactly at offset 0x0e + 514 = 0x210.

#### 5.6.1 Section `c406` (absent in `2224/2226`; present in `4425`, `4523_*`, `4524`)

When `c406` exists, two more u16 are written, at its offsets 0x0c and 0x0e. With `w = d_k.cols`,
`h = d_k.rows`, `g_k(i)` = plane k sample `i` / 4096.0f (float), and `avg[i]` the averaged
accumulator from 5.6 (doubles, after division):

```
eLR = Σ_k [ g_k((h>>1)*w) + g_k((h>>1)*w + w-1) ]        // left-middle + right-middle
eTB = Σ_k [ g_k(w>>1)     + g_k((w>>1) + (h-1)*w) ]      // top-middle  + bottom-middle
find(thr, fallback):
    for i in 0..256: if avg[i] > thr*0.125: break
    if none found or i == 0: return fallback
    f = 0.5 if |avg[i]-avg[i-1]| <= 1e-10 else (thr*0.125 - avg[i-1])/(avg[i]-avg[i-1])
    return f*((float)(i*step)/256.0f) + (1-f)*((float)((i-1)*step)/256.0f)
rx = find(eLR, W/2.0) ;  ry = find(eTB, H/2.0)
write u16 (int)min( rx/(W/2.0)*4096.0 + 0.5 , 65535.0 )  at c406+0x0c
write u16 (int)min( ry/(H/2.0)*4096.0 + 0.5 , 65535.0 )  at c406+0x0e
```

`step` and `W`, `H` are the values from 5.6. This is not exercised by `2224/2226`.

### 5.7 Upload

After 5.3–5.6 the buffer (full table length) is passed to the ISP with the camera-interface load-setfile
call: user-client selector 8, three scalar inputs `(pointer, length, channel index)`.

Side command sent before the patch (not part of the buffer): ISP command `0x0a4e`, 16 bytes,
`u16 @4 = 0x0a4e`, `u32 @8 = channel`, `u16 @0xc = pct` (84 for `0x958`). A failure of this command
is ignored.

---

## 6. Constants and switches

| Name | Default | Meaning |
|---|---|---|
| interpolation mode | 1 | 0 = bilinear only; 1 = bicubic where a full 4×4 neighbourhood exists, bilinear elsewhere; 2 = skip regeneration, write 4096 everywhere (ideal map and measured map not computed) |
| bypass verify | 0 | if 1, patch even when the cached record is invalid |
| green average | 0 | if 1, after patching average planes 0 and 3 element-wise (`(a+b)>>1`, u16) and write the result to both |
| radial gain enable | 1 | enables Section 5.6 |
| per-channel LSC enable | −1 (= sensor default, Section 6.1) | −1 keeps the sensor default; any other value overrides |
| per-channel invert | 0 | 1 = rotate every plane 180° in the sample array before patching |
| per-channel idealPct | 0xff (= sensor default) | any other value overrides |
| gain scale base | 250.0 | Section 5.4 |
| gain fixed-point shift | 12 | Section 5.4 (4096 = unity) |
| radial table length | 257 entries | Section 5.6 |

The "invert" operation (a 180° rotation of each of the four planes of the ISP samples, i.e. reverse the
`nx*ny` element order inside each plane) is applied to the **ISP samples**, before 5.4, when
`(sensor default flip) XOR (per-channel invert)` is 1.

### 6.1 Per-sensor LSC tuning (`S` → parameters)

Fully traced end to end only for `S = 0x958`. The others were read from the same dispatch and are
listed for completeness.

| S | LSC adjust default | `pct` | `yoff` | flip default | other |
|---|---|---|---|---|---|
| 0x343, 0x354, 0x403, 0x405, 0x414, 0x503, 0x603 | on | 90 | 0 | 0 | |
| 0x356, 0x613 | on | 97 | 0 | 0 | |
| 0x372, 0x505 | on | 72 | 0 | 0 | |
| 0x514 | on | 90 | 0 | 1 | |
| 0x558 | on | 84 | 0 | `T != 0x70` | |
| 0x614 | on | 84 | 0 | 1 | |
| 0x633, 0x703, 0x713, 0x772, 0x914 | on | 100 | 0 | 0 | |
| 0x714 | on | 100 | 0 | 1 | |
| 0x803, 0x853, 0x903, 0x904, 0x905, 0x954, 0x972, 0x982 | on | 100 | 0 | 0 | 16-channel section path (`c01c`/`c01f`) |
| 0x913 | on | 100 | 0 | 0 | second-stage path |
| 0x973 | on | 100 | 0 | 0 | both paths, extra parameter 0x19 |
| 0x814 | on | 84 | −156 | 0 | |
| **0x958** | **on** | **84** | **−156** | **0** | |
| 0x923 | on | 84 | −600 | 0 | |
| 0xd56, 0x5068, 0x506c | on | 70 | 0 | 0 | |
| any other S | **off** | 90 | 0 | 0 | |

Sections `c01c`, `c01f`, `0a37`, `c021`, `c406`, `c407`, `c408` are consumed by other code paths
that were not reversed to implementable depth. Section `c021` (present only in `1925_03XX`, the A18 Pro table) is applied after 5.5 and before
5.6: its u16 count at offset 0x5a must equal `c003`'s; then for every sample index
`i < count`: `g[i] = (u16)(int) clamp( (float)g[i] * (float)c021[i] * 0.000244140625 , 0, 65535 )`
(`c021` samples start at its offset 0x5c). This is the one step affecting the A18 Pro table that
Section 5 does not cover.

---

## 7. Data that goes to the ISP separately (not part of the setfile)

| Item | Source | How it is sent |
|---|---|---|
| `FCCl` front-camera factory calibration | factory-data store, class `FCCl`; fallback: class `iCCl`, key `FCCl` in the dictionary; override file `/usr/local/share/firmware/isp/FCCl-Override.DAT` | data-file load, selector 0x25, type tag `0xaaaa0300`/`0xbbbb0300`/`0xdddd0300` (store / manifest / override file); `0xcccc0300` with empty payload if absent |
| NVM override bytes | unit-info property list, per channel, masked by `UnitInfoNVMChannelMask` | selector 0x19, `(pointer, length, channel)` |

Whether the ISP firmware itself combines these with the setfile is not observable from the host.

---

## 8. Table manifest

Files are in `tables/`, named `<OS>_<table>.bin`. A table present in both OS versions is
byte-identical in both. Only `2226_01XX` and `2226_02XX` are new in 27.2.

| Table file | Magic (bytes 0-3) | Size | 26.6.2 | 27.2 | SHA-256 |
|---|---|---|---|---|---|
| `0019_02XX.dat` | `00190201` | 14260 | present | present | `d1aa7746caa1238e01a01384c153a2b7fca65495a3ee6ae1444907e723976cb6` |
| `0225_01XX.dat` | `02250101` | 12800 | present | present | `9bec64327985c698009467f87b7853b25022ae7bc55fd20ebced93d995b1382d` |
| `1020_03XX.dat` | `10200301` | 24392 | present | present | `d2817aa70d5ae11269773a11ce1cf9cfabbdf612b24f572ea417bcdcd92367ab` |
| `1921_01XX.dat` | `19210106` | 44352 | present | present | `b0c47560b845b40f8f096c82fac0f7adbaa171fbd10c84dc6a119593e2ab1d12` |
| `1922_02XX.dat` | `19220201` | 44352 | present | present | `9483c3fa909d86debb8924e07be094335be75c9b2c63b7dddcbb727f2483363d` |
| `1925_03XX.dat` | `19250306` | 52136 | present | present | `c3964989e62a1b55e6a348537c18c3b17fd0f645a362745a584c03729ebc65c9` |
| `2022_01XX.dat` | `20220107` | 41368 | present | present | `63bd5e0f587a1c5cfc64635fa4fc1594c242108532bcd7dfd0052685a983bff8` |
| `2123_01XX.dat` | `21230106` | 127884 | present | present | `57c7c72af3187f3be4d652873174092390018077478ff7b50dc615089e771630` |
| `2224_01XX.dat` | `22240106` | 28660 | present | present | `1e25d89b7acc3b62fcb64c5102503ba289c3cb000ca6abe812c3249ac6349f77` |
| `2226_01XX.dat` | `22260101` | 28708 | — | present | `c751a60741ad02b789ceba5ed2737e0f5a010e558e4ebeaf467c56eff7733b94` |
| `2226_02XX.dat` | `22260201` | 28660 | — | present | `cef185b17d64b9b2d3dc7085833e5b22109383aca0c28af9200dd2ca0bb926ca` |
| `2325_01XX.dat` | `23250106` | 98124 | present | present | `85eabc35df8bceb05ac7ebbc9f67e675ac01765a2769d5f86fb59cf030c4ab98` |
| `2820_01XX.dat` | `28200108` | 41368 | present | present | `a509c7d0c6c50b002117ddadfcd74b849c95b1d35859883bae9b7b3734948921` |
| `2921_02XX.dat` | `29210202` | 60780 | present | present | `c9a3d8b703224914b9583e02a6eb51c224a10608f041a1c992c666954841a8b5` |
| `2924_01XX.dat` | `29240101` | 60780 | present | present | `6c684c16cc9c8e5cd1c914b722f3db45a07a99f5b142eba63d02586ca6ea7105` |
| `3524_01XX.dat` | `35240113` | 172804 | present | present | `08548cefbee123c1a785932fc0ef4e3bd27e98bc4b60a7b53ee14735344cf510` |
| `3525_01XX.dat` | `35250107` | 186112 | present | present | `0dd1d35ee9a61fcd2b17172d6ec3d472d476faafaeedae8c66baba923040a0cf` |
| `3525_02XX.dat` | `35250206` | 186112 | present | present | `8619b680cfe15f1aabb93fc145635fc21e4dd527ca2c0b7c9b7964ba612e40cf` |
| `3623_01XX.dat` | `36230109` | 65748 | present | present | `78b5aa2c2a228d2ecabfbcfa42b922815bd1064899bf455c08410cd1a56af284` |
| `3624_01XX.dat` | `36240107` | 65748 | present | present | `0fda5943d09d5d9dde7a2346343ff1d466beecc153c6f292bc18d8c927de6a95` |
| `3624_02XX.dat` | `36240201` | 65748 | present | present | `63d185c68257df0da8f28c3fab15026e44c8b48981ad8744a78b3afb4ea55c7a` |
| `4425_01XX.dat` | `44250115` | 724052 | present | present | `6bbc2e5dd40b5518b36b516a48ed1346c95a54c9ccd6eed72efd48a57a3d89eb` |
| `4523_01XX.dat` | `45230109` | 37420 | present | present | `72643e4758ac88a9be77f218e271800fcbd23e301e7b0aba38d5d78c4f4f7912` |
| `4523_02XX.dat` | `45230206` | 138436 | present | present | `0a1044cf7e1c3bd2b982138b9f7be425091facda3b7830e8b1e6991bb9a385a4` |
| `4524_01XX.dat` | `45240107` | 138436 | present | present | `854cc1a3f51a9a7ea0db660d06db2c8a6c8326b827592e9bd0a90f48e2302f2b` |
| `4723_01XX.dat` | `47230108` | 37400 | present | present | `f8e171d9cb8c00c301d0601608dac64d196f7b0212772e97fe52f2d13aa4d9e3` |
| `6221_01XX.dat` | `62210102` | 7040 | present | present | `d4a90d047f522b486f01d951b02d7d165b873d1a0390d5201a54038aee88f677` |
| `6222_01XX.dat` | `62220102` | 7040 | present | present | `d84f7fce2256cb421c785b59995d56ad9d392dcdec8d2d578e15e288538e63c4` |
| `7324_01XX.dat` | `73240106` | 149364 | present | present | `028ea8b553918de5768b546783b5602d545576152a694515c64456bf762bce8f` |
| `7424_01XX.dat` | `74240109` | 152192 | present | present | `b179e9ced429ef6656ecf67bf02048aca33980696651244091022a76f8cf3d39` |
| `7425_01XX.dat` | `74250107` | 152308 | present | present | `b6e1625ec7fb5a55370ec5b5983a826a99d33f6b2d402b2c42d893340f927c26` |
| `7524_01XX.dat` | `75240106` | 149496 | present | present | `dbf09c023d504f07ad5ee2d1829a2e2872a07c5b7d205f9da6f0ced201967bc9` |
| `7525_01XX.dat` | `75250107` | 152308 | present | present | `a3a3a086161c39c8b9f36b0cabdb6bbefccaf621444ad7fc73805d2d3064a410` |
| `7623_01XX.dat` | `76230108` | 149496 | present | present | `288ee663ca275a1627d677807a88d4982f5a1a4096ddb80dcf216406dd2f51a0` |
| `8824_01XX.dat` | `88240105` | 36168 | present | present | `d546645c4a06786c142a73a4cfdffae9c314718646104814366e1ba445de6827` |
| `8825_01XX.dat` | `88250101` | 36216 | present | present | `c7022cec0f69a8c21b316567324bd7b528c2be7322c3e0fe63a492fcb7b85e47` |
| `9723_01XX.dat` | `97230102` | 37576 | present | present | `cca8452e9ac7e27390f1d0d3393c97042f77a6cd39f7e8e53e5a16839d374b04` |
| `9724_01XX.dat` | `97240101` | 38436 | present | present | `6be44c2cff3d58363157170a552eaa5b0d231c0ee725a8dbb96aa96476ef42de` |

### 8.1 Sections the builder looks up, per table (27.2 = 26.6.2)

| Table | c003 | c01c | c01f | c021 | 0a37 | 0a2a | c404 | c406 | c407 | c408 |
|---|---|---|---|---|---|---|---|---|---|---|
| `0019_02XX` | x |  |  |  |  | x | x |  |  |  |
| `0225_01XX` | x |  |  |  |  | x | x |  |  |  |
| `1020_03XX` | x |  |  |  |  | x | x |  |  |  |
| `1921_01XX` | x |  |  |  | x | x | x |  |  |  |
| `1922_02XX` | x |  |  |  | x | x | x |  |  |  |
| `1925_03XX` | x |  |  | x | x | x | x |  |  |  |
| `2022_01XX` | x |  |  |  |  | x | x |  |  |  |
| `2123_01XX` | x |  |  |  | x | x | x |  |  |  |
| `2224_01XX` | x |  |  |  |  | x | x |  |  |  |
| `2226_01XX` | x |  |  |  |  | x | x |  |  |  |
| `2226_02XX` | x |  |  |  |  | x | x |  |  |  |
| `2325_01XX` | x |  |  |  | x | x | x |  |  |  |
| `2820_01XX` | x |  |  |  |  | x | x |  |  |  |
| `2921_02XX` | x |  |  |  | x | x | x |  |  |  |
| `2924_01XX` | x |  |  |  | x | x | x |  |  |  |
| `3524_01XX` | x | x |  |  | x | x | x |  |  |  |
| `3525_01XX` | x | x | x |  | x | x | x |  |  |  |
| `3525_02XX` | x | x | x |  | x | x | x |  |  |  |
| `3623_01XX` | x |  |  |  | x | x | x |  |  |  |
| `3624_01XX` | x |  |  |  | x | x | x |  |  |  |
| `3624_02XX` | x |  |  |  | x | x | x |  |  |  |
| `4425_01XX` | x | x | x |  |  | x | x | x | x | x |
| `4523_01XX` | x |  |  |  |  | x | x | x |  |  |
| `4523_02XX` | x |  |  |  |  | x | x | x |  |  |
| `4524_01XX` | x |  |  |  |  | x | x | x |  |  |
| `4723_01XX` | x |  |  |  |  | x | x |  |  |  |
| `6221_01XX` | x |  |  |  |  | x | x |  |  |  |
| `6222_01XX` | x |  |  |  |  | x | x |  |  |  |
| `7324_01XX` | x | x |  |  |  | x | x |  |  |  |
| `7424_01XX` | x | x |  |  |  | x | x |  |  |  |
| `7425_01XX` | x | x |  |  |  | x | x |  |  |  |
| `7524_01XX` | x | x |  |  |  | x | x |  |  |  |
| `7525_01XX` | x | x |  |  |  | x | x |  |  |  |
| `7623_01XX` | x | x |  |  |  | x | x |  |  |  |
| `8824_01XX` | x |  |  |  |  | x | x |  |  |  |
| `8825_01XX` | x |  |  |  |  | x | x |  |  |  |
| `9723_01XX` | x |  |  |  |  | x | x |  |  |  |
| `9724_01XX` | x |  |  |  |  | x | x |  |  |  |

---

## 9. What is not established

* The meaning of header bytes 4-7 (22042 in `2224`) beyond "not read by the host builder".
* The `c01c` / `c01f` / `0a37` / `c407` / `c408` algorithms. None are used by the `0x2224` and
  `0x2226_*` tables.
* Which `S` the M5, M5 Pro/Max and A18 Pro modules report. Only `S = 0x958` on J616c is confirmed.
* No byte-for-byte comparison against a captured upload has been done. The arithmetic above
  (double vs float intermediates, truncation points) is transcribed from the shipped code, but libm
  differences (`pow`, `acos`, `tan`, `atan`, `cos`, `log2f`) can change the last bit of a `u16`
  sample. Expect rare ±1 differences until a capture is compared.
* The 27.2 builder is the same algorithm with the same parameters for `S = 0x958`; the
  comparison was of the dispatch, the section tags, the `0x5556` fix-up, the `pct`/`yoff` values and
  the radial-gain routine. The grid-resampling routines were not diffed line by line.
