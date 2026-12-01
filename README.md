# 2-bit magnitude comparator

Two 4-to-1 multiplexers and logic gates produce G, E and L.

## Platform
- Quartus Prime Lite 18.1
- DE10-Lite / MAX 10 `10M50DAF484C7G`
- Original schematic-based design (BDF)

## Schematic
![Quartus schematic](schematic.png)

## Build and run
1. Install Quartus Prime Lite with MAX 10 device support.
2. Open `comparator.qpf` and confirm `comparator` is the top-level entity.
3. Run Processing > Start Compilation.
4. Use Quartus Programmer and USB-Blaster to load the generated SOF on the DE10-Lite.
5. Apply the inputs and compare with the reference cases.

Original compilation evidence: [build summary](build-summary.txt). No new Quartus compilation was performed during packaging.

## Project files
- `comparator.bdf`
- `comparator.qpf`
- `comparator.qsf`
- `mux4to1.bsf`
- `mux4to1.cmp`
- `mux4to1.qip`
- `mux4to1.vhd`

## FPGA pin assignments
| Signal | Pin |
|---|---|
| `b0` | `PIN_C10` |
| `b1` | `PIN_C11` |
| `a0` | `PIN_D12` |
| `a1` | `PIN_C12` |
| `G` | `PIN_A10` |
| `E` | `PIN_A8` |
| `L` | `PIN_A9` |

## Verification
Calculated exhaustive reference table (16 combinations); original handwritten test values not available.

The author confirms the designs were tested on paper and worked. Original handwritten records were not supplied; newly calculated vectors are reference cases, not independently observed measurements.

- [Test cases (PDF)](test-cases.pdf)
- [Test cases (CSV)](test-cases.csv)

## Credits
University of Calgary ENEL 353 coursework. Ahmed Nasr. Confirm collaborator attribution before publishing.

The multiplexer is a Quartus-generated LPM IP; retain its supplied license notices and check redistribution terms before publishing.

Publish only with course and collaborator permission. Original vendor notices are retained.
