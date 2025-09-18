# ranta.code-workspace.txt
@Ranta24 ➜ /workspaces/ranta (main) $ python
Python 3.12.1 (main, Jul 10 2025, 11:57:50) [GCC 13.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
Ctrl click to launch VS Code Native REPL
>>> print(31, 18, 79)
31 18 79
>>> 
>>> print(47, 52, 150, sep="  ")
47  52  150
>>> 
>>> print(50)
50
>>> print(10)
10
>>> print(5)
5
>>> print(10)
10
>>> print(21)
21
>>> print(1)
1
>>> print(2)
2
>>> print("{:.3f}".format(pi))
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'pi' is not defined
>>> pi = 3.1415926
>>> print(int(pi * 1000 + 0.5) / 1000)
3.142
>>> e = 2.71828
>>> print(int(e * 10 + 0.5) / 10)
2.7
>>> input("Введите число: ")
Введите число: 4
'4'
>>> print("Вы ввели число {}".format(4))
Вы ввели число 4
>>> Составить программу вывода на экран числа, вводимого
  File "<stdin>", line 1
    Составить программу вывода на экран числа, вводимого
              ^^^^^^^^^
SyntaxError: invalid syntax
>>> с клавиатуры. После выводимого числа должно следовать сообще-
  File "<stdin>", line 1
    с клавиатуры. После выводимого числа должно следовать сообще-
      ^^^^^^^^^^
SyntaxError: invalid syntax
>>> ние «– вот какое число Вы ввели».
  File "<stdin>", line 1
    ние «– вот какое число Вы ввели».
        ^
SyntaxError: invalid character '«' (U+00AB)
>>> input("Введите число: ")
Введите число: 8
'8'
>>> print(f"{8} – вот какое число Вы ввели")
8 – вот какое число Вы ввели
>>> input("Введите ваше имя: ")
Введите ваше имя: Артем
'Артем'
>>> print(Артем)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'Артем' is not defined
>>> input("Введите ваше имя: ")
Введите ваше имя: Артем
'Артем'
>>> print(f"Вы ввели имя: {Артем}")
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'Артем' is not defined
>>> input("Введите ваше имя: ")
Введите ваше имя: artem
'artem'
>>> print(artem)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'artem' is not defined. Did you mean: 'aiter'?
>>> input("Введите ваше имя: ")
Введите ваше имя: ranta
'ranta'
>>> print(f"Вы ввели имя: {ranta}")
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'ranta' is not defined. Did you mean: 'range'?
>>> input("Введите ваше имя: ")
Введите ваше имя: range
'range'
>>> print(f"Вы ввели имя: {range}")
Вы ввели имя: <class 'range'>
>>> input("Введите название команды: ")
Введите название команды: Краснодар
'Краснодар'
>>> print(f"{Краснодар} – это чемпион!")
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'Краснодар' is not defined
>>> input("Введите название команды: ")
Введите название команды: Krasnodar
'Krasnodar'
>>> print(f"{Krasnodar} – это чемпион!")
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'Krasnodar' is not defined
>>> input("Введите название команды: ")
Введите название команды: krasa
'krasa'
>>> print("{} – это чемпион!".format(krasa))
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'krasa' is not defined
>>> input("Введите название команды: ")
Введите название команды: Бавария
'Бавария'
>>> print("{} – это чемпион!".format(Бавария))
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'Бавария' is not defined
>>> input("Введите имя: ")
Введите имя: range
'range'
>>> print(f"Привет, {range}!")
Привет, <class 'range'>!
>>> int(input("Введите целое число: "))
Введите целое число: 13
13
>>> print(f"Предыдущее число: {13 - 1}")
Предыдущее число: 12
>>> print(f"Следующее число: {13 + 1}")
Следующее число: 14
>>> int(input("Введите первое число: "))
Введите первое число: 4
4
>>> int(input("Введите второе число: "))
Введите второе число: 7
7
>>> int(input("Введите третье число: "))
Введите третье число: 9
9
>>> print(f"{4} {7} {9}")
4 7 9
>>> int(input("Введите первое число: "))
Введите первое число: 1
1
>>> int(input("Введите второе число: "))
Введите второе число: 9
9
>>> int(input("Введите третье число: "))
Введите третье число: 6
6
>>> int(input("Введите четвертое число: "))
Введите четвертое число: 3
3
>>> print(1, 9, 6, 3)
1 9 6 3
>>> print("а) 5 10")
а) 5 10
>>> print("7 см")
7 см
>>> print("\nб) 100 t")

б) 100 t
>>> print("1949 v")
1949 v
>>> print("\nв) x 25")

в) x 25
>>> print("x y")
x y
>>> print("а) 2 кг")
а) 2 кг
>>> print("13 17")
13 17
>>> print("\nб) а 1")

б) а 1
>>> print("19 b")
19 b
>>> print("\nв) x y")

в) x y
>>> print("5 y")
5 y
>>> '/workspaces/ranta/README.md'
'/workspaces/ranta/README.md'
>>> '/workspaces/ranta/ranta.code-workspace'
'/workspaces/ranta/ranta.code-workspace'
>>> {
... 
