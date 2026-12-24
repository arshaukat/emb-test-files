# EMB test files

Three saves of one small design from Wilcom EmbroideryStudio e4.2 (4.2.72 build 20045).

| File | Wilcom operation | Stitches | Bytes |
|---|---|---|---|
| A.EMB | Save original design | 1,197 | 36,864 |
| B.EMB | A reopened and saved without changes | 1,197 | 36,864 |
| C.EMB | A reopened, density of one Satin object changed, saved | 1,147 | 37,376 |

**The change in C:** the first Satin bar (38.86 x 4.06 mm, stop 1). Auto spacing was on and stayed on; its Adjust value went from 90 % to 120 %. Nothing else was edited. Stop 1 went from 291 to 241 stitches; stops 2, 3 and 4 kept 31, 329 and 544.

**Notes**
- All three were written with Save As, so the title inside each file is its own name (A, B, C).
- After saving, 5 bytes were masked in each file: the Windows user name in the source path, in the `WilcomDesignInformationDDD` stream. It is the same change in all three. No other stream was touched.
