![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/test/badge.svg)

# Inverters (Tiny Tapeout 06)

A Tiny Tapeout 06 design with 11 inverters and one D flip-flop. I made it to compare measurements of a digital standard-cell inverter with those of the inverter on my analog tile, [tt06-programmable-thing](https://github.com/JamesTimothyMeech/tt06-programmable-thing).

Every inverter is the same Sky130 standard cell (`sky130_fd_sc_hd__inv_2`), so they are all the same size.

- Datasheet: [docs/info.md](docs/info.md)
- Pinout: [info.yaml](info.yaml)
- Wokwi circuit: https://wokwi.com/projects/395134712676183041

## How it works

| Input | Output | Between them |
| --- | --- | --- |
| `ui[0]` | `uo[0]` | D flip-flop, copies the input on each rising edge of `clk` |
| `ui[1]` to `ui[7]` | `uo[1]` to `uo[7]` | one inverter each |
| `uio[0]`, `uio[2]`, `uio[4]`, `uio[6]` | `uio[1]`, `uio[3]`, `uio[5]`, `uio[7]` | one inverter each |

Two inputs also control the bidirectional pins:

- **`ui[7]` = 1** turns on the outputs `uio[1]`, `uio[3]`, `uio[5]` and `uio[7]`.
- **`ui[6]` = 1** turns `uio[0]`, `uio[2]`, `uio[4]` and `uio[6]` into outputs that drive 0. Keep it at 0 while you drive those pins.

## Repository layout

| Path | Contents |
| --- | --- |
| `src/project.v`, `src/cells.v` | The design, exported from Wokwi |
| `test/test.py`, `test/tb.v` | cocotb simulation tests |
| `test/chip/test_on_chip.py` | Test for the fabricated chip on the TT06 demoboard |
| `docs/info.md` | Datasheet text |

## Testing

### In simulation

Needs [Icarus Verilog](https://steveicarus.github.io/iverilog/) and Python.

```bash
cd test
pip install -r requirements.txt
make
```

This runs the RTL tests. `make GATES=yes` runs the same tests on the gate-level netlist (needs `PDK_ROOT` set and `gate_level_netlist.v` from the GDS build).

CI runs both on every push: the `test` workflow runs the RTL tests, and the `gl_test` job in the `gds` workflow runs the gate-level tests on the netlist that the GDS build produces.

### On the real chip

1. Turn the `ui_in` DIP switches off and unplug any PMODs.
2. Copy the test to the demoboard:

   ```bash
   mpremote cp test/chip/test_on_chip.py :
   ```

3. In the board's MicroPython REPL, where `tt` already exists:

   ```python
   import test_on_chip
   test_on_chip.run(tt)
   ```

It prints PASS or FAIL for each check, then a summary.

### Analog experiments

With a signal generator and an oscilloscope you can go further: drive the inverters with a square wave and measure their delay, put inverters in parallel to look for speed differences, or bias one with a feedback resistor to use it as an amplifier ([video](https://www.youtube.com/watch?v=03Ds1TnoMbA)). Does it behave like the inverter on the analog tile? If not, why?

## About Tiny Tapeout

[Tiny Tapeout](https://tinytapeout.com) is an educational project that makes it easier and cheaper than ever to get digital designs manufactured on a real chip.

## License

Apache 2.0, see [LICENSE](LICENSE).
