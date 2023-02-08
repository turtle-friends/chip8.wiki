```mermaid
classDiagram
class Runner {
  +main()
}

class Emulator {
  -uint16_t kHeight
  -uint16_t kWidth
  -SDL_Surface* m_background
  -SDL_Event m_evt
  -bool m_quit
  -SDL_Surface* m_screen
  -SDL_Window* m_window
  +Emulator()
  +~Emulator()
  -Setup()
  -ShowWindow()
  -Terminate()
}

class Pipeline {
  -Cpu m_cpu
  -Ram m_ram
  -Stack m_stack
  +Start()
}

class Opcode {
 -map<string, func*> m_instructions
 -Add(uint8_t&, uint8_t)
 -Clear()
 -Draw(uint8_t, uint8_t, uint8_t)
 -JumpToAddress(uint16_t)
 -Load(uint8_t&, uint8_t)
 +GetInstruction(string): func_ptr
 +GetInstructions(): string
}

class Cpu {
 -Opcode m_opcodes
 -map<string, void*> m_reg
 -uint8_t[] m_v
 -uint8_t m_sp
 -uint16_t m_i
 -uint16_t m_pc
 -uint8_t m_dt
 -uint8_t m_st
 +SetRegister(string, void*)
 +GetRegister(string): ptr_void
 +RunInstruction(string)
}

class Stack {
 -uint16_t[] m_buf
 +Push(uint16_t)
 +Pop(): uint16_t
}

class Ram {
 -uint8_t k_RamSize
 -uint8_t[] m_buf
 +SetAddress(uint8_t, uint8_t)
 +GetByte(uint8_t): uint8_t
}

Pipeline *-- Cpu
Cpu *-- Opcode
Opcode o-- Ram
Opcode o-- Stack
Runner o-- Emulator
Emulator o-- Pipeline
```