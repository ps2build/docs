# vcl

`vcl` compiles and assembles programs for the PlayStation 2 VU1. It reads VCL source (`.vcl`) or VSM assembly (`.vsm`) and writes a `.vo` object. You link the object into an EE program.

## Commands

| Command | Purpose |
|---|---|
| `vcl` | Compiles `.vcl` files, assembles `.vsm` files and prints cost reports |
| `vcl-objdump` | Shows the contents of `.vo` objects and disassembles them |

## Installation

`vcl` is a standard component of the SDK. The ps2build installer and `ps2build update` install it.

If `vcl` is not installed, run this command:

```sh
ps2build component add vcl
```

To update only `vcl`, run this command:

```sh
ps2build update vcl
```

To show the installed version, run `ps2build component list`.

Both commands are in the `vcl` directory of the SDK folder. `ps2build` finds them there. To run them from a shell, use the full path or add the directory to `PATH`.

## Use vcl with ps2build

Add each `.vcl` file to the `sources` of an `ee` target. `ps2build` compiles the file and links the object into the program. Other target types do not accept `.vcl` sources.

`ps2.yaml`:

```yaml
project: vcl-example

targets:
  - name: vcl-example
    type: ee
    sources:
      - src/main.c
      - vu1/add.vcl
    include_dirs:
      - vu1/include
    defines:
      - OUTPUT_ADDR=2
```

`vu1/include/addresses.i`:

```
INPUT_A .assigna 0
INPUT_B .assigna 1
```

`vu1/add.vcl`:

```
.include "addresses.i"

.name add
  --enter
  --endenter
  lq.xyzw vf02, \&INPUT_A(vi00)
  lq.xyzw vf03, \&INPUT_B(vi00)
  add.xyzw vf01, vf02, vf03
  sq.xyzw vf01, \&OUTPUT_ADDR(vi00)
  --exit
  --endexit
.END
```

### Rules

- `include_dirs` and `defines` apply to `.vcl` sources. `cflags` do not.
- Write `\&NAME` to use the value of a define or of an `.assigna` symbol.
- Use `.include` to include a file. `vcl` does not accept `#include` or `#define`.
- If you change an included file, `ps2build` compiles the source again.
- The object keeps the `.vcl` suffix. A `.c` file and a `.vcl` file can have the same base name.

## Source conventions

### Rules

- Indent each instruction. A word in column 0 is a label.
- Start a program with `--enter` and `--endenter`. Stop it with `--exit` and `--endexit`.
- Put `.END` at the end of the file.
- `.name` emits the global labels `<name>_CodeStart` and `<name>_CodeEnd`.
- A name that is not an instruction or a register is a virtual register. `vcl` finds its type, float or integer, from its use.
- If you use virtual registers, add `.init_vf_all` and `.init_vi_all`. These lines let `vcl` use all registers.
- `.syntax new` selects fields in brackets, for example `vertex[x]`. The `-n` option does the same.

### Add two vectors

```
.name add
.init_vf_all
.init_vi_all
  --enter
  --endenter
  lq a, 0(vi00)
  lq b, 1(vi00)
  add sum, a, b
  sq sum, 2(vi00)
  --exit
  --endexit
.END
```

### Transform a vertex list

This program multiplies each vertex by a 4x4 matrix. The data memory has this layout, in quadwords:

| Address | Contents |
|---|---|
| 0–3 | Matrix columns |
| 4 | Vertex count in `x`, 1 to 128 |
| 5 and after | Input vertices |
| 133 and after | Results |

```
.syntax new
.name transform
.init_vf_all
.init_vi_all
  --enter
  --endenter
  lq column0, 0(vi00)
  lq column1, 1(vi00)
  lq column2, 2(vi00)
  lq column3, 3(vi00)
  ilw.x count, 4(vi00)
  iaddiu pointer, vi00, 5
loop:
  --LoopCS 1,3
  lq vertex, 0(pointer)
  mul acc, column0, vertex[x]
  madd acc, column1, vertex[y]
  madd acc, column2, vertex[z]
  madd result, column3, vertex[w]
  sq result, 128(pointer)
  iaddiu pointer, pointer, 1
  iaddi count, count, -1
  ibne count, vi00, loop
  --exit
  --endexit
.END
```

`--LoopCS` marks a loop for software pipelining. A marked loop must use `lq` and `sq`, not `lqi` and `sqi`. It must not contain `xgkick`. To see the result for each loop, use `-Rschedule`.

