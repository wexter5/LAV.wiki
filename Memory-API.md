4.2. memory — Прямой доступ к оперативной памяти

Низкоуровневые операции на уровне чистого C/C++:
code Lua

import "memory"

-- 1. Выделение сырого блока памяти (в байтах)
local ptr = memory.alloc(1024)

-- 2. Запись и чтение по адресу (с опциональным смещением)
memory.write_i32(ptr, 1337)
memory.write_float(ptr, 99.5, 4) -- запись со смещением в 4 байта

print("Int32:", memory.read_i32(ptr))
print("Float:", memory.read_float(ptr, 4))

-- 3. Освобождение памяти
memory.free(ptr)

-- 4. Чтение и запись памяти ЧУЖИХ процессов (для трейнеров / читов / мониторинга)
local proc = memory.open_process("game.exe")
if proc then
    local hp = memory.read_proc_i32(proc, 0x12345678)
    memory.write_proc_i32(proc, 0x12345678, 999) -- изменение значения в памяти игры
end

