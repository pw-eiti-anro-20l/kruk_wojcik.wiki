# Wstęp
Zadaniem było stworzenie robota zarówno  przy użyciu URDF o zadanych parametrach DH.

# Uruchomienie Projektu
W celu uruchomienia projektu należy wykonać poniższe komendy:
1. sudo -s
2. source devel/setup.bash (będąc jednocześnie w katalogu głównym projektu)
3. rosrun anro2 dh_to_urdf_converter.py
4. W celu uruchomienia modelu statycznego - roslaunch anro2 display.launch
5. W celu uruchomienia modelu dynamicznego roslaunch anro2 wiggly.launch


# Opis plików źródłowych
## Pliki "launch"
1. **display.launch** - służy do uruchomienia środowiska rviz oraz wczytania danych z pliku urdf.  W środowisku zaprezentowany jest robot statyczny.
2. **wiggly.launch** - służy do uruchomienia środowiska rviz oraz wczytania danych z pliku urdf. W środowisku zaprezentowany jest robot dynamiczny.

## Pliki "urdf"
1. **fixed.urdf** - zawiera jednoznaczny opis robota statycznego.
2. **fixed.urdf** - zawiera jednoznaczny opis robota dynamicznego.

## Skrytpy
1. **dh_to_urdf_converter.py** - skrypt generujący parametry używane w plikach "urdf". Dane generowane są podstawie wartości DH. Dane generowane są do pliku o nazwie "urdf_data.yaml" znajdującego się w folderze "config".

## Inne pliki konfiguracyjne
1. **urdf_data.yam** - plik zawierający parametry używane w plikach urdf. 

