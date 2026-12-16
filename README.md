# fusion-psa: benchtop two-bed PSA test rig

A minimal two-bed (Skarstrom) pressure swing adsorption test rig. It is plumbed in 1/4 in 316 SS tube and modeled as an assembly in Autodesk Fusion with vendor CAD from McMaster-Carr and Swagelok. It sits in a compact tower on a 1 in T-slot frame with 3D-printed brackets.

The model covers **process piping and mechanical support only**. Wiring, controls, pumps, instruments and the adsorbent are not modeled.

![Rig, front-left view](images/rig_iso_front_left.png)

| | |
|---|---|
| Overall envelope, with frame | 12.5 in W x 25.6 in H x 15.1 in D (the frame base is 10 x 15 in) |
| Beds | 2 x 300 cm³ (304L-HDF4-300, 2 in OD, about 6.3 in straight section) |
| Product tank | 500 cm³, flow-through |
| Tubing | 1/4 in OD x 0.035 in wall 316 SS, 26 runs, about 67 in total, 9/16 in bend radius |
| Valves | 6 x 2-way solenoid (24 VDC), 2 x check, 2 x needle, 1 x regulator |
| Max working pressure | **145 psig**, set by the solenoid valves (Cv 0.21 version) |

## Process flow

```mermaid
flowchart LR
    FEED([FEED IN]) --> PR1[PR-1 regulator]
    PR1 --> TF((Tee F))
    TF --> SVFA[SV-FA] --> TBA((Tee BA))
    TF --> SVFB[SV-FB] --> TBB((Tee BB))
    TBA <--> BA[(Bed A)]
    TBB <--> BB[(Bed B)]
    TBA --> SVEA[SV-EA] --> TE((Tee E))
    TBB --> SVEB[SV-EB] --> TE
    TE --> VENT([VENT])
    BA <--> TTA((Tee TA))
    BB <--> TTB((Tee TB))
    TTA <--> SVPU[SV-PU] <--> NVPU[NV-PU purge] <--> TTB
    TTA --> CVA[CV-A] --> TP((Tee P))
    TTB --> CVB[CV-B] --> TP
    TP --> TK[(TK-1 product tank)]
    TK --> NVPR[NV-PR] --> SVPR[SV-PR] --> PROD([PRODUCT OUT])
```

- **Feed:** gas goes through the regulator into the feed header at the front, then through feed valve SV-FA or SV-FB into the bottom of either bed.
- **Exhaust:** each bed bottom also tees to an exhaust valve (SV-EA, SV-EB) in the back row. Both exhaust valves feed a common vent.
- **Product:** the check valves CV-A and CV-B take product off each bed top into the product tee. Product enters the top of the tank, leaves from the bottom, and goes through the needle valve NV-PR and the on/off solenoid SV-PR to PRODUCT OUT. The check valves stop the tank from back-feeding the beds.
- **Purge and equalization:** a purge loop behind the bed tops joins them through the solenoid SV-PU and the needle valve NV-PU. Set the purge rate with the needle valve; the solenoid switches it on and off. With both beds' feed and exhaust valves closed, the same path also does a top-to-top pressure equalization.

### Example valve sequence (O = open, C = closed)

| Step | SV-FA | SV-EA | SV-FB | SV-EB | SV-PU | SV-PR | What happens |
|---|---|---|---|---|---|---|---|
| 1. A adsorbs, B purges | O | C | C | O | O | O | Feed pressurizes A, and product flows through CV-A to the tank. A slice of A's product purges B and vents through SV-EB. |
| 2. Equalize (optional) | C | C | C | C | O | O | Top-to-top equalization from A to B through NV-PU |
| 3. B adsorbs, A purges | C | O | O | C | O | O | Mirror image of step 1 |
| 4. Equalize (optional) | C | C | C | C | O | O | Top-to-top equalization from B to A |

To run a step with no purge, keep SV-PU closed. SV-PR can stay open for continuous product draw, or be cycled. All solenoids are normally closed, so the rig isolates itself when power is lost.

## Layout

| | |
|---|---|
| ![Front](images/rig_front.png) | ![Back-right](images/rig_iso_back_right.png) |

