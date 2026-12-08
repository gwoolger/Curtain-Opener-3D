# Curtain-Opener-3D
This repo will contain all the CAD files for a case to hold a stepper motor a microcontroller and a custom PCB to control the opening of curtains

The PCB can be skipped and parts from it soldered with wires if needed.

PCB repo: [gwoolger/Curtain-Opener-PCB](Https://github.com/gwoolger/Curtain-Opener-PCB)

This is the style of curtain cord it will work with. Essentially a curtain where it can replace the curtain tensioner.

![Curtain cord image](images/Curtain_Cord.png)

---
This is the Stepper Motor that I am designing for. Decided to go for a Nema 17 pancake for its cheap price, and easyness to source. As well as being small but fairly powerful.

![photo of stepper used](images/stepper.png)


## The Design

![cad design - fusion 360 section analysis](<images/Screenshot 2026-10-14 204101.png>)
![cad design](<images/Screenshot 2026-10-14 205306.png>)

## Repo layout

in 3d_models\
 - Original Fusion 360 file
 - .step files for each printed part

## Parts
The CAD models are designed for M3 screws, with space for threaded inserts. Female ends currently sized for gluing inserts into jlc3dp resin prints as opposed to fdm.


## BOM

| Part | Price | Link |
| :--- | :--- | :--- |
| 3D prints | $33.11 | JLC3DP |
| discount1 | -$20.00 | JLC3DP |
| | | |
| Long M3 Screws | $1.84 | [Aliexpress](https://aliexpress.com) |
| Threaded Insert and Screws Kit | $9.88 | [Aliexpress](https://aliexpress.com) |
| 608 Ball Bearings | $1.99 | [Aliexpress](https://aliexpress.com) |
| M3 Nuts | $1.05 | [Aliexpress](https://aliexpress.com) |
| | | |
| **Total** | **$27.87** | |

[BOM.csv](BOM.csv) is the Half Life project grant, as that cannot be changed, as it gets overwritten during syncs, so have the updated BOM of what I purchsed in [BOM_what_i_purchased.csv](BOM_what_i_purchased.csv)