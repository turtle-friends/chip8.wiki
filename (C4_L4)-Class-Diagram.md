```mermaid
classDiagram
class Runner {
  + main()
}

class Emulator {
  - kHeight: uint16_t
  - kWidth: uint16_t
  - m_background: SDL_Surface*
  - m_evt: SDL_Event
  - m_quit: bool
  - m_screen: SDL_Surface*
  - m_window: SDL_Window*
  + Emulator()
  + ~Emulator()
  - Setup()
  - ShowWindow()
  - Terminate()
}

class Pipeline {
  # m_opcodes: Opcode
  # m_cpu: Cpu
  # m_ram: Ram
  # m_stack: Stack
  + Start()
}

class Opcode {
 - m_instructions: Map<string, func*>
 - Opcode()
 - Add(uint8_t&, uint8_t)
 - Clear()
 - Draw(uint8_t, uint8_t, uint8_t)
 - JumpToAddress(uint16_t)
 - Load(uint8_t&, uint8_t)
 + GetInstruction(string): func*
 + GetInstructions(): string
}

class Cpu {
 - m_reg: Map<string, void*>
 - m_v: uint8_t[]
 - m_sp: uint8_t
 - m_i: uint16_t
 - m_pc: uint16_t
 - m_dt: uint8_t
 - m_st: uint8_t
 + SetRegister(string, void*)
 + GetRegister(string): void*
 + RunInstruction(string)
}

class Stack {
 - m_buf: uint16_t[]
 - Stack()
 + Push(uint16_t)
 + Pop(): uint16_t
}

class Ram {
 - m_buf: uint8_t[]
 - Ram()
 + SetBuffer(uint8_t)
 + GetBuffer(): uint8_t[]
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