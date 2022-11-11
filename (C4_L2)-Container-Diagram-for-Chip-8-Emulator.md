```mermaid
C4Container
title Container Diagram for Chip8 Emulator

Person(player, "Player", "The person that interacts")

Container_Boundary(emulator, "Chip8 Emulator") {
   Component(gui, "gui", "", "Window and user handler")
   Component(api, "api", "", "All of the Chip8 logic")

   Rel(gui, api, "Calls")
   Rel(player, gui, "Interacts on")
}

```