4.1. window — Оконный интерфейс и 2D-графика

Создание нативных окон Windows с аппаратной двойной буферизацией (без мерцания):
code Lua

import "window"

-- window.create(заголовок, ширина, высота)
local win = window.create("LAV Window", 800, 600)

while win:is_open() do
    window.poll() -- Обработка системных событий Windows

    win:clear(20, 20, 25) -- Очистка цветом (R, G, B)
    win:draw_rect(50, 50, 120, 80, 255, 70, 70) -- Рисование прямоугольника (x, y, w, h, R, G, B)
    win:draw_text("Привет из LAV!", 60, 60, 255, 255, 255) -- Вывод текста (текст, x, y, R, G, B)
end

    window.msgbox(title, text) — системное всплывающее диалоговое окно.

    win:close() — закрыть окно программно.


