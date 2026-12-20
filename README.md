# NeoDruk
[Druk](https://druk.sh) - Это современный терминальный редактор кода написанный [letstri](https://github.com/letstri).

Сейчас druk ушёл в архив :(
*(https://github.com/letstri/druk)*

NeoDruk - Это форк druk который продолжает развивать его. (надеюсь не в худшую сторону)

## Установка
1 Откройте страницу [релизов](https://github.com/sunterw/neodruk/releases)
**https://github.com/sunterw/neodruk/releases**

2 Выберете архитектуру/ОС и установите архив

3 Распакуйте архив в удобный каталог и перейдите в него

4 Запустите скрипт install.sh с правами суперпользователя
```bash
sudo ./install.sh
```

5 Добавьте каталог /opt/neodruk/bin в PATH для вашей оболочки
```bash
echo 'export PATH="/opt/neodruk/bin:$PATH"' >> ~/.bashrc
```

```zsh
echo 'export PATH="/opt/neodruk/bin:$PATH"' >> ~/.zshrc
```

```ksh
echo 'export PATH="/opt/neodruk/bin:$PATH"' >> ~/.kshrc
```

```csh
echo 'set path = ( /opt/neodruk/bin $path )' >> ~/.cshrc
```

```tcsh
echo 'set path = ( /opt/neodruk/bin $path )' >> ~/.tcshrc
```

```sh/ash/dash
echo 'export PATH="/opt/neodruk/bin:$PATH"' >> ~/.shinit
```

```fish
fish_add_path /opt/neodruk/bin
```

## Установка расширений
### Способ 1
1 Нажмите CTRL+ALT+X/CONTROL+OPT+X

2 Выберете расширение и нажмите ENTER/RETURN
### Способ 2
Если по какой-то причине маркетплейс расширений не работает в каталоге /opt/neodruk/ext есть их копии.

Установить их можно такой командой:
```bash
sudo cp -r /opt/neodruk/ext/НАЗВАНИЕ_РАСШИРЕНИЯ /home/ВАШ_ПОЛЬЗОВАТЕЛЬ/.config/druk/extensions/
```