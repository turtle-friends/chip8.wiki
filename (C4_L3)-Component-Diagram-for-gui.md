```mermaid
C4Component
title [Component] Chip8 Emulator - gui

Person(player, "Player", "The person that interacts")


Container_Boundary(emulator, "Chip8 Emulator") {
   Container_Boundary(gui, "gui") {
      Component(emulator, "Emulator.cpp", "", "Creates the GUI window and handles events")
      Component(runner, "Runner.cpp", "", "Runs the main function")      

      Rel(player, runner, "Interacts on")
      Rel(runner, emulator, "Handles events")
   }
   
   Container(api, "api", "", "All of the Chip8 logic")
   Rel(emulator, api, "May Call")
}
```