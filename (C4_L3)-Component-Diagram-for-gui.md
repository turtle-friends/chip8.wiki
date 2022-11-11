```mermaid
C4Component
title [Component] Chip 8 Emulator - gui

Person(player, "Player", "The person that interacts")


Container_Boundary(emulator, "Chip8 Emulator") {
   Container_Boundary(gui, "gui") {
      Component(runner, "Runner.cpp", "", "Runs the main function")
      Component(emulator, "Emulator.cpp", "", "Creates the GUI window and handles events")

      Rel(player, runner, "Interacts on")
      Rel(runner, emulator, "Creates a window")
   }
   
   Container(api, "api")
   Rel(emulator, api, "Calls")
}
```