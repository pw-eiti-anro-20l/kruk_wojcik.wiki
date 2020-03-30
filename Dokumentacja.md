## Wstęp
Projekt służący do sterowania programem _turtlenode_. Zapewnie on komunikacje między nodami, oraz wykorzystuje serwer parametrów.

## Roslaunch
Plik "start.launch" jest plikiem odpowiadającym za uruchomienie projektu. Uruchamia on jednocześnie program sterujący jak i _turtlenode_. Ustawia on też wartości serwera parametrów takie jak prędkość żółwia, oraz klawisze którymi można żółwia sterować.

## Program sterujący
Cały program został napisany w języku Python3. Oprócz bibliotek wbudowanych posłużono się biblioteką _curses_. Kod programu znajduję się w pliku _main.py_.

### Kod
Omówione tutaj zostaną poszczególne funkcję programu.
1. **move(direction)** - przujmuje jako argument ruch który, żółw ma wykonywać i na tej podstawie ustawia wyjście żółwia.
2. **printInfo** służy do wypisania informacji dot. sterowania na ekran.
3. **main(stdscr)** - służy do odczytania wartości z serwera parametrów oraz do uruchomienie głównej pętli,
gdzie odbywa się sterowania żółwiem
4. **init()** - inicjue pracę noda sterowania, oraz uruchamia curses wrappera służącego do obsługi klawiatury w celu kontroli ruchu żółwia.
lowania żółwia.

## Uruchomienie projektu
W celu uruchomienia należy
1. Użyć polecenia "roscore".
2. Otworzyć nowy terminal.
3. Użyć polecenia "roslaunch anro-kruk_wojcik start.launch".

## Graf komunikacji