- **Beds and tank:** the beds are on 4.5 in centers, and the product tank stands between them.
- **Bottom tees:** the run goes front to back, with the branch up into each bed. The feed valves are in a front row and the exhaust valves in a back row, with coils up beside the beds.
- **Headers:** the feed header runs across the front and the exhaust header across the back. The vent exits to the right.
- **Regulator:** it sits low in the center, knob facing the operator, held in a printed panel bracket. FEED IN exits to the left.
- **Top tees:** the run goes front to back. The check valves point forward into the product tee, and the purge loop (SV-PU, NV-PU) runs behind.
- **Bottom of the tank:** NV-PR, then SV-PR, then PRODUCT OUT, which exits at the back.

![Process piping only](images/process_piping_only.png)

## Frame

![Frame only](images/frame_only.png)

The frame uses 1 in T-slot rail (McMaster 47065T101, 80/20 1010-compatible), 1/4-20 hardware and 3D-printed brackets.

| Member | Qty | Length | Placement |
|---|---|---|---|
| Base side rail | 2 | 15 in | Front to back, on 9 in centers |
| Base crossbar | 2 | 8 in | One flush with the rear ends of the side rails, one under the regulator |
| Upright | 2 | 16.5 in | On the side rails, 5.5 in (to center) from the rear end |
| Saddle crossbar | 2 | 8 in | Between the uprights, behind the cylinders. Tops at 13.9 in and 17.5 in above the bench. |

Cut both 4 ft sticks the same way: 16.5 + 15 + 8 + 8 in (47.5 in plus kerfs).

The rail is joined with 16 corner brackets:
- 4 at the upright feet
- 8 at the saddle crossbars (top and bottom of each end)
- 4 at the base crossbar ends

### Printed parts (`printed-parts/`, STL in mm and STEP)

| Part | Qty | What it does |
|---|---|---|
| `PRINT_CYL_SADDLE` | 2 | Cradles the backs of all three cylinders. Bolts to the front face of a saddle crossbar with 3 screws, counterbored inside the cradles. Two 1/2 in hook-and-loop straps, joined end to end, wrap the fronts of the cylinders, pass through the slots at the saddle ends, and run behind the saddle above the crossbar. |
| `PRINT_REG_PANEL_BRACKET` | 1 | A 0.2 in panel plate with a 1.32 in hole for the regulator's panel-mount nut. It bolts to the top of the front base crossbar and stiffens the regulator against knob torque. |
| `PRINT_BENCH_TAB` | 4 | Bolts into the outer T-slot of a side rail and has a countersunk hole for screwing the rig to a bench. Leave these off if the rig will stand free. |

Suggested print settings: PETG or ASA, 4 perimeters, 40% infill. The saddle is 200 mm long. Print it on its back face so the cradles face up.

## Bill of materials

See [`BOM.md`](BOM.md) (or [`bom.csv`](bom.csv)) for all parts with vendor part numbers, and [`tube_cut_list.csv`](tube_cut_list.csv) for the 26 tube runs. Known McMaster prices as of Dec 2026 total about **$3,275** ($3,043 process + $232 frame). That doesn't include the two Swagelok cylinder part numbers (sign in for pricing) or the tubing.

## Notes and caveats

- **Flow direction:** the vendor CAD has no flow arrows or IN/OUT marks on the check valves or solenoids. They are oriented for the intended flow in the model, but check the markings on the real parts when you build. The direct-acting solenoids must see inlet pressure on their IN port.
- **Pressure rating:** the solenoids (145 psi) set the limit. The cylinders are rated 1800 psig, the tube fittings 4000 psi, the check and needle valves 3000 psi or more, and the regulator inlet 3500 psi.
- **Regulator spare ports:** the two extra 1/4 NPT ports on the regulator are plugged with 8000 psi plugs, because one may be on the inlet side. Swap one for a gauge if you want.
- **Open stubs:** FEED IN, VENT and PRODUCT OUT end as open 1/4 in tube for connecting to your supply, vent line and analyzer.
- **Bends:** every bend has at least 0.82 in of straight tube between the tube end and the start of the bend, roughly the usual 13/16 in minimum for 1/4 in tube.
- **Interference check:** the only overlaps are the threaded NPT engagements, which is normal for modeled threads. No tube, valve or frame part hits anything else.
- **Solenoid wiring:** the wire-lead bodies are hidden in the model. Electrical is out of scope.
- **Vendor CAD:** the vendor models are not redistributed here. Download them from the part links in the BOM. Everything in `printed-parts/` is original to this project.

## Design history

v1 was a flat panel layout (25.8 x 36.7 x 5.6 in). The compact tower's process piping alone measures 7.0 x 24.3 x 14.3 in: about 54% less volume and 12 in shorter. The tower also added the purge and product solenoids.

![v1 flat layout](images/v1_flat_layout.png)
