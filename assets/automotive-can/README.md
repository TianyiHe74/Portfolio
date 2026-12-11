# Drive-by-wire car photos, video and diagrams

- [Assembled car](assembled-car.jpg). Our controller PCB sits on standoffs above the Raspberry Pi.
- [Driving video](car-driving.mp4). Eight seconds on the lab floor at recorded speed, without audio. The [poster](car-driving-poster.jpg) is a frame from the clip.
- [KiCad board render](pcb-top.png) and [top-side Gerber preview](pcb-layout.png). Both come from our November 2, 2026 design review. The render shows the parts for which we had 3D models.
- [Two-link test diagram](two-cut-route.svg) and [mobile version](two-cut-route-mobile.svg). These show the surviving CAN path in the November 10 bench test.

On November 10, we compared the event histories from the Pi and two Nucleo boards. The index, term and event matched across all three for entries 1 through 3,566. Each node kept its own display timestamps. The hardware test used firmware and Pi software from `107269a` and the Windows launcher from `b693c57`.

On December 9, the assembled car’s raised wheels turned forward and stopped on pedal release. We also compared the pack-voltage reading with a meter at one operating point. We tested the later CAN retry change in software and have no on-car timing measurement for it.
