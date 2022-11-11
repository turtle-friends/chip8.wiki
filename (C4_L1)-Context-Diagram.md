```mermaid
C4Context
title System Context Diagram for Chip8
Enterprise_Boundary(chip8, "Chip 8 Emulator") {
  Person(person, "Player", "The person that interacts")
  System(emulator, "Chip8", "Classic video game emulator")
}

Rel(person, emulator, "Plays")
```