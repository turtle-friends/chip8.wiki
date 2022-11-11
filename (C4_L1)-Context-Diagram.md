```mermaid
C4Context
title System Context Diagram for Chip8
Enterprise_Boundary(chip8, "Chip 8") {
  Person(person, "Player", "The person that interacts")
  System(emulator, "Chip8 Emulator", "Classic video game emulator")
}

Rel(person, emulator, "Plays")
```