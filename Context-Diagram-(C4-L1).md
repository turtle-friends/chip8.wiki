```mermaid
C4Context
title System Context Diagram for Chip8
Enterprise_Boundary(chip8, "Chip 8") {
  Person(person, "Player")
  System(emulator, "Chip8 Emulator")
}

Rel(person, emulator, "Plays")
```