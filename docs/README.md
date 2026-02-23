ДЗ №2: Доровской Евгений
Использовались команды:
1. git checkout/switch - создание и смены ветки
2. git reset --hard HEAD~1 - принудительное удаление последнего коммита
3. git reset --soft HEAD~2 - слияние двух последних коммитов
4. git status, commit, log, add
5. git restore --worktree --source develop - возврат файлов (readme, calculate) к состоянию develop
6. git rm - удаление файлов (circle, square)

# How to use calculator:
1. Run `python calculate.py`
2. Enter the figure name. Available are Circle, Square.
3. Enter the function: Area or Perimeter.
4. Enter figure sizes. Radius for circle, one side for square.
5. Get the answer!

# Math formulas
## Area
- Circle: `S = πR²`
- Rectangle: `S = ab`
- Square: `S = a²`
- Triangle: `S = sqrt(p * (p-a) * (p-b) * (p-c))` where p is semiperimeter

## Perimeter
- Circle: `P = 2πR`
- Rectangle: `P = 2a + 2b`
- Square: `P = 4a`
- Triangle: `P = a + b + c`

