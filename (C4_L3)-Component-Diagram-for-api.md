```mermaid
C4Component
title [Component] Chip8 Emulator - api

Person(player, "Player", "The person that interacts")


Container_Boundary(emulator, "Chip8 Emulator") {
   Container(gui, "gui", "", "Window and user handler")
   Container_Boundary(api, "api") {
      Component(pipeline, "Pipeline.cpp", "", "Runs Cpu fetch, decode, and execute steps")
      Component(cpu, "Cpu.cpp", "", "Executes instructions")
      Component(opcode, "Opcode.cpp", "", "The different supported instructions")
      Component(ram, "Ram.cpp", "", "Manages and stores data")
      Component(stack, "Stack.cpp", "", "Separate temporary storage")
   }
   Rel(gui, pipeline, "Starts")
   Rel(pipeline, cpu, "Executes")
   Rel(cpu, opcode, "Runs")
}

Rel(player, gui, "Interacts on")
```