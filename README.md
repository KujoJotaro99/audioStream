# Audio Stream

Audio streaming design for CSE 225 at UCSC. Audio from the Digilent I2S2 PMOD crosses between the I2S clock domain and the system clock domain through two asynchronous FIFOs, then plays back out.

## Project Specifications

Target device: Lattice iCE40UP5K (iCEBreaker), SG48 package

Logic cells: 701 of 5280 (13%)

Block RAM: 6 of 30 (20%)

Post-route Fmax (nextpnr): 60.6 MHz write domain, 60.7 MHz read domain.

Clock source: 12 MHz oscillator, PLL output at 22.5 MHz

## Critical Path

rd_ptr_l -> Gray conversion LUT -> LUT -> ready_i LUT -> rd_addr LUT -> rd_ptr_l

rd_to_wr.sync_q2 -> ready_o LUT -> ready_o LUT -> ready_o LUT -> ready_o pin -> valid_i LUT -> wr_ptr enable

## Build

```
cd syn/icebreaker
make synth place
```