### Macros and include files

`.macro` defines a macro, and `.endm` stops the definition. Write `\name` to use an argument.

`inc/matrix.i`:

```
.macro transform_vertex result, vertex
  mul acc, column0, \vertex[x]
  madd acc, column1, \vertex[y]
  madd acc, column2, \vertex[z]
  madd \result, column3, \vertex[w]
.endm
```

In the transform program, add `.include "matrix.i"` after `.syntax new`. Then replace the `mul` line and the three `madd` lines with this line:

```
  transform_vertex result, vertex
```

Give the `inc` directory with `-I`, or with `include_dirs` in `ps2.yaml`.

## Run a program from the EE

This example runs the program from [Add two vectors](#add-two-vectors) on VU1. The EE copies the program and two vectors to VU1, starts the program and reads the result.

`ps2.yaml`:

```yaml
project: vcl-run

targets:
  - name: vcl-run
    type: ee
    sources:
      - src/main.c
      - vu1/add.vcl
    libs:
      - dma
      - packet2
    headers:
      - draw
```

`vu1/add.vcl` is the source from [Add two vectors](#add-two-vectors), not the file from the `ps2.yaml` example.

`src/main.c`:

```c
#include <stdio.h>
#include <tamtypes.h>
#include <kernel.h>
#include <dma.h>
#include <packet2.h>
#include <packet2_utils.h>
#include <packet2_vif.h>

#define VIF1_STATUS (*(volatile u32 *)0x10003C00)

extern u32 add_CodeStart[];
extern u32 add_CodeEnd[];

#define VU1_DATA ((volatile float *)0x1100C000)

static float input[8] __attribute__((aligned(16))) = {
    1.0f, 2.0f, 3.0f, 4.0f,
    10.0f, 20.0f, 30.0f, 40.0f,
};

static void vu1_wait(void) {
    u32 status;

    while (VIF1_STATUS & 0x1f000003)
        ;

    do {
        __asm__ volatile("cfc2 %0, $29" : "=r"(status));
    } while (status & 0x100);
}

int main(void) {
    dma_channel_initialize(DMA_CHANNEL_VIF1, NULL, 0);

    packet2_t *packet = packet2_create(32, P2_TYPE_NORMAL, P2_MODE_CHAIN, 1);
    packet2_vif_add_micro_program(packet, 0, add_CodeStart, add_CodeEnd);
    packet2_utils_vu_add_unpack_data(packet, 0, input, 2, 0);
    packet2_utils_vu_add_start_program(packet, 0);
    packet2_utils_vu_add_end_tag(packet);

    FlushCache(0);
    dma_channel_send_packet2(packet, DMA_CHANNEL_VIF1, 1);
    dma_channel_wait(DMA_CHANNEL_VIF1, 0);
    vu1_wait();

    printf("%.1f %.1f %.1f %.1f\n", VU1_DATA[8], VU1_DATA[9], VU1_DATA[10], VU1_DATA[11]);

    packet2_free(packet);
    SleepThread();
    return 0;
}
```

Output:

```
11.0 22.0 33.0 44.0
```

### Rules

- Declare `<name>_CodeStart` and `<name>_CodeEnd` as `extern u32` arrays.
- VU1 data memory starts at `0x1100C000`. One quadword is four floats.
- The DMA channel stops before VU1 stops. Before you read the result, wait for VIF1 and then for VU1.

## Command line

```
vcl [options] <file.vcl|file.vsm>
```

The file extension selects the input language. `-x vcl` or `-x vsm` overrides it. `vcl` assembles a `.vsm` file and does not compile it.

### Example session

| Command | Result |
|---|---|
| `vcl -c transform.vcl -o transform.vo` | Writes an object |
| `vcl -S transform.vcl -o transform.vsm` | Writes scheduled VSM text |
| `vcl -c transform.vsm -o transform.vo` | Assembles the VSM text |
| `vcl -fcost-report -S transform.vcl -o transform.vsm` | Writes VSM text and prints the cost report |
| `vcl-objdump -d transform.vo` | Disassembles the object |

### Phases

| Option | Result |
|---|---|
| `-E` | Preprocesses and prints the result |
| `-fsyntax-only` | Parses and allocates registers, writes no output |
| `-S` | Writes scheduled VSM text |
| `-c` | Writes a `.vo` object (default) |
| `-o <file>` | Sets the output file. `-` is standard output |

### Preprocessor

| Option | Effect |
|---|---|
| `-I <dir>` | Adds an include directory |
| `-D <name[=value]>` | Defines a symbol |
| `-U <name>` | Removes a definition |
| `-include <file>` | Includes a file before the source |
| `-fpreprocessed` | Skips the preprocessor |
| `-MD`, `-MMD` | Writes a dependency file |
| `-MF <file>`, `-MT <target>` | Set the dependency file name and target |

### Code generation

| Option | Effect |
|---|---|
| `-O0` | No software pipelining and no search |
| `-O1` | No software pipelining |
| `-O2` | Full optimization (default) |
| `-fno-software-pipeline`, `-fno-loops` | Does not pipeline loops |
| `-finterlock` | Removes the padding for VF and VI hazards. The hardware interlocks handle them |
| `-fno-search` | Keeps the first register assignment |
| `-n` | Uses the new field syntax |
| `-fverbose-vsm` | Copies source lines into the VSM text as comments |
| `-fshow-encoding` | With `-S`, adds the instruction bytes as comments |

`vcl` accepts and ignores `-fno-auto-end-bit`, `-fno-align`, `-fgenerate-mpg` and `-funique-prefix=`.

`-finterlock` did not make code faster on a PS2 console. Flag hazards stay padded.

### Reports

| Option | Output |
|---|---|
| `-Rregalloc` | Register allocation |
| `-Rschedule` | For each loop, if it was pipelined, and if not, why |
| `--print-schedule-slots[=json]` | Issue slots for each block |
| `--print-instructions[=json]` | Instruction table |

### vcl-objdump

| Option | Effect |
|---|---|
| `-d` | Disassembles the code section |
| `-h` | Prints section headers |
| `-t` | Prints the symbol table |
| `-r` | Prints relocations |
| `-s` | Prints section contents as hex |
| `-j <section>` | Limits `-d` and `-s` to one section |
| `--start-address`, `--stop-address` | Limit the address range |
| `--no-show-raw-insn` | Hides instruction bytes |
| `--no-addresses` | Hides addresses |

With `-d --no-addresses --no-show-raw-insn`, the output assembles to the same object.

## Cost reports

A cost report shows the static cost of the generated code: cycles for each block, stalls, slot use and weighted totals.

```sh
vcl -fcost-report -S transform.vcl -o transform.vsm
```

| Option | Effect |
|---|---|
| `-fcost-report[=<file>]` | Writes the report, to a file if you give one |
| `-fcost-report-format=text\|json\|markdown` | Sets the format. `markdown` needs `-fcost-baseline` |
| `-fcost-loop-weights=<label>=<n>,...` | Sets the weight of named loops. `ps2gl` selects a preset |
| `-fcost-baseline=<file.vsm>` | Compares the output with a VSM file |
| `-Wcost-regression` | Warns if the output is slower than the baseline. With `-Werror`, it fails |
| `-fcost-compare-list=<file>` | Compares VSM file pairs. Each line is `baseline candidate`. Use no input file |
| `-fcost-compare-list-check=<metric>` | Fails if a candidate is slower for the metric, for example `static_cycles` |

### Loop weights

A software pipelined loop has a longer prologue and a shorter loop. Without a loop weight, the total can show the pipelined program as slower. Give the weight for the loop that you measure:

```sh
vcl -S -O1 transform.vcl -o o1.vsm
vcl -S transform.vcl -o o2.vsm -fcost-report -fcost-baseline=o1.vsm -fcost-loop-weights=loop=100
```

| Metric | `-O1` | `-O2` |
|---|---|---|
| Static cycles | 24 | 28 |
| Weighted estimated cycles, `loop=100` | 1806 | 1414 |

### Limits

The model counts stalls from `div` and `sqrt` throughput and from `waitq` and `waitp`. It does not model VF or VI interlocks. Use the result as a lower limit, not as a measurement.

## Limits

- `ps2build` accepts `.vcl` sources only on `ee` targets.
- `ps2build` assembles a `.vsm` source with `dvp-as`, not with `vcl`.
- `vcl` does not accept `#include` or `#define`. Use `.include` and `.assigna`.
- `vcl` does not move registers to data memory. If a program needs more registers than the VU has, the build fails with `Register allocation ran out of registers`.
- The same message appears if you use virtual registers without `.init_vf_all` and `.init_vi_all`.
- The cost report is a static model. It does not measure the program.
