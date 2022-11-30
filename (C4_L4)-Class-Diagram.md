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
  #Opcode m_opcodes
  #Cpu m_cpu
  #Ram m_ram
  #Stack m_stack
  +Start()
}

class Opcode {
 -map<string, func*> m_instructions
 -Opcode()
 -Add(uint8_t&, uint8_t)
 -Clear()
 -Draw(uint8_t, uint8_t, uint8_t)
 -JumpToAddress(uint16_t)
 -Load(uint8_t&, uint8_t)
 +GetInstruction(string) func_ptr
 +GetInstructions() string
}

class Cpu {
 -map<string, void*> m_reg
 -uint8_t[] m_v
 -uint8_t m_sp
 -uint16_t m_i
 -uint16_t m_pc
 -uint8_t m_dt
 -uint8_t m_st
 +SetRegister(string, void*)
 +GetRegister(string) void_ptr
 +RunInstruction(string)
}

class Stack {
 -uint16_t[] m_buf
 -Stack()
 +Push(uint16_t)
 +Pop() uint16_t
}

class Ram {
 -uint8_t[] m_buf
 -Ram()
 +SetBuffer(uint8_t)
 +GetBuffer() uint8_t[]
}

Pipeline *-- Cpu
Pipeline *-- Opcode
Opcode o-- Ram
Opcode o-- Stack
Runner o-- Emulator
Emulator o-- Pipeline

<<abstract>> Pipeline

Pipeline <|-- SimplePipeline
Pipeline <|-- AdvancedPipeline

```